## Project navigation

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
└── index.js
```

* `components`
  * `/core`: shared basic general purpose building blocks. eg. checkbox, select, button, etc
  * `/panels`: groups a set of functionality together such as canvas, inspector, parts, toolbar 
  * `/layouts`: the arrangement and sizing of various panel containers and renders overall app shell
  * `/types`: question type components such as short, single, multi, etc
  * `/*`: any other components that are reused in the builder, mostly by question types. These are more feature specific and complicated than a `core` component and might even be built using a combination of them. Eg. `question` is an editable label based on `core/inline-edit` 
* `context`: shared state providers such as drag and drop and window size detection
* `hooks`: hooks that can be reused in components
* `recoil`
  * `/atoms`: for directly manipulating recoil state. It stores anything from question type state to dnd state
  * `/hooks`: convenience abstractions around recoil atoms that make it easier to read/write recoil state
* `utils`: general utilities like list manipulation, debugging
* `views`: shows an entire screen of the builder, whether it be for desktop or mobile. In mobile, there can be different screens depending on where the user has navigated such as the main screen or the edit screen
* `data-cache.js`: when the builder first renders, it checks if it needs to load the builder with question types. If there is any JSON from the parser, it is read by this module where it is validated and transformed into a shape that each question type understands.
* `builder.js`: entry point of the survey-builder 

To form a better understanding what the components do and how they all fit together, you can `npm run storybook`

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
<li>The atom family will follow the same JSON syntax of your question type</li>
<li>The atom source will call the data from atom family, and preprocess the data (such as join data together)</li>
</ul>
<li>Go to "Project/survey-builder/recoil/hooks"</li>
<li>Create a hook to retrieve data from the atom that you just created from. See "use-short.js" or "use-single.js" for example.</li>
</ol>
<br>

<h3>How data validation work, and how data from Text Editor flows into question type</h3>
<ol>
<li>Create a schema for your question type. Make sure the schema follows the JSON syntax</li>
<li>Create a component called "mapDataToAtom". This component is essential for question type registration (explained in details below)</li>
<ul>
<li>The component "mapDataToAtom" will pass on data from Text Editor. Inside this component, create an state object. This object will follow the schema of your question type (which you created earlier). This is the first part of the component.</li>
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
<li>mapDataToAtom: This is the component that read data from Text Editor,and validate the data</li>
<li>atom: This is the atom that you created to pass on the data from components to components (read "Hook atom to a question type")</li>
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
<li>After testing your question type component, and you are happy with the result. You can test the question type with canvas. Go to "Project/survey-builder/canvas/canvas/stories.js"</li>
<li>Use "addParts" function to add your question type. For example, if you want to add "email" question type, create a button  and call function<code>addPart('email')</code> to create "email" question on canvas</li>
</ol>
