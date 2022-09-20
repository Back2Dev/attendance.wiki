# Schema
This is an overview on how the elements and schema for the form builder works. Identation is not important.

<br>

# Table of Contents
<br>

## Syntax fundamentals

* [Questions and answers](#QandA)
* [The plus operator (+)](#element)
* [Types](#type)
* [IDs](#id)
* [Values](#value)
* [Optional](#optional)
* [Headers](#header)
* [Placeholders](#placeholder)
* [Tooltips](#tooltip)
* [Notes](#note)
* [Populate](#populate)
* [Expressions](#expression)
* [Regular expressions](#regex)
* [Specify](#specify)
* [Sections](#section)
* [Grids](#grid)
* [Scores](#score)
* [Conditionals](#conditional)
* [Skipping](#skip)
* [Logic blocks](#logic)
* [Piping](#pipe)

## Use cases

* [Back2bikes registration form](#bikesRego)
* [Quick invoices](#quickInvoice)

<br>

***

## Overview on element functions
<br>

* T - header text (or form question)
* A - the answer
* "+" - operator to add elements
* +type - how the answer is going to be presented (short, long, multi, single, dropbox, email, address, date, etc)
* +id - internal identifier for question referencing
* +val - internal identifier for answer referencing
* +optional - makes the question optional
* +h - sub header for adding descriptions to questions
* +placeholder - adds placeholder text to the field
* +tooltip - 
* +note - 
* +populate - 
* +expression - adds simple arithmetic expressions
* +regex - adds regular expressions
* +specify - creates a field with +type: short to complement answer (other, specify, etc)
* S - opens a **section** of questions
* +grid: creates a table to be filled by the user
* +score - internal weight attributed to answer
* +cond - applies conditional logic. Determines if question is shown
* +skip - jump to an id or value
* < l > .. < /l > - logic blocks. For code independent from the schema
* {{pipe}} - display an answer or val
 
<br>

# Using the syntax
## Questions and Answers <a name="QandA"></a>

<br>

The most basic structure consists of a **title (T)** and an **answer (A)**.

The **t** can act as a title only (creates a header):
```
T: Personal details
```
Or as a block containing one or more **answers**. In which  cases, the **T** will require at least a **type**, and an **id**. You can also give **ids** to headers, so that you can have a handy way to call its data
```
T: Personal details
+type: short
+id: details

A: First name
+val: fname

A: Last name
+val: lname
```
Because in this case the answer is going to be a user input **(short)**, we don't need to instantiate its value, since it will be whatever the user inputs. And if we ever need it we can just call its **val: fname**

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
**Questions** and **answers** are the most basic elements we can have, and they require extra properties to work. These properties are independent and can be added in most places to provide extra functionalities and make developing forms easier and powerful.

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

On the other hand, if we have a **type: single** we will have a button that only accepts one answer. In this case we have to provide the answers, since there is no text user input:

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
multiple - tick box that accepts multiple answers
dropdown - dropdown bar selector
scale - rating from 1 to 10
grid - more about it on the grid section
file - allows the user to upload files (image, pdf, doc, etc)
signature - drawable box
calc - opens a display only question. Used to make simple calculations. Has to be used in conjunction with +expression
```
Since there is no text written by the user, we have to provide all answers for these types, with the exception of **scale, grid, file, and signature**.

It is also worth noting that **types** are inherited from their parents:
```
T: What is your name?
+type: short
+id fullName

A: First name
+val: fname

A: Last name
+val: lname
```
In this case we did not have to specify each answer type, since they were inherited by **fullName**. Also, note that although we have **type: short**, we are instantiating **A** with a title because our **T** is nesting multiple answers. 

So we can either call **fullName** and get both, or do it individually through **fname**. This not only reduces code, but makes for a cleaner form since in this case, first name and last name are all part of **What is your name**.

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

Let's say in this case we have a very big form with different **sections**, and the **id: tube** is used in another **question** from a different section. If we ever need to know how many times the user has changed tubes, all we have to do is ask for **id: bikeFixing.tube**. This way we avoid conflicts and can pinpoint with precision where our data is coming from.

<br>

***

## Values <a name="value"></a>
<br>

Does the same thing the **id** does, but for **answers**. It can allow for conditionals, logic, and piping. All these features will be further explained in the following sections.

For now, think of them as an answer **id** that is not mandatory.

```
T: Regarding cycling habits
+h: We are trying to determine trends within cycling styles among staff
+id: cycling
+type: multi

A: I am comfortable in most types of bicycles in most situations
+val: advanced
A: I am comfortable in any type as long as they are appropriate to the occasion (road for asphalt, mountain for off road, etc..)
+val: experienced
A: I feel confident in a bike, but usually avoid dropbars
+val: intermediate
A: The roads scare me a bit, but I'm generally fine as long as I have a bike that is easy to ride
+val: intermediate
A: I'm only confident cycling in small streets or the sidewalk
+val: begginer
```

Say we chose to import the form data to a spreadsheet. Our answers are very long. Overall formatting would be poor. Considering the above example where the only thing that matters is the attributed **value** to our answers, we could display our results in a more readable way by calling vals.

Note that **ids** are still there. They are how we call question results. The value is used when we want to get a specific value from a question with multiple answers.

Suppose we wanted to create a condition or logic that would only be activated when for begginer cyclists. In this case, instead of calling the **ID**, which will be "I'm only confident cycling in small streets or the sidewalk", we could call **val: begginer**.

<br>

***
## Optional <a name="optional"></a>
<br>

As obvious as it sounds: marks the field as optional:

```
T: Your opinion is very important to us. Briefly describe what made you choose us over the competition (optional)

+type: long
+id: opinion
+optional
```

Answers within a required question can also be marked as optional:

```
T: What is your full name
+type: short
+id: fullName

A: First name
+val:fName

A: Middle name
+val:mName
+optional

A: Last name
+val:lName
```

By default, every question and answer is set as required unless stated otherwise

<br>

***

## Headers <a name="header"></a>
<br>

Allows for us to use sub-titles. Think of it as a description:
```
S: Let's get started
+h: Please complete the field below as acurately as possible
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
This placeholder is going to be greyed out within the **long** text field.

Make sure to only initialize **+placeholder** *after* you set a **type** or **A**.

You can also do line breaks with **\n**:
```
T: Why are you interested in joining our organization?

+type: long
+id: interest
+placeholder: You can talk about what you did before. \n Also how it relates to what we do.
```
That way we can make placeholders feel more organized provided there is enough space for line breaks

<br>

***
## Tooltip <a name="tooltip"></a>
<br>

An inline icon that displays information on hover. Useful to give instructions or explain features that do not need to show up in the actual form.

```
T: We will need some of your personal details
+id: details

T: Full name
+type: short
+id: fname
A: First name
+val:fname
A: Middle name
+val:mname
+optional
A: Last name
+val: lname

T: Passport number
+type:num
+id:passport
+tooltip: We need this because we are legally obliged to check it

T: Date of birth
+type: date
+id: dob
```

A little question mark icon next to *Passport number* will be shown. If the user hovers over it, the next will be displayed in a little baloon/pop up dialog.

<br>

***
## Notes <a name="note"></a>
<br>

Similar to what the tooltip does, but behaves differently. The note will appear as a header **+h**, or description when the question is selected. 

```
T: We will need some of your personal details
+id: details

T: Full name
+type: short
+id: fname
A: First name
+val:fname
A: Middle name
+val:mname
+optional
A: Last name
+val: lname

T: Passport number
+type:num
+id:passport
+note: We need this because we are legally obliged to check it

T: Date of birth
+type: date
+id: dob
```
The difference here is that the note will only show up once the field is selected. Like a **specify**, but for display only.

<br>

***

## Populate <a name="populate"></a>
<br>

Used to populate fields from a data source. This can be **id, val, score,** or **absolute path (object.path.to)**.

```

to be completed

```

<br>

***

## Expressions <a name="expression"></a>
<br>

A way for us to do simple arithmetic expressions through **+type: calc**

Calls **ids** and **values** to make calculations. Used when we want to show to the user the result of something, such as the total price of an invoice:
```
S: Being prepared
+h: It is advised to always have at least one spare tube when cycling. More for longer rides

T: Our tubes cost $10. How many would you like?
+type: num
+id: tube

T: Your invoice
+type: calc
+id: invoice
+expression: tube * 10
```

Here we are multiplying the number of tubes provided by the user by ten, which is the cost of one tube. The value is going to be displayed in **Your invoice**.

<br>

***
## Regular expressions <a name="regex"></a>
<br>

Simple element to add **regular expressions** to our fields:

```
T: Choose a pin
+h: Must be 4 digits long
+type: password
+id: pin
+regex: {\d}4
```
We just determined that the pin has to be 4 digits long

<br>

***
## Specify <a name="specify"></a>
<br>

**Specify** is used when we want to add an extra question/field depending on which answer the user provided. The most common case would be after choosing *other* in a multiple choice question, a new field opens where the user can **specify**:
```
T: What is your favourite bike brand
+type: single
+id: brand
A: Giant
A: Reid
A: Merida
A: Specialized
A: Other (specify)
+specify
```
In this case, a field will appear when the user selects the answer *other*.
The **+specify** element will only be activated when the **answer** that nests it is selected.

It is also worth noting that by default, the specify field will be of **type: short**, but it can also be long, if we choose to do so through **type: long**. They can also have **placeholders**

```
T: What is your favourite bike brand
+type: single
+id: brand

A: Giant
+specify: What makes Giant an alluring brand for you?
+type: long
+placeholder: Please try to be as specific as possible

A: Reid
id: reid
+specify: And what is your prefered Reid ride?

A: Merida
A: Specialized
A: Avanti
```
Here we have a **single** question with 5 answers. 2 of which have **specify** attributes. As previously said, a specify field will be of **type:short** by default, but we can override it to make it **long**. 

It is also worth noting that the **specifcy** field can have a title or not. In the first example we don't, because our answer has a title saying (specify) already. But on the second our answer is simply *Giant*, so we set one through *+specify: What makes Giant and alluring brand for you?*.

***
## Sections <a name="section"></a>
<br>

Sections are handy to group related questions. They reduce code repetition and make it easier to organize our data in blocks. A **section** acts as a page. They will end at the start of another section.

They also provide us with the opportunity to nest questions. That allows for us to determine datasets within that **section**:

```
S: Welcome to Back2bikes. Let's get you started
+id: gettingStarted

T: Personal details
+id: details
+type: short

A: Full name
+val: name

A: Address
+type: address
+val: residence

A: Date of birth
+type: date
+val: dob

A: Mobile number
+type: mobile
+val: phone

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
+id: routine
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
+val: name

A: Address
+type: address
+val: residence

A: Date of birth
+type: date
+val: dob

A: Mobile number
+type: mobile
+val: phone
```
Within **gettingStarted** we have another group: **details**. This could be useful when the **cycling** data is not relevant. Going further, if we don't need all of the user details at once, we can also ask for specific ids, such as **name** or **phone**.
The same applies to **Your cycling habits**

To keep it short, we have a **section** with two question groups determined by *Personal details* and *Your cycling habits*.

<br>

***
<br>

## Grid/table <a name="grid"></a>
<br>

NEEDS TO BE REVIEWED

Introduces a way for users to input data in a tabular manner. Basically just a new question **type**, but more complex.

As we start a new grid, we need to define what are going to be the columns **C**. They will act just like a question, with ids and types.

By default, the 

A **grid** can also be **open** and have a **size**. An open grid will always have an empty field in the last row to be filled. That means that **open** grids act as a table to be filled by the user. Each cell contains a field of **type: short** where the user will input data.

A numbered grid will act as an ordered list, where every row has a number in descending order. Both **open** and **numbered** are *off* by default.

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
Here we initialized a **grid** which is ordered in an ascending fashion through **+numbered**, where the last two lines will always be empty **+open: 2** so that the user can input more data.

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

As mentioned before, the **C** acts as a question, since technically it is one. The only difference now is that it is contained within the **grid**. And we have set the letter C as the container for it. The columns will go on indefinetly unless we have set a **+size** for it.

<br>

***

<br>


## Scores <a name="score"></a>
<br>

**Scores** are used for internal logic. They are used to help us classify answers.

Think of them as internal labels we use to make logic.

```
T: Regarding cycling habits
+h: We are trying to determine trends within cycling styles among staff
+id: cycling
+type: multi

A: I am comfortable in most types of bicycles in most situations
+val: all
+score: 100
A: I am comfortable in any type as long as they are appropriate to the occasion (road for asphalt, mountain for off road, etc..)
+val: matching
+score: 80
A: I feel confident in a bike, but usually avoid dropbars
+val: dropbar
+score: 60
A: The roads scare me a bit, but I'm generally fine as long as I have a bike that is easy to ride
+val: easy
+score: 40
A: I'm only confident cycling in small streets or the sidewalk
+val: sidewalk
+score: 20
```
Now say we have a complex form where we want to use some logic to determine the suitability of a future project. One part of this calculation involves cycling habits. Weights have been attributed to answers so we can use some simple logic. A very basic example would be: if score > 60 then viable.

It is a very simple example, but it illustrates the power that having scores gives us to make interactive and advanced forms.

<br>

***
<br>

## Conditionals <a name="conditional"></a>
<br>
TO BE REVIEWED

**Conditionals** are a way we have to determine if the questions is going to be needed or not. We basically set a condition for its existence.

Say we ask a question about some user preference. We could ommit a whole section relating to if the input was negative. This makes for a cleaner and more dynamic form. It just looks more professional.

The way it works is:

```
+cond: condition1 operator condition2

condition1 will be a value: id, value, score, number, and so on..
operator will be an operator ( + - = * / and so on..)
condition3 will be a value: id, value, score, number, and so on..
```
```
S: Volunteering with us
+id: volunteer

T: To be a volunteer in the workshop you have to be over 18 years of age. How old are you?
+type: num
+id: age

T: Your details
+type: short
+id: details
+cond: age > 18
A: First name
+val: fname
A: Last name
+val: lname

T: Thanks for the interest
+h: Because you are younger than 18 we can't take you in on the workshop. However we do need help with the development team. Would you like to register for the induction?
+type: single
+id: development
+cond: age < 18
A: Yes
+val: inductee
A: No
+val: disqualified
+skip: val = inductee = devTeam

T: We are sorry we can't accomodate you right now. Regardless, thanks for demonstrating interest in joining us.
+id: end
+cond: val = disqualified

T: Awesome! We look forward to seeing you on the workshop. You will be receiving a call from us to arrange your first day soon.
+id: newVolunteer
+cond: age > 18
```

Now it can get a little complex. Order and form design will matter a lot more now because we can make loops or odd jumps. For simplicity sake here, we have it all under the same **section**. Ideally, we would have multiple to make it easier to control the flow.

We have used **+cond** 4 times here:
```
T: To be a volunteer in the workshop you have to be over 18 years of age. How old are you?
+type: num
+id: age

T: Your details
+type: short
+id: details
+cond: age > 18
A: First name
+val: fname
A: Last name
+val: lname
```
Here we have set that the **details** question will only be shown if the **age** is over 18. Otherwise, the form will just keep going and ignore this question.
```
T: Thanks for the interest
+p: Because you are younger than 18 we can't take you in on the workshop. However we do need help with the development team. Would you like to register for the induction?
+type: single
+id: development
+cond: age < 18
A: Yes
+val: inductee
A: No
+val: disqualified
+skip: val = inductee = devTeam
```

Here we have set that the **development** question will only be shown if the **age** is less than 18. Otherwise, the form will just keep going and ignore this question.

It is worth noting that we have also used a **skip**. More on that on the next section.

The last 2 **cond** will be used to wrap this section up:
```
T: We are sorry we can't accomodate you right now. Regardless, thanks for demonstrating interest in joining us.
+id: end
+cond: val = disqualified

T: Awesome! We look forward to seeing you on the workshop. You will be receiving a call from us to arrange your first day soon.
+id: newVolunteer
+cond: age > 18
```
For a good design, we would have used a different section for the development team. But like we said, to illustrate the usefullness of **+cond**, and simplicity sake, we have it all under the same example.

As you can see, it can get complicated keeping track of which question will be shown or not. **skips** are usefull because of that. More on them below. For now, what we have here is that **cond** creates a condition that will determine whether or not the question is shown.

<br>

***
<br>

## Skips <a name="skip"></a>
<br>
TO BE REVIEWED

Skips save the users the trouble of going through sections that are not relevant for them. The simplest example would be a registration form for an event that is for people who are over 18 years of age. If under 18, then redirect to the end with a thank you note.

Just like what we did above in **conditionals**, we are going to keep the example short and do it all under a single section.

The way it works is:

```
+skip: condition1 operator condition2 = redirection

condition1 will be a value: id, value, score, number, and so on..
operator will be an operator ( + - = * / and so on..)
condition2 will be a value: id, value, score, number, and so on..
redirection will the location where the form will take the user if the set condition is met
```
```
S: Our cycling trip
+h: We have been getting a lot of suggestions for a longer cycling trip. Details are still to be announced, but we need to know who is interested, and when, so we can plan ahead.
+id: trip

T: To start off, some of your details
+id: details
+type: short
A: First name
+val: fname
A: Last name
+val: lname

T: Email
+type: email
+id: email

T: How old are you?
+type: num
+id: age
+skip: age < 18 = end

T: Which of these dates are most suitable for you?
+id: days
+type: multi
A: Any date is fine for me
A: Last weekend of August
A: Last weekend of September
A: Other (please specify)
+specify

T: Thank you for your interest. We will be in touch with more information in the future.
+h: Don't worry if you did not fit the criteria for this trip. There will be others. Just remember to check our newsletter.
+id: end
```
So here we have set that if the user age is below 18, the form will skip to the end

As previously stated, this is a simplified example. Ideally we would have different end sections for different outcomes.

<br>

***
<br>

## Logic blocks <a name="logic"></a>
<br>
TO BE REVIEWED

They enable us to write code freely. We need to open and close the brackets 
```
<l> </l>
```
There is no specific rule or syntax involved here. Examples would be for features that are not included in this wiki, since it would purely be javascript or any other language

```
<l>
 code
    codecode
        code
    codecode
 </l>
```

<br>

***
<br>

## Piping <a name="pipe"></a>
<br>

TO BE REVIEWED

Piping enables us to display data across our questions. They can either be **ids**, **values**, or any other **data path** As simple as that:
```
S: Lets get to know you
+id: rego

T: Some of your personal details
+id: details
+type: short
A: First name
+val: fname
A: Last name
+val: lname

T: Email
+id: email
+type: email

T: Date of birth
+id: dob
+type: date

T: Mobile
+id: mobile
+type: num

T: Awesome, {{fname}}. Would you like to subscribe to our newsletter?
+id: newsletter
+type: single
A: No, thanks
A: Yes, through {{email}}
A: Yes, but use this email instead
+val: secondaryEmail
+specify

T: Thank you so much for your interest. We will keep your details for future reference.
+id: end
```
In this case all we did was display the **values** and **ids** for first name and email in our answers. This makes for a more personal engagement with the user.

You can also set absolute paths:

```
T: Awesome, {{object.path.to.value}} would you like to subscribe to our newsletter?
+id: newsletter
+type: single
A: No, thanks
A: Yes, through {{email}}
A: Yes, but use this email instead
+val: secondaryEmail
+specify
```

<br>

***

<br>

## Back2Bikes registration form <a name="bikesRego"></a>

<br>

Following is a schema for the current <a href="https://staging.back2bikes.com.au/add">Back2Bikes registration form</a>
```
S: Let's get to know each other
+h: No need to register if you are already signing in on the computer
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
+id terms
A: I consent to Back2Bikes storing the information I have provided above. I understand that Back2Bikes will not disclose the above information without my express consent other than for reasons related to my engagement as a volunteer
```
<br>

***

<br>

## Quick invoices <a name="quickInvoice"></a>
<br>

Following is a form to issue quick invoices to people for servicing or parts. 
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


