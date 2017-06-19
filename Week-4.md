# Week 4
* [MVC Framework](#mvc-framework)
* [Templating Languages](#templating-languages)
* [camelCase and snake_case](#camelcase-and-snakecase)
* [JSON and YAML](#json-and-yaml)
* [Javascript](#javascript)
* [The DOM](#the-dom)
* [Jquery](#jquery)

## MVC Framework
The MVC Framework is a useful way of thinking about and organizing your code for a web app. Different languages have different preferred ways of organizing code, but it is usually a close variant to MVC.

MVC stands for:
* Model
* View
* Controller

Ok... but what are these things? Let's look at each one. Note, I like to think of things as MCV (model, controller, view) because that is how the data flows:

**Model**
Think of a model as equal to a class that you have created to represent something in your app. For example, in our animal-tracking app, we had a class to represent an Cow. The class is the model. The model can interact with the database (through an ORM) to retrieve data for a given instance of that class (a single cow). It can also perform functions that you have included in the class (eat, sleep, moo, etc.).

**Controller**
The controller is what handles an incoming request to your server and decide what it should send back to the user. In the web app we build last week, the controller contained the logic to generate a new joke and call the `render` function. In a bigger web app, the controller helps to decide which models to interact with and which functions to call on those models, in order to generate a response for the user.

**View**
This is what the user actually sees when they visit the page. It could likely be shown in html and have variables that are passed in from the controller. In our jokes web app, this was our template, called `home.html`. You could add HTML markup around what we had in that template so that the user sees something pretty instead of plain text

Why are these separations important? Most programs have thousands of lines of code or more. Using a predictable pattern helps you find bugs more quickly, presents a more straightforward flow, and is easier to maintain.

In reality, you could write an entire app in one file if you wanted to... BUT that would be a pain to manage. Following the MVC design pattern adds sanity to what you're building.

Luckily for us, Django is set up to use the MVC pattern out of the box, so you would have to try really hard not to adhere to it.

## Templating Languages
Templating languages help you include variables and logic inside a shell of static content. For example, on your web site, lot's of your content will be the same on every page, and lots of the content on a given page won't change depending on the user. But, there are certain elements you want to update, such as the user's name when they log in. Templating give you a way to do this.

Here is an example of some HTML that we could use on a site. This is the page a user sees after they login:
```
<!DOCTYPE html>
<html>
  <body>
    <div>
      Bluefin Retail
    </div>
    <h1>Welcome, Jason</h1>
    <p>This is your profile page</p>
    <p>Name: Jason Willis</p>
    <p>Phone Number: 3604640368</p>
    <p>Birthday: 02/13/1990</p>

    <h3>Past Transactions:</h3>
    <ul>
      <li>01/13/2017, $45.00</li>
      <li>09/27/2016, $15.00</li>
      <li>04/12/2016, $75.00</li>
    </ul>
  </body>
</html>
```
So, one approach could be to hand code a different file like this for each user. Then update the file by hand when the user makes a change. I hope you are cringing!

Templating makes this easier. Templating let's us use variables in our views so that we can add in content dynamically.

For this example, lets assume that our controller passes in the following as context (The controller, of course got the data from the model for the given user):
```
context = {
  'first_name': 'Jason',
  'last_name': 'Willis',
  'phone_number': '3604640368',
  'birthday': '02/13/1990',
  'past_transactions': [
    { 'date': '01/13/2017', 'value': '$45.00'},
    { 'date': '09/27/2016', 'value': '$15.00'},
    { 'date': '04/12/2016', 'value': '$75.00'},
  ]
}
```
Take a look at the data. You'll notice that it includes a few characteristics about the user, as well as a list of past transactions. Let's plug this data into our template using django's templating language. Then we can talk about what each part does.
```
<!DOCTYPE html>
<html>
  <body>
    <div>
      Bluefin Retail
    </div>
    <h1>Welcome, {{first_name}}</h1>
    <p>This is your profile page</p>
    <p>Name: {{first_name}} {{last_name}}</p>
    <p>Phone Number: {{phone_number}}</p>
    <p>Birthday: {{birthday}}</p>

    <h3>Past Transactions:</h3>
    <ul>
    {% for transaction in past_transactions %}
      <li>{{transaction.date}}, {{transaction.value}}</li>
    {% endfor %}
    </ul>
  </body>
</html>
```

Take a look at the code. Can you recognize what is going on?

There are two types of brackets in use:
* `{{` `}}` -- These brackets are for single-line functions, like simply accessing a variable that is passed in.
* `{%` `%}` -- These brackets are for multi-line functions, like a for loop. You'll notice that they come in pairs; there is an opening line and a closing line. The code above uses a loop to iterate through the transactions and create elements to represent them. Even though this line `<li>{{transaction.date}}, {{transaction.value}}</li>` only appears once in the code, it will be displayed three times on the page because it will be rendered once for each item in the `past_transactions` array.

The last major important thing that templates enable is using fragments. Fragments are snippets of template code that appear in multiple places in your site. Instead of having to write that code in every template, you can include it in one fragment and use that fragment in other template.

An example of this would be the title bar of a site. in the example above, let's consider these lines:
```
<div>
 Bluefin Retail
</div>
```
Let's say we have multiple pages in this site and we want the title to be displayed on all of them. We should make it a fragment!

To do this, we would create a file called `title_bar_fragment.html` and save it in our templates directory. Then, we will add the title bar code to that file. Lastly, we'll adjust our logged in template to include the title bar fragment. It would look like this when we're done:

**title_bar_fragment.html**
```
<div>
 Bluefin Retail
</div>
```

**logged_in.html**
```
<!DOCTYPE html>
<html>
  <body>
    {% include "title_bar_fragment.html" %}
    <h1>Welcome, {{first_name}}</h1>
    <p>This is your profile page</p>
    <p>Name: {{first_name}} {{last_name}}</p>
    <p>Phone Number: {{phone_number}}</p>
    <p>Birthday: {{birthday}}</p>

    <h3>Past Transactions:</h3>
    <ul>
    {% for transaction in past_transactions %}
      <li>{{transaction.date}}, {{transaction.value}}</li>
    {% endfor %}
    </ul>
  </body>
</html>
```

A cool part about fragments is that they can also use variables! If we want to use variables, we can just pass them into the fragment. Let's say we wanted the person's name to be the title of the site (silly, but just for example).

We could adjust our `title_bar_fragment.html` to look like this:
```
<div>
  {{first_name}} {{last_name}}
</div>
```
And change the line in `logged_in.html` where we call the fragment to look like this:
```
{% include "title_bar_fragment.html" with first_name=first_name last_name=last_name %}
```
There are lots more things you can do with templates, but this is a good start!

## camelCase and snake_case
After coding for a few weeks now, you have probably noticed that code employs some different capitalization schemes than traditional English. Each language has preferences for how to write variables, classes, etc. Typically things are written in `camelCase`, `snake_case`, or (sometimes) `PascalCase`.

* **camelCase**: Each word is marked by a single uppercase letter, except for the first letter (which is always lowercase)
* **PascalCase**: Very similar to camelCase but the first letter is also capitalized
* **snake_case**: Each word is separated by an underscore, no letters are capitalized

In python, variables are written in `snake_case`, and classes are written in `PascalCase`.
In javascript, typically everything is written in `camelCase`.

## JSON, YAML, XML
There are several ways to represent data in a coded form. JSON, YAML, and XML are three of the most prevalent. The goal of each is generally the same, provide a way to type in data that can be interpreted by other programs. They are a standardized way of communicating in code. Here are a few snippets to show what each looks like, along with some common mistakes people make when writing:

**JSON:**
* You can only use double quotes, not single quotes (`"` is what you want, not `'`)
* You cannot have trailing commas. This means as the end of an object, let last item will not have a comma after it. Look at `zipCode` as an example.
```
{
  "user": {
    "id": "12345",
    "firstName": "Art",
    "address": {
      "streetAddress": "444 Row St",
      "state": "WA",
      "zipCode": 39489
    },
    "transactions": [
      {"value": 45.34, "itemId": "2345"},
      {"value": 30.22, "itemId": "3456"},
      {"value": 20.00, "itemId": "4567"}
    ]
  }
}
```

**XML:**
```
<?xml version="1.0" encoding="UTF-8" ?>
<user>
  <id>12345</id>
  <firstName>Art</firstName>
  <address>
    <streetAddress>444 Row St</streetAddress>
    <state>WA</state>
    <zipCode>39489</zipCode>
  </address>
  <transactions>
    <value>45.34</value>
    <itemId>2345</itemId>
  </transactions>
  <transactions>
    <value>30.22</value>
    <itemId>3456</itemId>
  </transactions>
  <transactions>
    <value>20</value>
    <itemId>4567</itemId>
  </transactions>
</user>
```
**YAML:**
* This is completely based on spacing, so tabs and spaces before an item matter
```
---
user:
  id: '12345'
  firstName: Art
  address:
    streetAddress: 444 Row St
    state: WA
    zipCode: 39489
  transactions:
  - value: 45.34
    itemId: '2345'
  - value: 30.22
    itemId: '3456'
  - value: 20
    itemId: '4567'
```

There are many free services online to validate or translate data in these formats. Just google "YAML to XML" or "JSON validator". These can be very helpful when you are starting.

## Javascript
Javascript is a language that (now) can be used on the frontend (in a browser -- Chrome, Internet Explorer, etc, -- or mobile app -- iOS, Android --) or backend (node.js). This makes it extremely versatile. It is both loved and hated adamantly in the coding community. Regardless of whether it is a good or bad language, it is pervasive and will be important for you to know.

If you are interested in the history or Javascript, check out [this article](https://auth0.com/blog/a-brief-history-of-javascript/). In short, Javascript has evolved, but it's start was as a scripting language for the web that would be understandable by non-coders. It is also referred to as ECMA-script (Eck-ma-skript).

Javascript can be found in two major environments: the browser, and the node.js runtime. Much of the functionality of the language is the same between the two environments, but there are also key differences. You can access the browser javascript runtime by pressing `<Command> <Option> i` on your keyboard. You can access the node.js runtime by typing `node` into your terminal and pressing `<Enter>`.

#### General characteristics
The language uses objects heavily. You can think of an object as similar to the JSON example above, but it can also include functions as attributes. Here is an example of how we could represent a Cow:
```
var cow = {
  "name": "Bessie",
  "children": [
    "Jack",
    "Jill"
  ],
  "moo": function() { console.log('mooOOooOOoo')}
}
```
Paste this code into the browser or node runtime. Can you figure out how to access the attributes of the object? Can you make the cow moo?

Javascript syntax can vary greatly depending on which version of Javascript you are running. For example, here is a comparison of how writing a function would look in the version of Javascript that runs in the browser(1.7), vs. the highest version you can install in your node runtime(ES6).

**Browser**
```
function myFunction(variable) {
  console.log(variable)
}
```

**Newest version in node**
```
const myFunction = (variable) =>
  console.log(variable)
```

#### The browser
In the browser, you are limited to using whatever version of javascript the browser uses. This means that you cannot use the newest syntax being introduced to the language. So, if you are typing code into the console on your web browser, you should use the Javascript 1.7 standard.

Luckily, developers have written tools that can transpile current Javascript into older versions of javascript. One popular tool is called babel. Babel allows you to write a website using the latest javascript, but run it in an older version. In order to do this, you have to "build" your site in order to access it. This means, you need to run it through the babel transpiler before a normal browser will be able to understand it.

The browser also has access to some useful things by default. For example, the `window` or `document` object. Type either one of these into your browser console and press enter. You should see an object. Take a look at this and see what is in there. Pretty useful stuff! You can type almost any letter into your browser and it will start to autocomplete to a variable name. Lot's of things available to you!

#### node.js
Node is what is used for javascript running outside of the browser. For example, if you want to write a server in javascript (similar to what we have practiced with django) you can use node.js. With node, you have more flexibility about which version of javascript you are running. However, many cloud hosting solutions are still limited, so backend node implementations will likely still use a transpiler like babel.

If you try to type `window` or `document` in the node runtime, you will notice that you don't have access to those variables. They are specific to the browser.

:white_check_mark: Do the [codecademy javascript course](https://www.codecademy.com/learn/learn-javascript)

:white_check_mark: Spend some time reading [Eloquent Javascript](http://eloquentjavascript.net/) (Scroll down to table of contents, it's free!). Don't feel like you need to finish it right now, but I would devote time to reading it regularly and then use it as a reference for questions.

## The DOM

Resources:
* [What is the DOM?](https://css-tricks.com/dom/)
* [The Document Object Model](http://eloquentjavascript.net/13_dom.html)

## Jquery
Jquery is a javascript library that helps make interacting with the DOM easier. You can use it by either downloading the package from NPM, or, simply including a line of code to include it in your base html. In this course we will be focusing on using React for the frontend. When you use React, you shouldn't need Jquery. However, it is still good to know about and to know how to use for several reasons:
* Lots and lots of sites use Jquery in some capacity
* Sometimes you may just want to throw together a landing page or simple site and React is overkill
* You likely will see examples using Jquery when you good answers to questions. Knowing how to recognize it can reduce your confusion about why it won't work in plain javascript

The shortcut for jquery, once it is loaded on a website is `$`.

An example of how jquery can make javascript syntax simpler can be seen below. The follow code will search the window for any instances of the class `.highlight`.

**Vanilla Javascript:**
```
document.getElementsByClass('.highlight')
```
**Jquery:**
```
$('.highlight')
```

Jquery also has a host of helper functions that Javascript does not come with out of the box.

:white_check_mark: Do the [codecademy jquery course](https://www.codecademy.com/learn/jquery)

:white_check_mark: Create a simple To-do list using jquery.
* For version one, simply be able to add items to the list
* If you feel good about your skills, add additional features you would want on your todo list (check off, remove, etc.)
