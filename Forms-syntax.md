# Schema
This is an overview on how the elements and the proposed schema would work. Identation is not important at the moment.

<br>

# Table of Contents
<br>

## Syntax fundamentals

* [Questions and answers](#QandA)
* [The plus operator (+)](#element)
* [Types](#type)
* [IDs](#id)
* [Optional](#optional)
* [Headers](#header)
* [Paragraphs](#paragraph)
* [Placeholders](#placeholder)
* [Expressions](#expression)
* [Regular expressions](#regex)
* [Sections](#section)
* [Grids/Tables](#grid)
* [Values and scores](#value)
* [Conditionals](#conditional)
* [Adding](#add)
* [Code blocks](#code)
* [Skipping](#skip)
* [Piping](#pipe)

## Use cases

* [Back2bikes registration form](#bikesRego)
* [Quick invoices](#quickInvoice)
* [Back2bikes feedback form](#bikesFeedback)
* [Great ocean sports festival registration](#greatOcean)

<br>

***

## Overview on element functions
<br>

* T - header text (or form question)
* A - the answer
* "+" - operator to add elements
* +type - how the answer is going to be presented (short, long, multi, single, dropbox, email, address, date, etc)
* +id - internal identifier for element referencing
* +optional - make a question optional
* +hX - header, where **X** is the number indicating size
* +p - a paragraph so we can add text
* +placeholder - adds placeholder text to the field
* +regex - adds regular expressions
* +expression - adds simple arithmetic expressions
* S - opens a **section** of questions
* +grid: creates a table with columns **C** to be filled by the user
* +val - internal label to represent the answers
* +score - internal weight attributed to answer
* +cond - applies conditional logic. Acts as an if statement
* +add - creates a field with **+type: short** to complement answer (other, specify, etc)
* C - opens a block of **code**
* +skip - jump to an id
* {{pipe}} - display an answer or val
 
<br>

# Using the syntax
## Questions and Answers <a name="QandA"></a>

<br>

The most basic structure consists of a **title (T)** and an **answer (A)**.

The **T** can act as a title only (creates a prompt):
```
T: Personal details
```
Or as a block containing one or more **answers**. In which  cases, the **T** will require at least a **type**, and an **id**. You can also give **ids** to headers, so that you can have a handy way to call its data
```
T: Personal details
+type: short
+id: details

T: First name
+id: fname

T: Last name
+id: lname
```
Because in this case the answer is going to be a user input **(short)**, we don't need to instantiate it, since its value is contained within **T: First name** or **T: Last name**, and if we ever need it we can just call its **id: fname/lname**

Just like questions, answers can have their own properties too:

```
T: How well do you know how to ride a bike?
+type: single
+id: ridingSkill

A: I'm a pro
+val: pro
A: I know how not to fall
+val: bad
A: I can't ride
+val: unable
```
But more on those properties later. For now, what determines how the answer behaves is the **type**.
<br>

***
<br>

## The plus operator (+) <a name="element"></a>
<br>

Elements such as **type** and **id** are the minimal requirements to make a **question** work. Otherwise we would only have placeholders and plain text. These are added trough the plus operator **(+)**:

```
T: Where do you live?
+type: address
+id: residence
```
**Questions** and **answers** are the most basic elements we can have, and they require extra properties to work properly. These properties are independent and can be added in most places to provide extra functionalities and make developing forms easier and powerful.

```
T: This questions is optional, but we are trying to determine how experienced our volunteers are at fixing bikes. Please choose all that apply to you:
+type: multi
+id: volunterExperience
+optional

A: I know how to change the bell and lights
+val: bellAndLight
+score: 1
A: I know how to clean and re-oil my bike
+val: cleaning
+score: 4
A: I know how to fix and adjust my brakes and gears
+val: brakesAndGears
+score: 6
A: I can disassemble a whole bike with ease
+val: disassembly
+score: 9

+cond: score < 5
+skip: unexperienced
+cond: score > 5
+skip: experienced
```
For now what's revelant here is realizing how much freedom the **+** gives us to increase functionality in a very user friendly, readable way.

<br>

***
## Types <a name="type"></a>
<br>

Types will determine how the question is going to presented and the format that the answer is going to be displayed. For example: if we have a **type: short** we determine that the answer is going to be a user text input and no more than a few words long:

```
T: What is your name?
+type: short
+id: fname
```

On the other hand, if we have a **type: single** we will have a button that only accept one answer. In this case we have to provide the answers, since there is no text user input:

```
T: What is your academic background?
+type: single
+id: background

A: Year 12
A: Bachelor
A: Master
```
If we ever need to refer to what the user chose, we only need to ask for **id: background**.

For registration forms, some of the most used types are:
```
short - one or a few words only
long - bigger textbox, commonly used for a paragraph or more
num - for numbers only
email - accepts email formats only
address - uses google api for address input
mobile - accepts a phone number only
date - dd/mm/yyyy
password - masks user input
```
Other types are:
```
single - tick box that only accepts one answer
multi - tick box that accepts multiple answers
dropdown - dropdown bar selector
grid - more about on the grid section
avatar - allows the user to choose from a set of avatars or upload his own picture
```
Since there is no text written by the user, we have to provide all answers for these types, with the exception of **avatar** and **grid**.

It is also worth noting that **types** are inherited from their parents:
```
T: What is your name?
+type: short
+id fullName

A: First name
+id: fname

A: Last name
+id: lname
```
In this case we did not have to specify each answer type, since they were inherited by **fullName**. Also, note that although we have **type: short**, we are instantiating **A** with a title because our **T** is nesting multiple answers. 

So we can either call **fullName** and get both, or do it individually through **fullName-fname** or **fullName-lname**. This not only reduces code, but makes for a cleaner form since in this case, first name and last name are all part of **What is your name**.

<br>

***
## IDs <a name="id"></a>
<br>

Pretty self explanatory, ids are the internal identifier that we use to reference to questions and aswers. Just like **types**, every question needs one.

It is through the **id** that we get the answer value provided by the user:
```
T: What type of bike do you ride the most
+type: dropdown
+id: bikeType

A: Mountain bike
A: Road bike
A: Hybrid
A: Cruiser
```
In this case we have a dropdown bar with 4 answers. If we need to refer to the user choice, we only need to call **id: bikeType**. Without it, there would be no unique way to identify this question, and we would end up with placeholders only since the system would not know where the data came from.

Just like **questions** and **types**, we can also nest **ids**:

```
S: Fixing your own bikes
+id: bikeFixing

T: How many times have you changed tubes?
+id: tube
+type: dropdown
A: Never
A: A couple of times
A: More than I can count

T: Have you ever got a bike stolen?
+id: stolen
+type: single
A: Yes
A: No
```

Let's say in this case we have a very big form with different **sections**, and the **id: tube** is used in another **question** from a different section. If we ever need to know how many times the user has changed tubes, all we have to do is ask for **id: bikeFixing-tube**. This way we avoid conflicts and can pinpoint with precision where our data is coming from.

<br>

***
## Optional <a name="optional"></a>
<br>

As obvious as it sounds: marks the question as optional:

```
T: Your opinion is very important to us. Briefly describe what made you choose us over the competition (optional)

+type: long
+id: opinion
+optional
```
Because every question is set as required, there is no need to set a boolean value.

<br>

***

## Headers <a name="header"></a>
<br>

Allows for us to use sub-titles, similar to what we would have with HTML:
```
S: Let's get started
+h3: Please complete the field below as acurately as possible
+id: started
+type: single

T: I enjoy riding bikes
+id: riding
A: Yes
A: No

T: I enjoy fixing bikes
+id: fixing
A: Yes
A: No
```
Just like HTML headers, we can indicate it's proeminence with +h1, h2, h3...

<br>

***
## Paragraphs <a name="paragrah"></a>
<br>

Similar to **headers**, allow for us to write more text than just a brief title description.

```
S: Let's get started
+h3: Please complete the field below as acurately as possible
+p: We are trying to determine how comfortable you are around bikes because we are a bike workshop.
+id: started
+type: single

T: I enjoy riding bikes
+id: riding
A: Yes
A: No

T: I enjoy fixing bikes
+id: fixing
A: Yes
A: No
```
<br>

***
## Placeholders <a name="placeholder"></a>
<br>

As obvious as it sounds: adds a placeholder to the field. They are useful when you want to add more information to the question outside of the title:

```
T: Why are you interested in joining our organization?

+type: long
+id: interest
+placeholder: You can talk about what you did before and how it relates to what we do.
```
The placeholder value is going to be greyed out within the **long** text field.

Make sure to only initialize **+placeholder** *after* you set a **type** or **A**.

You can also do line breaks with **\n**:
```
T: Why are you interested in joining our organization?

+type: long
+id: interest
+placeholder: You can talk about what you did before. \n Also how it relates to what we do.
```
That way we can make placeholders feel more organized

<br>

***
## Expressions <a name="expression"></a>
<br>

A way for us to do simple arithmetic expressions.

```
TO BE DEVELOPED
```

<br>

***
## Regular expressions <a name="regex"></a>
<br>

Simple element to add **regular expressions** to our fields:

```
T: Choose a pin
+h4: Must be 4 digits long
+type: password
+id: pin
+regex: {\d}4
```
We just determined that the pin has to be 4 digits long

<br>

***
## Sections <a name="section"></a>
<br>

Sections are handy to group related questions. They reduce code repetition and make it easier to organize our data in blocks. A **section** acts as a page. They will end at the start of another section.

They also provide us with the opportunity to nest questions. That allows for us to determine datasets within that **section:**

```
S: Welcome to Back2bikes. Let's get you started
+id: gettingStarted

T: Personal details
+id: details
+type: short

A: Full name
+id: name

A: Address
+type: address
+id: residence

A: Date of birth
+type: date
+id: dob

A: Mobile number
+type: mobile
+id: phone

T: Your cycling habits
+id: cycling

T: How often do you ride your bike in a week?
+type: dropdown
+id: frequency
A: More than 5 times
A: Between 3 to 5 times
A: Less than 3 times

T: Have you ever changed a tube?
+type: single
+id: tube
A: Yes
A: No

T: Please describe your cycling routine (optional)
+type: long
+optional
```
Breaking it down:
```
S: Welcome to Back2bikes. Let's get you started
+id: gettingStarted
```
This is the Get started page. Through the **id: gettingStarted** we are able to group all of the user answers. That includes **personal details** and **cycling habits**.
```
T: Personal details
+id: details
+type: short
```
Note that we have attributed a **type** and **id** for this question. Unless stated otherwise, all subsequent answers are going to have that **type**.

```
T: Personal details
+id: details
+type: short

A: Full name
+id: name

A: Address
+type: address
+id: residence

A: Date of birth
+type: date
+id: dob

A: Mobile number
+type: mobile
+id: phone
```
Within **gettingStarted** we have another group: **details**. This could be useful when the **cycling** data is not relevant. Going further, if we don't need all of the user details at once, we can also ask for specific ids, such as **details-name** or **details-phone**.
The same applies to **Your cycling habbits**

<br>

***
<br>

## Grid/table <a name="grid"></a>
<br>

Introduces a way for users to input data in a tabular manner. Basically just a new question **type**.

As we start a new grid, we need to define what are going to be the columns **C**. They will act just like a question, with ids and types.

A **grid** can also be **open** or **numbered**. An open grid will always have an X number of empty lines in the last row to be filled. And a numbered grid will act as an ordered list, where every row has a number in descending order. Both **open** and **numbered** are *off* by default.

We can also set an optional limit **size** to avoid a grid from becoming overly extensive.

```
S: Inventory
+h4: Let's update our stock
+id: inventory

T: Try to be as specific as possible
+type: grid
+id: grid
+numbered
+open: 2
+size: 20

C: Part
+id: part
+type: short

C: Model
+id: model
+type: short

C: Quantity
+id: qty
+type: num

C: Price
+id: price
+type: num

C: Value in stock
+id: total
+type: calc
+expression: qty*price

```
Breaking it down:

```
T: Try to be as specific as possible
+type: grid
+id: grid
+numbered
+open: 2
+size: 20
```
Here we initialized a **grid** which is ordered in an ascending fashion through **+numbered**, where the last two lines will always be empty **+open: 2** so that the user can input data.

Also, the whole **grid** will not have more 20 rows, as defined by **+size: 20**. This is mostly a security feature, and is optional.

```
C: Part
+id: part
+type: short

C: Model
+id: model
+type: short

C: Quantity
+id: qty
+type: num

C: Price
+id: price
+type: num

C: Value in stock
+id: total
+type: calc
+expression: qty*price
```
Here we initialized the columns **C** which are going to populate the grid. For now we don't have the ability to pre define individual row values, so all data within the columns are going to be provided by the user.

As mentioned before, the **C** acts as a question, since technically it is one. The only difference now is that it is contained within the **grid**. And we have set the letter C as the container for it. The column will go on indefinetly unless we have set a **+size** for it.

<br>

***

<br>

## Back2Bikes registration form <a name="bikesRego"></a>
<br>

Following is a schema for the current <a href="https://staging.back2bikes.com.au/add">Back2Bikes registration form</a>
```
S: Let's get to know each other
+h3: No need to register if you are already signing in on the computer
+id: aboutVolunteer

T: How many bikes are there in your household
+id: householdBikes
+type: num
+optional

T: What type of bike do you ride the most
+id: bikeType
+type: dropdown
+optional
A: Road bike
A: Hybrid
A: Mountain bike
A: Cruiser
A: Ladies
A: Fixie
A: Gents

T: Work status
+id: workStatus
+type: dropdown
+optional
A: Full time
A: Part time
A: Pension/Disability
A: Unemployed
A: Student
A: Retired

T: Reasons for volunteering
+id: reasons
+type: long
+optional
A: Some good starting points
+placeholder: What makes you want to volunteer at Back2Bikes? \n Have you ever done volunteering before? \n Have you worked on bikes or something similar before?

S: Contact details
+id: contact

T: Full name
+type: short
+id: fname

T: Email
+type: email
+id: email

T: Address
+type: address
+id: address

T: Phone number
+type: mobile
+id: mobile

T: Pin number
+type: password
+id: pin
+regex: {\d}4
+placeholder: 4 digits long

S: Emergency contact
+id: emergency

T: Emergency contact name
+type: short
+id: name

T: Emergency contact email
+type: email
+id: emergencyEmail
+optional

T: Emergency contact mobile number
+type: mobile
+id: emergencyMobile

S: Terms
T: Terms and conditions
+type: single
A: I consent to Back2Bikes storing the information I have provided above. I understand that Back2Bikes will not disclose the above information without my express consent other than for reasons related to my engagement as a volunteer
+id terms
```
<br>

***

<br>

## Quick invoices <a name="quickInvoice"></a>
<br>

Following is a form to issue quick invoices to people for servicing or parts. 

What we need to record: 
* Customer name
* Email
* Note to customer (optional)
* Part quantity
* Part description
* Unit price
```
S: Invoicing
+id: invoice

T: Customer
+id: customer

A: Name
+id: name
+type: short

A: Email
+id: email
+type: email

A: Note (optional)
+id: note
+type: long
+optional

T: Parts required
+type: grid
+id: grid
+numbered
+open: 3
+size: 10

C: Part
+id: part
+type:short

C: Quantity
+id: qty
+type: num

C: Price
+id: price
+type: num

C: Total
+id: total
+type: calc
+expression: qty*price
```
<br>

***

<br>

