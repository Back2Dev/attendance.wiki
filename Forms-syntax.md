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
* [Placeholders](#placeholder)
* [Sections](#section)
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

* Q - header text (or form question)
* A - the answer
* "+" - operator to add elements
* +type - how the answer is going to be presented (short, long, multi, single, dropbox, email, address, date, etc)
* +id - internal identifier for element referencing
* +optional - make a question optional
* +placeholder - adds placeholder text to the field
* S - opens a **section** of questions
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

The most basic structure consists of a **question (Q)** and an **answer (A)**.

The **Q** can act as a header only (creates a prompt or title) :
```
Q: Personal details (Header or title)
```
Or as a block containing one or more **answers**. In which  cases, the **Q** will require at least a **type**, and an **id**. You can also give **ids** to headers, so that you can have a handy way to call its data
```
Q: Personal details

Q: First name
+type: short
+id: fname

Q: Last name
+type: short
+id: lname
```
Because in this case the answer is going to be a user input **(short)**, we don't need to instantiate it, since its value is contained within **Q: First name** or **Q: Last name**, and if we ever need it we can just call its **id: fname/lname**

Just like questions, answers can have their own properties too:

```
Q: How well do you know how to ride a bike?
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
Q: Where do you live?
+type: address
+id: residence
```
**Questions** and **answers** are the most basic elements we can have, and they require extra properties to work properly. These properties are independent and can be added in most places to provide extra functionalities and make developing forms easier and powerful.

```
Q: This questions is optional, but we are trying to determine how experienced our volunteers are at fixing bikes. Please choose all that apply to you:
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
Q: What is your name?
+type: short
+id: fname
```

On the other hand, if we have a **type: single** we will have a checkbox button that only accept one answer. In this case we have to provide the answers, since there is no text user input:

```
Q: What is your academic background?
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
avatar - allows the user to choose from a set of avatars or upload his own picture
```
Since there is no text written by the user, we have to provide all answers for these types, with the exception of **avatar**.

It is also worth noting that **types** are inherited from their parents:
```
Q: What is your name?
+type: short
+id fullName

A: First name
+id: fname

A: Last name
+id: lname
```
In this case we did not have to specify each answer type, since they were inherited by **fullName**. Also, note that although we have **type: short**, we are instantiating **A** with a title because our **Q** is nesting multiple answers. 

So we can either call **fullName** and get both, or do it individually through **fname** or **lname**.

<br>

***
## IDs <a name="id"></a>
<br>

Pretty self explanatory, ids are the internal identifier that we use to reference to questions and aswers. Just like **types**, every question needs one.

It is through the **id** that we get the answer value provided by the user:
```
Q: What type of bike do you ride the most
+type: dropdown
+id: bikeType

A: Mountain bike
A: Road bike
A: Hybrid
A: Cruiser
```
In this case we have a dropdown bar with 4 answers. If we need to refer to the user choice, we only need to call **id: bikeType**. Without it, there would be no unique way to identify this question, and we would end up with placeholders only since the system would not know where the data came from.

<br>

***
## Optional <a name="optional"></a>
<br>

As obvious as it sounds: marks the question as optional:

```
Q: Your opinion is very important to us. Briefly describe what made you choose us over the competition (optional)

+type: long
+id: opinion
+optional
```
Because every question is set as required, there is no need to set a boolean value.

<br>

***
## Placeholders <a name="placeholder"></a>
<br>

As obvious as it sounds: adds a placeholder to the field. They are useful when you want to add more information to the question outside of the title:

```
Q: Why are you interested in joining our organization?

+type: long
+id: interest
+placeholder: You can talk about what you did before and how it relates to what we do.
```
The placeholder value is going to be greyed out within the **long** text field.

Make sure to only initialize **+placeholder** *after* you set a **type** or **A**.

<br>

***
## Sections <a name="section"></a>
<br>

Sections are handy to group related questions. They reduce code repetition and make it easier to organize our data in blocks. A **section** acts as a page. They will end at the start of another section.

They also provide us with the opportunity to nest questions. That allows for us to determine datasets within that **section:**

```
S: Welcome to Back2bikes. Let's get you started
+id: gettingStarted

Q: Personal details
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

Q: Your cycling habits
+id: cycling

Q: How often do you ride your bike in a week?
+type: dropdown
+id: frequency
A: More than 5 times
A: Between 3 to 5 times
A: Less than 3 times

Q: Have you ever changed a tube?
+type: single
+id: tube
A: Yes
A: No

A: Please describe your cycling routine (optional)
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
Q: Personal details
+id: details
+type: short
```
Note that we have attributed a **type** and **id** for this question. Unless stated otherwise, all subsequent answers are going to have that **type**.

```
Q: Personal details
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
Within **gettingStarted** we have another group: **details**. This could be useful when the **cycling** data is not relevant. Going further, if we don't need all of the user details at once, we can also ask for specific ids, such as **name** or **phone**.
The same applies to **Your cycling habbits**

<br>

***
<br>

## Back2Bikes registration form <a name="bikesRego"></a>
<br>

Following is a schema for the current <a href="https://staging.back2bikes.com.au/add">Back2Bikes registration form</a>
```
S: Let's get to know each other
+id: aboutVolunteer
<h3> No need to register if you are already signing in on the computer </h3>

Q: How many bikes are there in your household
+id: householdBikes
+type: num
+optional

Q: What type of bike do you ride the most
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
+optional

Q: Work status
+id: workStatus
+type: dropdown
+optional
A: Full time
A: Part time
A: Pension/Disability
A: Unemployed
A: Student
A: Retired

Q: Reasons for volunteering
+id: reasons
+type: long
+optional
A: Some good starting points
+placeholder:  What makes you want to volunteer at Back2Bikes? Have you ever done volunteering before? Have you worked on bikes or something similar before?

S: Contact details
+id: contact

A: Full name
+type: short
+id: fname

A: Email
+type: email
+id: email

A: Address
+type: address
+id: address

A: Phone number
+type: mobile
+id: mobile

A: Password
+type: password
+id: password
+placeholder: 4 digits long

S: Emergy contact
+id: emergency

Q: Emergency contact name
+type: short
+id: emergencyName

Q: Emergency contact email
+type: email
+id: emergencyEmail
+optional

Q: Emergency contact mobile number
+type: mobile
+id: emergencyMobile

S: Choose your avatar
+type: avatar
+id: avatar

S: Terms and conditions
+type: single

A: I consent to Back2Bikes storing the information I have provided above. I understand that Back2Bikes will not disclose the above information without my express consent other than for reasons related to my engagement as a volunteer
+id terms
```
<br>

***

<br>

## Quick invoices <a name="quickInvoice"></a>
<br>

We need to be able to issue quick invoices to people for servicing or parts. 

What we need to record: 
* Customer name
* Email
* Note to customer (optional)
* Part quantity
* Part description
* Unit price

And a form schema to record this data:
```
S: Invoicing
+id: invoice

Q: Customer
+id: customer

A: Name
+id: custName
+type: short

A: Email
+id: custEmail
+type: email

A: Note (optional)
+id: custNote
+type: long
+optional

Q: Parts
+id: parts

A: Description
+type: short
+id: partDesc

A: Quantity
+type: num
+id: quantity

A: Unit price
+type: num
+id: price
```