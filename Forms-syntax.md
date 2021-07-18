# Schema
This is an overview on how the elements and how the proposed schema would work. Identation is not important at the moment.


<br>

## Elements
<br>

* Q - header text (or form question)
* A - the answer 
* "+" - operator to add elements
* +type - how the answer is going to be presented (short, long, multi, checkbox, radio, dropbox)
* +id - internal identifier for element referencing
* +val - internal label to represent the answers concisely
* +score - internal weight attributed to answer
* +cond - applies conditional logic (use brackets { } to indicate start and finish of the logic?)
* +add - creates a field to complement answer (other, specify, etc)
* +skip - jump to an id
* +pipe - display an answer or val (how to differenciate +pipe in other structures ie. inside header text from plain text?)
* html - tags to insert html code
* +req: false - sets required status (on by default?)

<br>

# Using the syntax
## Basic structure
<br>

```
Q
+type
+id
```
<br>

A simple entry needs a **question, type**, and an **id**
***

<br>

### 1. Sample short question
<br>

```
Q: What is your first name?

+type: short
+id: fname
```
<br>

This is just a simple **question** using the most basic functionality. **Type short** indicates that the answer is going to be just one line. The **id** is used so we can reference to this topic in the future, and the **answer** will be given by the user. 

In this case the **answer** is a **short** user input, so we don't need to instantiate it with **A** because if we need its value, all we have to do is call  **id fname**.
***
<br>

### 2. Conditional applied to a radio question
<br>

``` 
Q: Are you over 18 years of age?

+id: age
+type: radio
A: Yes
+val: legalAge
A: No
+val: underage
```

In this case we have attributed an internal value **+val** to each answer. By using these values we can apply some conditional logic to ask for more information as shown below

<br>

```
+cond: if val != legal age`
+skip: parental`
```

<br>

If the value is different than **legal age**, the user will be directed to the **id guardian**

<br>

```
Q: Please provide the name of your legal guardian

+id: guardian
+type: short
```

<br>

Alternatively, we could use **+add** to generate a new field instead of jumping to a new question. It would look like this:

<br>

```
+cond: if val != legal age
+add: Please provide the name of your legal guardian
```

<br>

After collecting this information the form will continue where it left off

***
<br>

### 3. Piping: using values given by the user to implement more complex forms

<br>

```
Q: We offer a range of courses for different bike styles. Choose all that you have previous knowledge in
+id: bikeStyle
+type: multi

A: Mountain Bike
+score: 100
A: Road Bike
+score: 100
A: Commuter
+score: 50
A: Hybrid
+score: 50
+cond: if score < 100
+skip: novice
else
+skip: experienced
```

<br>

To determine how knowledgeable the user is, we have attributed **scores** to each **answer** so we can customize the products to recommend. In this case, if the **score** is lower than 100 we will consider that the user is a novice

<br>

```
Q: Because you have chosen +pipe: bikeStyle, we recommend the following courses:
Please choose the one you are interested in
+id: novice
+style: radio

A: Bike mechanics: an introduction
A: How to maintain your bike
```

<br>

```
Q: Because you have chosen +pipe: bikeStyle, we recommend the following courses:
Please choose the one you are interested in
+id: experienced
+style: radio

A: Gears, derailleurs, shifters: delving into it
A: Frame geometry: how to understand it
```

<br>

By calling the response with **+pipe**, we can not only spare the user of some potentially repetitive or irrelevant questions, but also have a reminder on their choices, which makes for a more personalized and engaging form

***
<br>
 
 ### 4. Complete registration form with multiple types
<br>

```
<h2> Welcome. Please fill in your details below </h2>

Q: Your personal details
+id: details

A: Full name
+type:short
+id: fullName

A: Email
+type: email
+id: email

A: Address
+id: address
+type: address
```
This section contains multiple **questions**. The header *Your personal details* is the father component whose **id is details**. If we ever need to come back here, this is the **id** to call for.

Because there are multiple entries within this section we have to attribute **types** and **ids** to our **answers**. In this case, our placeholders won't come from the father component, but from our own **answer** instantiation.

<br>

```
Q: Bike type preference
+id: preference
+type: dropdown

A: Mountain bike
+val: mtb
A: Road Bike
+val: road
A: Gravel
+val: gravel
A: Fixie
+val: fixie
A: Other
+val: other
if val = other
+add: Please specify

Q: Do you agree to our terms and conditions?
+id: terms
+type: checkbox
```
Still under the **details id** we can have multiple types of questions, each with their own independent properties.

***