# Drag and Drop Editor

A graphical mode frontend for building forms using our [forms syntax](https://github.com/Back2bikes/attendance/wiki/Forms-syntax). 

Watch the talk we gave about the form builder at Meteor Impact Conf 2021
 
[Abstractions on top of Uniforms](https://impact.meteor.com/meetings/virtual/2xhACEmDQbt8kBL2z)

## Quickstart

### Storybook dev

Test the builder in isolation and component playground with [Storybook](https://storybook.js.org/). 

`npm run storybook`

Visit `http://localhost:3076` in the browser. Some places to help get started: 

* `views/builder/default` to view the entire editor with a blank slate. Change to mobile view by clicking the [viewport button in the toolbar](https://storybook.js.org/docs/react/get-started/browse-stories#toolbar)
* `views/builder/load valid data` to view pre-loaded data
* `panels` are the separate groups of components that make up the entire builder interface
* `core/inline edit` is an editable label component that's useful for creating question types
* `types/single/default` is a fully working question type
* `frame/default` is a wrapper around question types that allow drag and drop, deleting and selecting in the editor

### Meteor dev

Test the builder within the project.

`meteor npm run debug-local`

Visit `http://localhost:4090` and login as an admin user. In the menu, go to `admin/forms`. There is a known bug where these items are not shown and instead you might see `About`, `News` & `Contact us`. To fix it, you need to open the devtools and find the local storage `viewas` key and update the value from `undefined` to `ADM`. In chrome, this is located in `Application` tab, expand `Local Storage > localhost:4090`. In firefox, `Storage` tab, `Local Storage > localhost:4090`

Click on `Add` button, leaving everything with default values and give it a version number 1 and tick the active checkbox.

Click the pencil icon to launch the text editor mode. Hit the play button to generate the parsed JSON and preview the form. Hit the cog icon and click `drag and drop` to view in graphical mode. 

Make some changes in the DnD editor and when you're satisfied, click the `save` button. Hit the cog icon and click on `single` to switch back to text mode and the text editor should reflect the changes made. Hit the play button once more to preview the final result.

## Project navigation
`tim-survey-builder` branch

```
b2b-app/imports/ui/admin/forms/survey-builder/
├── components
│   ├── core					
│   ├── panels
│   ├── layouts
│   └── types					
├── context
├── hooks
├── recoil
│   ├── atoms
│   └── hooks
├── utils
├── views						
├── data-cache.js
└── builder.js
```

* `components`
  * `/core`: basic general purpose building blocks. eg. checkbox, select, button
  * `/panels`: groups a set of functionality together such as canvas, inspector, parts, toolbar 
  * `/layouts`: the arrangement and sizing of various panel containers and renders overall app shell
  * `/types`: question type components such as short, single, multi
  * `/*`: any other components that are reused in the builder, mostly by question types. More complicated than `core`. Eg. `question` is an editable label based on `core/inline-edit` 
* `context`: shared state providers such as drag and drop and window size detection
* `hooks`: hooks that can be reused in components
* `recoil`
  * `/atoms`: for directly manipulating recoil state. It stores anything from question type state to DnD state
  * `/hooks`: convenience abstractions around recoil atoms that make it easier to read/write recoil state
* `utils`: general utilities like list manipulation, debugging
* `views`: shows an entire screen of the builder, whether it be for desktop or mobile. In mobile, there can be different screens depending on where the user has navigated such as the main screen or the edit screen
* `data-cache.js`: when the builder first renders, it checks if it needs to load the builder with question types. If there is any JSON from the parser, it is read by this module where it is validated and transformed into a shape that each question type understands.
* `builder.js`: entry point of the survey-builder 

You can play around with each component by running `npm run storybook`. 

Throughout the project, you might notice we use absolute imports such as `import ... from '$sb/views/builder'`. This is a lot easier than using relative paths and having to figure out the right number of 'levels' you need to go back. `$sb` points to `b2b-app/imports/ui/admin/forms/survey-builder/`. VS Code autocompletes using this alias because it's configured inside `project-root/jsconfig.json` and the 'babel-plugin-module-resolver' package allows it to be resolved at project build time. See `project-root/.babelrc`.

## Creating a Question Type
At a high level, creating a new question type involves:
1. __Naming a question type__: This name needs to be unique among all question type names and will be used by the editor to look up configuration information.
2. __Writing the form element component__: This should _resemble the appearance_ of the actual element. For example, a date question type only needs to look like a date field and not actually implement the date picking functionality. User interactions like editing in-place field labels should also be done here. Any data that will eventually be stored in the JSON schema needs to use Recoil state so that they can be shared with the rest of the editor. Eg. question label, choice labels 
3. __Writing the Inspector Properties component__: When an element is selected, the Inspector in the right sidebar displays extra properties that can be configured for that element. These include [plus operator](https://github.com/Back2bikes/attendance/wiki/Forms-syntax#the-plus-operator--) properties that a user filling in the form doesn't normally see and are used behind-the-scenes. Eg. `+val`, `+id`
4. __Mapping JSON data to Recoil state__: If there is data to load into question types, this map acts as a transform to help get the data into a shape that the React component understands, extracting only what it needs from the JSON schema.
5. __Mapping the Recoil state to source__: To apply the changes made in the DnD editor, the state needs to be mapped back to [source code](https://github.com/Back2bikes/attendance/wiki/Forms-syntax) so that the text editor can be parsed correctly

### File Overview
Let's dive deeper into the file structure and conventions. These aren't hard set rules so things may change over time as we find better ways of creating question types, but if everyone follows a similar process it will make maintenance easier.

Currently in `/types` we have: `Single`, `Short` and `Placeholder`. `Placeholder` is not an actual question type but if the editor tries loading a question type for which no implementation exists, it will render by default. For now, we'll use `Single` to demonstrate how we build question types since it's fully working. 

Let's take a look at the file structure:
```
/types/single
├── index.js
├── inner.js
├── item.js					
└── single.js
```
Ignore `*.stories.js` as its only used for manual testing in Storybook which we'll cover later. We won't explain `item.js` as it's just a React component for rendering the radio buttons.

#### index.js
We're simply re-exporting `single.js` so it makes importing convenient. All exports in survey-builder use the named export syntax as I find VS Code does auto-completion better and when we need to export everything, we can simply use aggregation `export * from ...`

#### single.js
This module is the glue that brings everything together. Let's take a look what's inside.

##### `Single` | React component
This is the wrapper component around the actual  element - `inner.js`. You need to wrap your implementation in a `Frame` component which handles deleting, selecting and moving a question type instance. 

This component should have 2 props: 
* `pid`: (_part id: string_) is the `id` from the JSON parser if we're loading data for a question type or it will be a globally unique auto generated id if we're adding a new question to the editor
* `index`: is the position of the element in the form and is used by `Frame` to enable drag and drop. The index needs to be passed thru to `Frame`.
 
##### `mapDataToAtom` | function (data: Object)
When the editor renders for the first time, the parsed JSON is passed to the `data-cache` module where it is reshaped into an object keyed by question `id`. During this process, it extracts only the relevant data for a question type and passes it as an argument to the appropriate `mapDataToAtom` function based on the question `type` field. 

At this point you might be asking why we have a mapping function in the first place. Why don't we just initialise `Single` with whatever data comes in? Well, what happens if the parsed JSON syntax changes? Suppose the names or even the shape of data gets updated. Now our component's state that relied on this structure and whatever touches it has to be updated - a painful refactor. By providing this mapping function, all you'd need to do is update this map and the question type will just work. 

Another reason is it allows you to remap the fields to whatever shape you want. It is a good idea to use SimpleSchema to validate the shape to catch any errors before the editor tries rendering `inner.js`. 

##### `InspectorProperties` | React component
This renders the `Inspector` sidebar content for the question type. There are 2 components to help make rendering properties easier. 
* `Inspector.Section` adds a header and groups properties together
* `Inspector.Property` will render one or more pairs of label and text fields given a path prop. A `path` is a string specifying the part of the state you want. 

Look at the state in `mapDataToAtom` which has an answers array. When we render `<Inspector.Property path="answers" />`, the component will recursively render labels and fields for that array. It works for objects as well. By default, the labels use the state's key names. If you want to customise it, the `relabel` prop is a function or string that lets you remap the state keys to new labels. 

##### `singleAtom` | [Recoil Atom](https://recoiljs.org/docs/basic-tutorial/atoms)
Recoil exports an Atom function for creating single units of state that can be read/written to using an API similar to `useState`. But defining one atom for our question type isn't what we want since the editor can contain many instances, each with different values. For that, we can use [atom families](https://recoiljs.org/docs/api-reference/utils/atomFamily). 

Even though the editor doesn't use it, the `key` field is required by Recoil, so just give it a unique name. The `default` field defines the initial shape of our state which can be anything. 

In `SingleAtom`, we're using a function to lazily evaluate the initial value so that the first answer item for _every_ Single instance won't refer to the same object. 

The `effects_UNSTABLE` field is how we initialise our `Single` atom. Notice it's a function with a `pid` argument. This parameter is what's used to distinguish between different `Single` atoms in an atom family. You can pass as many parameters as you want into the function so long as they can be serialised, Recoil will retrieve the right atom. When you want to read from an atom family, you simply pass the argument in like so `const state = useRecoilValue(Single('some-pid'))`. 

Let's get back to the effect function. The return value is an array whose elements are functions that causes some effect. The first argument exposes an object of Recoil callbacks and we pull out `setSelf` because we want to initialise this atom when the editor first renders. `dataCache.getQuestion(pid)` retrieves what we defined in the `mapDataToAtom` function earlier and if something exists for this `pid`, we populate the atom, otherwise we use the default value. 

##### `singleSource` | [Recoil Selector](https://recoiljs.org/docs/basic-tutorial/selectors)
With the `Single` atom holding state, we need a way to transform it back to the JSON schema. Recoil selectors allow us to _derive state from an atom_ by giving access to any atom/s we want and returning any value based off it. To read the value of a selector, Recoil uses the same API as it does to read atoms. 

`singleSource` gets the `Single` atom and returns the schema formatted string. Similar to how atoms have atom families, we also have selector families. The editor will grab this output when the user hits the 'save' button in the toolbar. 

##### TypeRegistry | function 
One problem with building so many question types is figuring out how they should plug into the editor. Importing each and every question type atom/component at every point where the editor needs it is not scalable. The `TypeRegistry` allows question types to link all the pieces to a unique string so that the editor can retrieve whatever it needs when the time comes. This idea was inspired by a solution for [Redux modules and code-splitting](https://nicolasgallagher.com/redux-modules-and-code-splitting/).   

#### Final touches

Add your question type export into `types/index.js` so it gets loaded into the editor and test it out! 

<h2>Test code in an isolated environment (Storybook)</h2>
<ul>
<li>Storybook is a great tool to test your new frontend feature in an isolated environment, without worrying about the new feature to crash the current project.</li>
<li> More details can be found in [Storybook website](https://storybook.js.org/tutorials/) (including how to setup Storybook for your personal project). These instructions specify for Back2Bikes projects only.</li>
<li>After you finish setting up the project, Storybook should be pre-configured and ready to use. Using terminal (or Window terminal if you use Windows), navigate to the project folder and type <code>npm run storybook</code> to start the storybook local server.</li>
</ul>
<br>
<h2>How to run the app in meteor</h2>
<ol>
<li>Navigate to the project folder (For example: users/project/Back2Bikes/attendance)</li>
<li>On terminal, type <code>meteor npm i</code> to install the dependencies</li>
<li>Finally, type <code>meteor npm run debug-local</code> to run the meteor app
</ol>
<br>

<h2>How to integrate question type into the Drag-n-Drop editor</h2>
<h3>Hook atom to the question type</h3>
<ol>
<li>Go to "Project/survey-builder/recoil/atoms"</li>
<li>Create an atom for your question type. For example, if you are working on "email" question type, create an email-state Javascript file. See "short-state.js" and "single-state.js" to see an example</li>
<ul>
<li>Create an atom family (such as shortAtom). This atom family will have the shape of your question type. Data will be pass to this atom family, and can be access anywhere from the app</li>
<li>The atom family will derive from JSON data of your question type</li>
<li>The atom source will get the data from atom family, and preprocess the data into schema syntax</li>
</ul>
<li>Go to "Project/survey-builder/recoil/hooks"</li>
<li>Create a hook to retrieve data from the atom that you just created from. See "use-short.js" or "use-single.js" for example.</li>
</ol>
<br>

### Debugging Recoil state
We use the `recoil-devtools` package which we added to the editor in `/utils/recoil-devtools.js`. Hit `ctrl-H` to view recoil state changes within the app. For other keyboard shortcuts, check the module.  

<h3>How data validation work, and how data from Text Editor flows into question type</h3>
<ol>
<li>Create a schema for your question type. Make sure the schema conforms to the shape that your React component will use.</li>
<li>Create a "mapDataToAtom" function. This is essential for question type registration (explained in details below)</li>
<ul>
<li>"mapDataToAtom" will be passed data from Text Editor. Inside this component, create a state object. This object will follow the state of your question component. This is the first part of the component.</li>
<li>Second part of the component is to check validation of the data (which passed on to state object). This part just validates the data (make sure the data follow the same syntax defined in the schema). If the data is not validated, error shows instead.</li>
</ul>
</ol>
<br>

<h3>Type registry for each question type</h3>
<ul>
<li>Type Registry is a component used to register your question type. This component requires these following parameters (by order):</li>
<ol>
<li>Type: type of the question, whether it is "text", or "single", or "email"...</li>
<li>Component: Pass on your question type component here</li>
<li>Source: This is the source when you created Atom family for your question type (read "Hook atom to a question type")</li>
<li>mapDataToAtom: This is the function that read data from Text Editor,and validate the data</li>
<li>atom: This is the atom that you created to pass the question state between components (read "Hook atom to a question type")</li>
<li>InspectorProperties: This is a component for rendering the inspector properties when the question type is selected</li>
</ol>
</ul>
<br>

<h3>How to integrate the Drag-n-Drop function into question type</h3>
<ul>
<li>Inside your question component, call "Frame" from "project/forms/survey-builder/frame"</li>
<li>Wrap your component inside the Frame component. The frame component contains "Draggable" and "Droppable" hooks. Make sure that you pass unique pid to the "Frame" component, so the element inside the frame can be dragged and dropped properly.</li>
<li>If you register the question type succesfully, wrapping the question type component inside the frame is all you have to do.</li>
</ul>
<br>

<h3>How to test question type in Storybook</h3>
<ol>
<li>After writing your question type component, and you are happy with the result. Go to "Project/survey-builder/components/panels/parts/parts.js"</li>
<li>Use "addParts" function to add your question type. For example, if you want to add "email" question type, create a button  and call function<code>addPart('email')</code> to create "email" question on canvas</li>
<li>In storybook, navigate to "views/builder/default" component and try adding your new question type</li>
</ol>

<ol>
<li>If you want to test loading data for your question type, go to "/views/builder/builder.stories.js"</li>
<li>In the LoadValidData export, add valid JSON schema data for your question type. This can be generated by typing in the question type you want to test into the text editor in Meteor and hitting play then copying the appropriate parsed JSON.</li>
</ol>

