# Week 5

* [REST APIs](#rest-apis)
* [Secrets Management](#secrets-management)
* [sdks](#sdks)
* [Status Codes](#status-codes)
* [Authentication](#authentication)
* [Integrating with APIs](#integrating-with-apis)
* [Models and Migrations](#models-and-migrations)
* [Common Architectures](#common-architectures)
* [Django CRUD app](#django-crud-app)

## REST APIs
What is an API? An API is an interface that allows you to interact with another system. We are going to focus on web APIs, which are a series of URL endpoints that create the interface for another website.

Have you ever noticed that URLs have a pattern? They do! REST is a specification that defines a general pattern to use when developers design an interface for other developers to access over the internet. It is NOT the only way to design an API, but it is a popular one.

At the core, a REST API is designed around resources. Let's think of resources as a class that models a real-life thing. To demonstrate, let's image we have a system with the following resources:

* User
  - A user may have many animals
* Animal

We have learned that the most common operations you will need to do are CRUD operations (Create, Read, Update, Destroy). The REST framework helps you create an interface to do this.

The framework makes use of different types of requests. For our example, we will stick to `GET`, `POST`, and `DELETE` requests, but you may see things like `PATCH` or `PUT`.

`GET` requests are used to read data, without modifying anything on the server
`POST` requests are used to modify data on the server or perform an action

Here are a few endpoints you could create for this system. Note: `<ID>` symbolizes an ID of the given resource such as `12AKFJ34` or `SKJDSDLKJ2323` that uniquely identifies it.
```
# Display all of the users in the system
GET /users

# Display a single user, identified by their <ID>
GET /users/<ID>

# Create a single user (you would send up data like first_name, last_name, etc. to populate the user instance)
POST /users

# Update a single user (you would send up data that you want to change about a user)
POST /users/<ID>

# Delete a single user
DELETE /users/<ID>
```

Additionally, routes can give you access to nested resources:

```
# Display all of the animals owned by a single user
GET /users/<ID>/animals

# Create an animal that is owned by a user
POST /users/<ID>/animals
```

:white_check_mark: Download the [Postman Client](). This is a helpful tool that allows you to make API requests to test. You can also do this on the command line using [curl](https://zaiste.net/posts/introduction_to_curl/), but postman is a better UI. See if you can get a response back from one of these APIs. Play around a bit to get the hang of it:
 * [Github API](https://developer.github.com/v3/repos/#list-your-repositories) The base URL is: https://api.github.com/
* [Star Wars API](https://swapi.co/)
* [Hacker News](https://github.com/HackerNews/API#items)

NOTE: some APIs, or some parts of APIs will require Authentication. We'll cover this later.

Resources:
* [REST Beginners Guide](https://code.tutsplus.com/tutorials/a-beginners-guide-to-http-and-rest--net-16340)

## Secrets Management
When building a site, it is very likely that you will need to include sensitive values that you do not want to expose to the world. How do you keep these safe?

Here are some important things to keep in mind
* And values included in code that will be sent to the client (think an HTML page, javascript frontend app, iOS app, android app, etc.) can be accesses by anyone who downloads/accesses.
* github is accessible to anyone, so don't check private values into git.
* The backend is the only safe place to keep secrets

Many APIs will provide you with multiple keys. One will usually be called the `client key` or `public key`. The words client and public let you know that it is ok for this value to be exposed on the frontend. Conversely, if you see `private_key`, `api_key`, `secret_key` or something like this, you should assume it should be safeguarded.

To manage your secret keys while developing locally (on the backend), I recommend something like [dotenv](https://github.com/theskumar/python-dotenv). The basic steps are:
* Create a file called `.env` in your home directory.
* Save your secrets in `.env` in the format `SECRET_NAME=SECRET`, with one secret per line
* Follow the instructions to add code to your project to source the secrets on startup
* Adjust your `settings.py` file (for django) to get the secret from the environment and set it to a variable in that file

When you want to deploy, services like Heroku have an interface for you to add Environment Variables. This is where you would put the variables that you defined in your `.env` file.

## sdks
Some APIs can get VERY big. Or, they may have a series of API calls you need to make to accomplish a given task. Or perhaps you call the APIs a lot in your application and you want an easy way to do so. In these cases, finding or writing an sdk makes sense.

What is an sdk? An sdk is code that consumes an API. It is a series of helper methods to make calling the API easier.

For example, in python to call an API to get a story within a project, I may need to do something like this:
```
import requests
base_url = 'https://api.com'
project_id = '123'
story_id = 'ABC'
url = self.base_url + '/projects/' + project_id + '/stories/' + story_id
story = requests.get(url, headers={'Authorization': 'Token 123123123'})
return story.json()
```
Wouldn't it be annoying to have to write this much code in each place we want to see a list of stories? We should turn this into an sdk function:

```
import requests
base_url = 'https://api.com'
def getStory(project_id, story_id):
    url = self.base_url + '/projects/' + project_id + '/stories/' + story_id
    story = requests.get(url, headers={'Authorization': 'Token 123123123'})
    return story.json()
```
Now, anywhere we need to get a story, we can simply do it like this
```
story = getStory('123', 'ABC')
```
Much easier. If we have several of these functions, we can enclose them all inside of a class. Then, the class becomes the sdk. To use it, we can simply instantiate an instance of the class, and then call any of the sdk methods on it.

Here is an example of what an sdk class could look like:
```
import requests

base_url = 'https://api.com'

class MySDK:
    __init__(self, auth_token):
        self.auth_token = auth_token

    def getStory(project_id, story_id):
        url = self.base_url + '/projects/' + project_id + '/stories/' + story_id
        story = requests.get(url, headers={'Authorization': 'Token ' + self.auth_token})
        return story.json()

    def updateStory(project_id, story_id, data):
        url = self.base_url + '/projects/' + project_id + '/stories/' + story_id
        res = requests.patch(url, data, headers={'Authorization': 'Token ' + self.auth_token})
        return res.json()
```
This sdk allows you to initiate it with an `auth_token`. This is a common authorization measure for APIs that you include in a header. Then, you can call any of the two helper methods with their associated data. So, using the sdk would look like this:

```
sdk_instance = MySDK('ASLKJF2342SK')

story = sdk_instance.get_story('ASLKJ3934K', 'KLJFDKDF49K')

sdk_instance.update_story('ASLKJ3934K', 'KLJFDKDF49K', { 'name': 'Get this story done!' })
```

Take a look at the following sdks to see how it looks in real use cases:
* [Zillow SDK](https://github.com/seme0021/python-zillow/blob/master/zillow/api.py)
* [Fitbit](https://github.com/orcasgit/python-fitbit/blob/master/fitbit/api.py#L164)

Check these Javascript versions out for extra practice:
* [Yelp](https://github.com/olalonde/node-yelp/blob/master/src/index.js)
* [Weather](https://github.com/noazark/weather/blob/master/lib/weather.js)

## Status Codes
The HTTP Protocol uses number codes to notify of errors. I'm sure you've seen a 404 error before when you try to visit a page that doesn't exist. These codes are VERY helpful when working with APIs because they can help you know what is going on. If you don't get the response you are hoping for from the API (200), then you can look at the code to see if the problem was that you have the wrong url (404), Your request is malformed (400), you are not authenticated / missing token (403), or another common error.

Here are some resources to learn about status code:
* [Common HTTP Errors](http://www.hongkiat.com/blog/common-http-errors/)
* [Status Codes Reference](https://www.smartlabsoftware.com/ref/http-status-codes.htm)

## Authentication
When you visit a site like Facebook or Twitter, how does the site know who you are? How does it know to show you *your* news feed and not your brother's news feed?

Websites use different forms of Authentication to verify who you are and then deliver the content you are authorized to access.

Generally, authentication usually happens by using a unique identifier that is sent in a header of a request. See below for brief descriptions of common authentication practices:

### No Auth
One option is to have no auth. This is ok for sites where you don't need to customize much for the user, or show them anything that is unique to them. This may work if you have a static blog, for example, where you want to show the same content to everyone. To use no auth, you simply send requests without any special headers or parameters.

### Session Auth
Session auth is generally used in systems where the backend server also sends down the html content for the user. On the first request, the server sends a unique token that is saved in the browser and sent up with each subsequent request.

### Basic Auth
Basic auth asks you to send a username and password with your requests. This is pretty uncommon these days because it is less secure to send these important credentials with every request. Instead, other authentication schemes ask you for these credentials once, then swap them for a unique token that the server will recognize

### Token Authentication
Token Authentication involves the server assigning a token that uniquely identifies the user. In some cases, this token may have an expiration time, where it is no longer valid. In those cases, the server typically also provides an endpoint where you can "refresh" a token. This means you trade your token that will soon expire for a fresh one that has a longer expiry. This is used to help keep people logged in if they visit the site within a time frame, but log them out if not. One popular token type is called JSON Web Token. This token allows you to include other meta information imbedded inside the token.

### oAuth
oAuth is a protocol that is used to log in using another service's login. You have most definitely done this. Anywhere you see a button that says "Log in with Google", or "Log in with Facebook", oAuth is being used.

## Integrating With APIs
It's time to practice working with APIs. We can work with APIs on the frontend or backend, so we will practice both!

### Frontend (Javascript)
Let's show off our github account to people! We will add a list of our github repositories to our personal site so that people know how good at coding we are.

We will be using the [List User Repos endpoint of the github api](https://developer.github.com/v3/repos/#list-user-repositories)

Take a few minutes to see if you can get the API to work for you in [Postman](https://www.getpostman.com/). You should be able to make a `GET` request, inputing your own github username, and see a list of your repos.

For me, the request looks like this:
```
GET https://api.github.com/users/abeaclark/repos
```
Let's look at the response. We get an array with objects inside. Each object represents one of our repos. You can look through the attributes to see all of the information that is available to you regarding that repo. Github even gives you other urls you can request to see expanded information.

Let's add this to our mobile site. To do so, we will need to use javascript. So, let's create another file called `main.js` in the root directory of our project.
```
touch main.js
```
This is where we will put the javascript we are using.

To make things more fun, let's require people to press a button in order to see our repositories (instead of just displaying them)

This means, that we will need to add a few things to our html file:
* A button that fires of a javascript request when it is pressed
* A container that will hold the repo names when we get them back

In our JS file, we will need the following:
* A function that requests our current repos from github when a button is pressed
* A function that adds the repos list to the HTML

Take a few minutes to try to do this on your own. It's ok if you get stumped for a little while (Even I did for a bit creating this demo).

Here is how I would approach it:

**index.html:**
```
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="main.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
  </head>
  <body>
    <div class="container">
      <h1>Abe's site</h1>
      <p>Hello everyone!</p>
    </div>
    <button id="showRepos">
    Check out my Repos!
    </button>
    <ul id="repoContainer">
    </ul>
    <script src="main.js"></script>
  </body>
</html>
```
**main.js:**
```
jQuery(document).ready(function($) {

  function getRepos() {
    $.get("https://api.github.com/users/abeaclark/repos")
      .then(function(data) {
        var repoContainer = $('#repoContainer')
        displayRepos(repoContainer, data)
      })
  }

  function displayRepos(container, repos) {
    $.each(repos, function(index, repo){
      container.append('<li>' + repo.name + '</li>')
    })
  }

  var button = $('#showRepos')
  button.on( 'click', getRepos) 
});
```

A few notes:
* I required jquery in my html document so that I could use some of Jquery's methods (some helpful methods that Javascript doesn't have)
* I wrap my javascript/jquery code in a function `jQuery(document).ready(function($) { ... })`. This makes sure that your javascript doesn't run until the browser has finished rendering the DOM. If you don't do this, you'll notice some very annoying and hard to debug errors
* I assign the elements that I want to change an `id` so that I can find them easily in my javascript
* Inside `getRepos` I use the javascript promise that jquery `$.get()` returns to wait to display the repos until after they have returned from the API call

If you are feeling excited by this activity, try adding some of these:
* Style this list to look nice
* Also show the description for each repository
* Allow the user to input a github username and retrieve the repos for that user
* Be prepared for an error in the API call. Add a [`.catch`](http://odetocode.com/blogs/scott/archive/2015/10/01/javascript-promises-and-error-handling.aspx) function that will show an error on the screen when the API request fails.

#### CORS
CORS ([Cross Origin Resource Sharing](https://jvaneyck.wordpress.com/2014/01/07/cross-domain-requests-in-javascript/)) is a security measure that servers use. You can read up on it, but the details are a little hard to swallow at first. What you need to know is that often API requests will fail if you are serving your file directly from the file system. That is what we were doing in the example above. And example of this can be seen if you open your `index.html` from above and reveal the developer console (`<COMMAND>` `<OPTION>` `i`). We are going to make a call to another API that enforces this standard.

Paste this code into your web console (To get an inspirational quote from [this API](https://quotesondesign.com/api-v4-0/):
```
$.get('http://quotesondesign.com/wp-json/posts')
```
You should see an error come back that looks like this:
```
XMLHttpRequest cannot load http://quotesondesign.com/wp-json/posts. The 'Access-Control-Allow-Origin' header has a value 'http://localhost:8000' that is not equal to the supplied origin. Origin 'null' is therefore not allowed access.
```
This error cost me nearly 15hrs at the first hackathon I attended. One common reason for this error is that you are not serving your content from a web server, you are just opening the file directly from your computer. You can tell this because if you look in your URL bar, you will see something like this:
```
file:///Users/<USERNAME>/Desktop/test/index.html
```
When you serve files using a web server, it will look more like this:
```
localhost:8000
```
But, we really want to include and be able to test this API. How can we? Well, we need to server our files on a server.

Luckily there is a simple way to do this using a built-in python function. In your terminal, navigate into the base directory for your site (where you have `index.html`). Then run this function:
```
python -m SimpleHTTPServer
```
You will see something like this:
```
Serving HTTP on 0.0.0.0 port 8000 ...
```
That means that your site is being served on a simple web server on port 8000.

To see your site, visit [http://localhost:8000](http://localhost:8000)

Now, let's try the API command from before:
```
$.get('http://quotesondesign.com/wp-json/posts')
```
It should work! If you change the code like this, you should see the response printed:
```
$.get('http://quotesondesign.com/wp-json/posts').then(function(data){ console.log(data)})
```
You may sometimes see this error for other reasons (such as leaving out an API key), but this is always a good thing to check first!

### Backend (Python)
If we can access APIs on the frontend, why would we want to do it on the backend. There are a few reasons, but one of the most important is when you are required to use secret keys to access the API. If we include the keys on the front end, they will be accessible to anyone. This is a problem. Let's say you are using an API that costs you $0.01/request. If someone gets ahold of your key, they could make unlimited requests on your account and rack up quite a bill!

Let's practice this. We'll modify our service so that people can text the joke to a friend!

Here is an overview of how we'll do this:
* Create another Controller (Called `View` in Django) that will accept the phone number and call the Twilio API to send a text
* Add a text input and a button to our current joke page that allows someone to send us their phone number
* Add message on the front end to show that the text was sent successfully
* Add backend code to call the Twilio API inside of our controller

Let's add another url and controller to the app. We'll send the phone number and the text of the joke to this endpoint. Then, this endpoint will trigger the Twilio API to send a text message. Then it will let our frontend know that everything worked (Or send back error text if it didn't).

Create a new controller inside your `views.py` file. You can add it underneath your `Home` class. You will also need to import `HttpResponse`:
```

from django.http import HttpResponse
from django.views import View
from django.shortcuts import render
from django.http import HttpResponse
import pyjokes

class Home(View):
   ... Your Home Code here ...

class TextJoke(View):
    def post(self, request):
        print(request.POST)
        return HttpResponse("Success")
```
Then we need to add this to our `urls.py` file. Add the import and a line to the `urlpatterns`.
```
from django.conf.urls import url
from django.contrib import admin
from jokes.views import Home, TextJoke

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^', Home.as_view()),
    url(r'^send-text', TextJoke.as_view()),
]
```
Great! Let's visit our new endpoint to check it out. Run your server and visit [http://localhost:8000/send-test](http://localhost:8000/send-test).

Interesting...I saw the same exact page as our based route. There was a funny joke, but not what I was hoping to see.

Why isn't it working correctly? Well, it has to do with the order that our urls are listed in. Since the urls use regex, Django starts testing the requested url from the top down in the url list. In our case, it looks at `r'^'` first (which corresponds to nothing after the base url). The problem with this is that EVERY url will match this pattern, because there isn't really any pattern to match. The way around this is the change the order of our urls. Bump the home page url down to the bottom of the list:
```
from django.conf.urls import url
from django.contrib import admin
from jokes.views import Home, TextJoke

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^send-text', TextJoke.as_view()),
    url(r'^', Home.as_view()),
]
```
Now if you refresh the page, what happens? I got a white screen. What were you expecting? I was expecting the text "Success". Hmmm... Why isn't it working?

Go back to your `views.py` file and compare the code for the `Home` view with the code for the `TextJoke` view.

One important difference is the name of the function inside the class. In the `Home` view, the function name is `get`, but in the `TextJoke` view, the function name is `post`. You probably guessed, this determines how you are able to access the endpoint. If we want to get the response we are looking for, we need to send a post request to that endpoint.

By default the web browser performs a `get` request when you type in a url. To do a post request, let's use Postman.

Do a POST request to [http://localhost:8000/send-text](http://localhost:8000/send-text)

You likely got another error (Do you hate me yet???). Mine has a lot of text output, but this is the main part:
```
<p>CSRF verification failed. Request aborted.</p>
<p>You are seeing this message because this site requires a CSRF cookie when submitting forms. This cookie is required for security reasons, to ensure that your browser is not being hijacked by third parties.</p>
```
Feel free to research about [CSRF verification](http://www.squarefree.com/securitytips/web-developers.html#CSRF). In short, it is a security measure to make sure that it is the frontend of your site talking to the backend and not someone trying to pretend they are your frontend. This is important if you are serving your html from you backend (That's what we are doing in this example).

What's the solution? Well, Let's move on to the next part of our current project, and we'll see how it is handled.

Let's edit our template to add a form that will call our API endpoint.
```
Check out this funny joke: {{ joke }}
<br>
<br>
Text yourself this joke:
<form action="/send-text/" method="post">
	{% csrf_token %}
    <label for="phone-number">Phone Number</label>
    <input id="phone-number" type="phone-number" name="phone-number">
    <input type="hidden" id="joke" name="joke" value="{{joke}}">
    <input type="submit" value="Send Text">
</form>
```
Take a look at the code above:
* The `input`s are wrapped in a `form` element. This automatically sends the data to the url in the `action` attribute
* The `action` attribute is directed to the endpoint we created and then `method` makes sure it is a POST request
* The `{% csrf_token %}` takes care of the security issue we ran into earlier (Django makes this easy)
* The `label` and `input` for the phone number make it clear to the user where to type their number
* The `input` for the joke is hidden, and the value is set to `{{ joke }}`. This means that the current joke will be sent to our endpoint as well
* The final input is of type `submit`. This means it is will be a button that submits the form and calls the `action` method

Refresh your browser on the home page. you should see the form. Give it a try!

You will be taken to the new page at `/send-text/` that shows success!

Next, sign up on [Twilio](https://www.twilio.com/) for an account. Each account comes with test account credentials, so you shouldn't have to pay any money up front.

Go to ` Phone Numbers > Tools > Test Credentials ` ([Direct Link](https://www.twilio.com/console/phone-numbers/dev-tools/test-credentials)) and take note of these two test keys; You will need them to access the API:
* TEST ACCOUNT SID
* TEST AUTH TOKEN

Install the twilio python sdk
```
pip install twilio
```
Then, add code to send a text message to your `views.py`. I broke it out into a helper method called `sendTextMessage`.
```
from django.http import HttpResponse
from django.views import View
from django.shortcuts import render
from django.http import HttpResponse
import pyjokes
from twilio.rest import Client

# Your Account SID
account_sid = "AC23ca8d59856f5a920b63242af3b8b9e2"
# Your Test Auth Token
auth_token  = "ce26ed0fb2dc5513e85d6c3ba716c1d9"
# Instantiate the twilio SDK with your values
client = Client(account_sid, auth_token)

# Helper method for sending text messages
def sendTextMessage(phone_number, body):
    return client.messages.create(
        to=phone_number,
        from_='+15005550006',
        body=body)

class Home(View):
    def get(self, request):
        context = {
            'joke': pyjokes.get_joke()
        }
        return render(request, "home.html", context)

class TextJoke(View):
    def post(self, request):
        print(request.POST)
        phone_number = request.POST.get('phone-number')
        joke = request.POST.get('joke')
        try:
            sendTextMessage(phone_number, joke)
        except:
            return HttpResponse("There was an error sending the message")
        return HttpResponse("Success")
```
Above, you will also noticed that I wrapped the `sendTextMessage` helper method in a Try/Except block. A Try Except block is a common pattern found in programming languages. You use it when you have a part of your code that may throw an error if something goes wrong. In this case, we wrap the `sendTextMessage` helper method in a Try block because if there is an error, we want to display a different message to the user. The except block determines what happens if the try block finds an error.

In this case, we want to return the text "There was an error sending the message" if there is an error calling twilio, but return "Success" if not. A great place for a Try/Except block.

Now, if you run this code and submit a valid phone number, you should see "Success" on the new screen. If you input an invalid phone number, you should see the error message.

One thing you probably noticed is that in either case, you don't actually get the text message. This is OK! Unfortunately, Twilio actually doesn't let you send a real text message with test credentials. For that you need to sign up for a real account and pay a little money. Your choice if you would like to! But, we can still practice as if the text message is being sent, because if the twilio code doesn't return an error, we know it worked!

Congrats! You've got a form that calls an API.

## Models and Migrations
Up to this point, we have been running without a database. This means that we have no reliable way to persist data on the server. Let's look at how to set up a database to work with Django. This will allow us to persist data in our models and will finally get rid of this annoying error you have been seeing:
```
You have 13 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
```

### Postgres
Postgres is a popular SQL-based database. Another popular one you may have heard about is mySQl. They are pretty similar, but for not we will use postgres.

You should have already installed postgres on your system in Week 1. Check to make sure Postgres is running by typing:
```
psql
```
If it says command not found, then you need to run these commands from Week 1 to install and start Postgres:
```
brew install postgresql && brew services start postgresql
# Note: type `brew tap homebrew/services` first if you do not have brew services
```
If you get an error that says that it couldn't connect to the server, you probably just need to start the server:
```
brew services start postgresql
```
Most likely you got the following error:
```
psql: FATAL:  database "<YOUR USERNAME>" does not exist
```
Here is why you get that error: the command `psql` is designed to bring you into a REPL that gives you access to one of your local databases (Your single postgres installation can host lots of DBs). By default, it assumes that you are trying to access a database that is named your username. For example, my username is `Abe`, so postgres looks for a database called `Abe` to give you access to.

Well, we haven't created any databases yet, so it has nothing to access. Create one now that is named that same as your username:
```
createdb `whoami`
# Note: `whoami` returns your username, you can try running it on its own to experiment
```
Great, now run `psql` again.
You should see something like this:
```
psql (9.6.3)
Type "help" for help.

<YOUR USERNAME>=#
```
This means that we are inside your Postgres REPL for the database named after your username. We can do lots of stuff in here, like create tables, add rows, delete things, etc. But for now, let's practice the most important command (exiting the REPL). You may be inclined to try `<control> C` or `exit`. These won't work. Here is the command that gets you back out:
```
\q <enter>
```
Now you should be back into your standard terminal.

In order for Django to access postgres, you will need to set up two things:
* A database instance for this specific postgres app to write/read data to/from
* A postgres "user" for the Django app to use to access the postgres DB (think, username and password)

Let's set this up with the following commands. For this practice, we'll be creating a new Django App called "django_with_postgres", so let's use that name for our database and db user as well:
```
# Enter the postgres REPL
psql

# Create a DB for your new Django app to use
# NOTE: All lines in the postgres REPL must end with a semicolon
CREATE DATABASE django_with_postgres;

# Create a user for your app to use and assign it a password
CREATE USER django_with_postgres_user WITH PASSWORD 'myPassword';

# Give the user you just created access to all actions on your postgres DB:
GRANT ALL PRIVILEGES ON DATABASE django_with_postgres TO django_with_postgres_user;

# Exit
\q
```
### Set up Django to Access Postgres
Let's create a new Django project that we will use to experience with models, migrations, and postgres.
```
# Move to your projects directory
cd ~/projects

# Create a new django project called `django_with_postgres`
django-admin startproject django_with_postgres

cd django_with_postgres

# create a virtual environment for our new project and activate it
# Subsitute your user name for <USER_NAME>
# If you don't know your user name, type this command `cd && cd .. && ls`. You should see it there.
virtualenv -p /Users/<USER_NAME>/.pyenv/versions/3.6.0/bin/python3.6 venv
source venv/bin/activate

# We'll need to reinstall Django in the local scope so that the app has access to it
pip install django

# Create a requirements.txt file to track our dependencies
touch requirements.txt

# Write all currently installed packages to our requirements.txt file
pip freeze > requirements.txt
```
Make sure your new app runs, debug any errors if not
```
python manage.py runserver
```
Postgres requires a special package to work, install it and add it to `requirements.txt`
```
pip install psycopg2
pip freeze > requirements.txt
```
Alter the Django config to use postgres instead of sqlite. Change the `DATABASES` section of `settings.py` to include the details needed for postgres.
* `NAME` should be the name of the database you created earlier (I called it `django_with_postgres`)
* `USER` should be the user you gave access to the database (I used `django_with_postgress_user`)
* `PASSWORD` should be the password you set earlier (I used `myPassword`)
* Postgres runs on port 5432 of localhost by default

Note that for a real project, you should keep things like passwords using a safer method. 
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'django_with_postgres',
        'USER': 'django_with_postgres_user',
        'PASSWORD': 'myPassword',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

### Models & Migrations
Let's test out our database connection by creating and running our base migrations. Migrations are files that tell your database what SQL commands it should run to set it up in the way you intend to use it. Luckily, Django takes care of creating these for us based on how we design the model structure. As you have seen by the following error whenever you start the server, there are already some outstanding migrations that need to be run:
```
You have 13 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
```
We haven't made any models yet, but Django has some built in models and configurations that it stores in the database. For these, it has already created the migrations, but we need to run them. Even though Django has already created these migrations we will still run through both vital steps for migrations:
* create migrations (Django looks at the current state of the code and adds any migrations needed to make the database match the model structure)
* run migrations (Django applies all of the migration files that have not yet been run to you postgres database)
```
# Make the migrations. Since we haven't created any models yet, you will see "No changes detected"
python manage.py makemigrations

# Run the migrations to alter the postgres DB
python manage.py migrate 
```
Now that we have postgres set up, let's add our first model. Django models are just like python models, they can have associated attributes and functions. For now we'll just focus on the attributes. The attributes will actually become items that are saved into the database. We'll create a few simple models that we designed earlier when we talked about database schemas. 

Table Name: Owner

column	role
id	primary key
name	attribute
age	attribute
address	foreign key

Table Name: Pet

column	role
id	primary key
name	attribute
breed	attribute
owner	foreign key

Table Name: Address

column	role
id	primary key
street_address	attribute
zipcode	attribute
state	attribute

Let's create a new "apps" (directory) at the root of the project to hold the apps (subsections) of this django projects. Then, let's create a diretory called `animal_tracker`. To represent these models in code, create a folder called `models` inside the `animal_tracker` directory. At each level, we'll make sure to create an `__init__.py` so that Django sees them.
```
mkdir apps
touch apps/__init__.py
mkdir apps/animal_tracker
touch apps/animal_tracker/__init__.py
mkdir apps/animal_tracker/models
```
Now, create a file for each of the models we want to represent. Also, create the `__init__.py` so that Django knows about this directory
```
cd apps/animal_tracker/models
touch __init__.py
touch owner.py
touch pet.py
touch address.py
cd ../../..
```
Next, we need to add the attributes for each model so that Django knows what the database tables should look like.

:green-check-mark: Read about how Django Models work:
* [Django Models](https://docs.djangoproject.com/en/1.11/topics/db/models/)

There are few key things that you need to do when writing models files:
* Inherit from the Django base model class at `django.db.models`
* Choose the appropriate field type for each attribute (`CharField`, `IntegerField`, etc.) and add any needed additional information (default value, character length, etc.)
* Make any linkages (One-to-One, One-to-Many, Many-to-Many)

If you are feeling brave, read through the documentation on Django models and try to create the models files to represent the three tables above.

Note that it is also helpful to import all of your model files in the the `__init__.py` file. This will make it so that when you want to import one of your models into a file somewhere else in your project you can import them in a concise manner:
```
# This is what it can look like if you import your models into __init__.py
from django_with_postgres.models import Owner, Pet, Address

# Otherwise, you have to import them from their individual files like this (lame!)
from django_with_postgres.models.owner import Owner
from django_with_postgres.models.pet import Pet
from django_with_postgres.models.address import Address
```
Here are my solutions:
#### __init__.py
```
from .owner import Owner
from .pet import Pet
from .address import Address
```
#### owner.py
```
from django.db import models
from apps.animal_tracker.models import Address

class Owner(models.Model):
    name = models.CharField(max_length=128, null=True)
    age = models.IntegerField(null=True)
    address = models.ForeignKey(Address)
```
#### pet.py
```
from django.db import models
from apps.animal_tracker.models import Owner

class Pet(models.Model):
    name = models.CharField(max_length=128)
    breed = models.CharField(max_length=128)
    owner = models.ForeignKey(Owner, related_name='pets')
```
#### address.py
```
from django.db import models

class Address(models.Model):
    street_address = models.CharField(max_length=256)
    zipcode = models.CharField(max_length=5)
    state = models.CharField(max_length=2)
```

Make your files look like this (or try your own version if you want) and run:
```
python manage.py makemigrations
```
It probably says:
```
No changes detected
```
Ah, man! We just made a bunch of changes to our models files but Django doesn't seem to see them. Why not?

Well, we never added this new app to our `settings.py`, so Django doesn't know about it. Do that now:
```
# settings.py
...

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'apps.animal_tracker',
]

...
```
Now run `python manage.py makemigrations` again.

It likely still says `No Changes Detected`. This is because it is the first time we are running migrations on the `animal_tracker` app. The first time, we need to specify the name of the app after the `makemigrations` command:
```
python manage.py makemigrations animal_tracker
```
Now, you should see the successful operation:
```
Migrations for 'animal_tracker':
  apps/animal_tracker/migrations/0001_initial.py
    - Create model Address
    - Create model Owner
    - Create model Pet
```
Next, we need to apply the migrations:
```
python manage.py migrate
```
Great, so now our DB should reflect the model structure in our app. Let's test it out.

To test it, we will make use of Django's build in `shell` command. This puts you into a python REPL but it also loads all of the Django models and configuration so that you can access your application programmatically through the command line. It is great for testing models and connections.

Open the Django Shell:
```
python manage.py shell
```
Now we are in a python REPL. We want to test out our models. To do so, we need to import them into the REPL session.
```
# The asterisk is a wildcard which means to import all of the models mentioned in the file (in this case apps/animal_tracker/models/__init__.py )
from apps.animal_tracker.models import *
```
Now we can do several commands to test that our models are working:
```
# Create an Address
address_instance = Address.objects.create(street_address='123 Main St', zipcode='99231', state='CA')

# Check to make sure that attributes are being set
# This should return `99231`
address_instance.zipcode

# This method shows you all of the addresses in the database
# There should currently be one address
Address.objects.all()

# We can create another address
# Since we added `null=True`
address_instance_2 = Address.objects.create(street_address='Other Address', zipcode='11111', state='NY')

# Now this should return 2 addresses
Address.objects.all()

# You can also look for a specific subset of addresses using `filter
Address.objects.filter(zipcode='11111')

# Create an owner that has an address equal to `address_instance`
owner = Owner.objects.create(name='Abe', age=27, address=address_instance)

# This should return 1 owner
Owner.objects.all()

# Create a pet that is owned by that owner
pet = Pet.objects.create(name='Charlie', breed='Poodle', owner=owner)

# Check our relationships
owner.pets.all()
owner.address

# Great, things are working, let's exit the REPL
exit()
```

## Common Architectures
Let's take a moment and talk about two common architectures:
* Monolith Web App
* API Web App + Javascript Frontend

A monolith web app is what we have built so far using Django. This means that Django serves up HTML and CSS to routes that the end consumer will access. Django also is the backend and holds the models, logic, etc.

An API Web App + Javascript frontend consists of a backend that exposes several API endpionts, but does not serve any HTML or CSS that will be ingested by consumers. Instead it usually serves JSON data that the frontend can then display. The Javascript frontend is completely standalone and only accesses the backend via the API.

Each approach has advantages and disadvantages.

#### Monolith
* ++ Quicker and Easier to architect
* ++ Only one deployment
* -- Generally slower load times
* -- Mixing frontend / backend code can lead to bloat and difficulty coordinating in a team
* -- Not able to deploy to a CDN for speed

#### API Web App + Javascript Frontend
* ++ Much faster load time (typically)
* ++ Can deploy to CDN for global access
* ++ Can easily be used for additional frontends (iOS, Android, etc.)
* -- Multiple deployments
* -- Multiple development environments

In general, I prefer building apps using the API + Javscript frontend model. But, for now we'll keep focusing on the Monolith model because it is a great way to start learning about how to create a CRUD app.

## Django CRUD app
Now that you understand how to use models, migrations, and views, you are prepared to create fully functioning web apps. You also have enough knowledge to start following other online Django tutorials successfully. Since you know how different pieces work, you'll be able to better follow what the tutorials are doing.

I would suggest running through several of these tutorials to create basic CRUD apps in Django. When it comes to setting up the environment / code structure, don't be afraid to use the things we have practiced.

#### Practice tutorials:
* [Create a Polls App](https://docs.djangoproject.com/en/1.11/intro/tutorial01/)
* [Django Girls Blog](https://tutorial.djangogirls.org/en/django_start_project/)
* [Mozilla Local Library](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Tutorial_local_library_website)
