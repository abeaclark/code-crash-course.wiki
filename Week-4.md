# Week 4
* [MVC Framework](#mvc-framework)
* [Templating Languages](#templating-languages)
* [camelCase and snake_case](#camelcase-and-snakecase)
* [JSON and YAML](#json-and-yaml)
* [Javascript](#javascript)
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
    { 'date': '01/13/2017', value: '$45.00'},
    { 'date': '09/27/2016', value: '$15.00'},
    { 'date': '04/12/2016', value: '$75.00'},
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
    {% for transaction in transactions %}
      <li>{{transaction['date']}}, {{transaction['value']}}</li>
    {% endfor %}
    </ul>
  </body>
</html>
```

## camelCase and snake_case
## JSON and YAML
## Javascript
## Jquery