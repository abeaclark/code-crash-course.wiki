# Week 3
* [Code Hygiene](#code-hygiene)
* [Database Schema Design](#database-schema-design)
* [SQL](#sql)
* [ORMs](#orms)
* [System Organization and Environments](#system-organization-and-environments)
* [Anatomy of a Web App](#anatomy-of-a-web-app)
* [Your first Web App](#your-first-web-app)
* [Deploy your Web App](#deploy-your-web-app)

## Code Hygiene
We previously talked about keeping your code clean by using single-purpose functions as much as is reasonable. Now, let's talk about code formatting. Just like we have rules for indentation, spacing, etc. in English, coding languages also have these rules. Each language has different guidelines.

For example, HTML is a tree structure. The best practice is to indent each level of the tree. Compare the following:

BAD:
```
<div class="container">
<img src="https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_120x44dp.png">
<div id="caption" class="container">
The google logo
</div>
<div>
<div>
Hello
</div>
</div>
</div>
```
GOOD:
```
<div class="container">
  <img src="https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_120x44dp.png">
  <div id="caption" class="container">
    The google logo
  </div>
  <div>
    <div>
      Hello
    </div>
  </div>
</div>
```
The second example is much easier to read, isn't it? This is a VERY short HTML file and it already gets hard to read without indentation.

In Python, tabbing is even more important because the tabbing determines where classes, functions, etc. start and end.

This would result in an error:
```
def my_function():
print("hello")
```
But this works well:
```
def my_function():
    print("hello")
```
These guidelines are easy to ignore when you are beginning. It seems like lots of effort to make sure things are formatted correctly. Take the time to learn the formatting and use it.

One of the best ways to learn (in my opinion) is to install a "[linter](https://en.wikipedia.org/wiki/Lint_(software))" for Sublime Text. This will highlight your code when it sees something out of order. It's a bit like spell-check for code.

:white_check_mark: Install a linter in your sublime text:
* [Install Sublime Linter](http://sublimelinter.readthedocs.io/en/latest/installation.html#installing-via-pc). This is the general package that lets you "lint" your code. We'll now need to install language-specific linting libraries
* [Install the flake8 plugin](https://github.com/SublimeLinter/SublimeLinter-flake8). Use the option for python3 because that is the version of python we will prefer for applications going forward.
* Lets make sure everything is working. Save a file called `test.py`. Open the file in sublime and paste the ugly python code from above that is not indented into the file. You should see some highlighting indicating the error. If you put your cursor on the line, you should see a hint at the bottom showing what is wrong.

## Database Schema Design
Two popular type of of databases are `Relational Databases` (ex: postgres, mysql, sqlite) and `Non-relational databases` (ex: mongoDB). Each has advantages. Most people start with Relational Databases, because they have a lot of advantages out of the box, and fit the majority of use cases.

A relational database has many different tables. The tables are linked together through `primary keys` and `foreign keys`. Tables typically correspond with classes or relationships in your code.

A `primary key` is the unique identifier for a given object. This is usually assigned the label `id` or `pk`.
A `foreign key` is located in one table to link it to another table. The foreign key that is stored in one table is linked to the primary key in another table.

Each table has multiple roles. You can think of the table corresponding to a `class` and a row in the table corresponding to an `instance` of the class. (Table is the `Cow` model, row is a single cow).

Here is an example:
-----
#### Table Name: Owner
**column** | **role** 
--- | ---
id | primary key
name | attribute
age | attribute
address | foreign key

#### Table Name: Pet
**column** | **role** 
--- | ---
id | primary key
name | attribute
breed | attribute
owner | foreign key

#### Table Name: Address
**column** | **role** 
--- | ---
id | primary key
street_address | attribute
zipcode | attribute
state | attribute
-----
This schema illustrates a simple database structure with `Owner`, `Pet`, and `Address`.
* A `Pet` belongs to an `Owner`, therefore the pet has a foreign key called `owner`. This foreign key maps to the primary key on the `Owner` table
* An `Owner` has one address, therefore the `Owner` table has a foreign key called `address`. This foreign key maps to the primary key on the `Address` table.

There are several types of relationships you can have in a database. Here are the most common:
* One-to-One
* One-many
* Many-to-One

The names are pretty self-explanatory, but lets look at some examples of each.

:white_check_mark: Decide which relationship best matches each of the following examples:
* Orange tree and each of the oranges on the tree
* A person and their current spouse
* Stores and it's Customers

Here is a good way to think about these relationships: fill in the blanks in the following sentences:
* A `<Model #1>` can have `<One or Many>` `<Model #2>`
* A `<Model #2>` can have `<One or Many>` `<Model #1>`

Then think through the sentences you formed:
* If you chose `One` and `One` in each sentence, it is a `One-to-One` relationship
* If you chose a combination of `Many` and `One` for the two sentences, it is a `One-to-Many` relationship
* If you chose `Many` and `Many`, it is a `Many-to-Many` relationship

In our first example, we only modeled `One-to-One` (Owner <--> Address) and `One-to-Many` (Owner<-->Pet) relationships. How do you make a `Many-to-Many` relationship?

You need another table. The additional table holds the two foreign keys of the rows you are trying to link. It is called a `Join Table`.

Here is an example:
-----
#### Table Name: Doctor
**column** | **role** 
--- | ---
id | primary key
name | attribute
specialty | attribute
years_experience | attribute

#### Table Name: Patient
**column** | **role** 
--- | ---
id | primary key
name | attribute
ssn | attribute
ethnicity | attribute

#### Table Name: DoctorPatient
**column** | **role** 
--- | ---
id | primary key
doctor | foreign key
patient | foreign key
-----

In this example, a `Patient` can have multiple `Doctors` and a `Doctor` can have multiple `Patients`. So, we need a join table. Typically, join table names are a concatenation of the each of the individual table names. In this case, `DoctorPatient`. The join table is very simple. It contains an `id` that identifies the linkage. Then it has two foreign keys, one pointing to the `Doctor` and another pointing to the `Patient` in the relationship.

Resources:
* 
## SQL
SQL is the language used to interact with Relational Databases. It has lots of functions but a few of the most common are:
* Create a table
* Update a table
* Find a row by ID
* Find rows by attributes
* Update a row
* Delete a row

Honestly, I'm not very good with SQL. In web development, you typically will access the database through an ORM (see next section). However, it is good to have a base knowledge of the language because it helps you think about what is going on under the hood, and you may need to create / edit sql occasionally.

:white_check_mark: Work through [Codecademy's SQL Course](https://www.codecademy.com/learn/learn-sql)

## ORMs
An Object Relational Mapper is a layer that sits on top of SQL to allow you to interact with the database in the language you are using for the rest of your app. Otherwise, you would need to write custom SQL for everything you want to do. Luckily, some nice people have written packages to abstract the SQL away for you.

Look at how simple Django's ORM makes these actions:
```
# create
User.objects.create(name="Abe")

# get
user = User.objects.get(id=123)

# update
user.update(name="Jackie")

# delete
user.delete()
```
The most commonly used functions of most Apps are [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete).

## System Organization and Environments
The filesystem of a computer is divided into a tree. When you type `cd` into your terminal, it takes you to `~` directory, which is like home base. From there, if you type `ls`, you'll see `Desktop`, `Downloads`, etc.

As a programmer, you're going to have lots of projects. I recommend making a `projects` folder at your root directory level:
```
cd
mkdir projects
```
Then, you can make folders inside the projects folder for each of your individual projects. This is nice, because wherever you are in the terminal, you can always just type `cd ~/projects` and you are back in your projects folder.

Computers also have the concept of Environments. Environments describe what is available to a program running in a certain scope. For now, let's focus on two scopes: global and local.

Your computer has lots of programs installed at the global scope (You installed homebrew, for example, in the global scope). This means, no matter what folder you go into, you will be able to use the `brew` command in your terminal.

When you install packages for your specific projects, however, you want to install these in the local scope. Why? Here are a few reasons:
* At some point you will have many projects that use the same packages. One project may be configured to use version `2.1` of a package and another project may be configured to use version `3.2`. If you have the package installed in the global scope, both projects are required to have the same version number
* When you deploy your applications on the cloud, you will need to tell the could provider all of the dependencies your app has, so that the computer in the cloud can install them before running your app. Installing dependencies in the local scope for your projects also helps you keep a list of all of the dependencies of your app.

Different package managers handle the installation of packages in different ways. Let's look at `npm` and `pip`.

#### npm
npm is the package manager for node.js (javascript). The command to install a package and save it to your dependencies file (`package.json`) looks like this:
```
npm install -save <PACKAGE NAME>`
```
By default, this command installs the package in the local scope. It saves the files associated with the downloaded packages in a folder called `node_modules`. These packages are only accessible in the current directory.

If you do want to install a package in the global scope, then you need to add a flag like this:
```
npm install -g -save <PACKAGE NAME>`
```

Let's practice with npm:
```
# initiate your project with npm, this will create a package.json to track your packages
# just press enter until the prompt finishes to accept the default values
npm init

# install your first package, and save it to your package.json
npm install one-liner-joke --save

# You should now see a directory called `node_modules`
ls

# open the javascript REPL
node

# import the package and assign it to a variable
var oneLinerJoke = require('one-liner-joke');

# use the package
oneLinerJoke.getRandomJoke()

# exit the javascript REPL
<control> c <control> c
```

#### pip
pip is the package manager for python. By default, it installs packages in the global scope. As we learned earlier, this will start to cause problems if there are multiples of the same package required in the global scope.

For python projects, you should always use something called `virtualenv`. This stands for "Virtual Environment". Essentially, it makes `pip` believe that your current directory is the global scope, and it installs packages there.

`virtualenv` and `pip` are a bit more complicated to use than `npm`, so here are a few important commands. We'll assume we are setting up a new python project:

```
# go to your projects directory
cd ~/projects

# create a new directory for your project
mkdir test_project

# initialize the project with a virtualenv
# the `-p` flag means we want to specify which version of python to use (2.7 is installed by default on your mac, but we installed 3.6.0 with pyenv)
# venv is the name of the virtual environment you are creating
# Subsitute your user name for <USER_NAME>
# If you don't know your user name, type this command `cd && cd .. && ls`. You should see it there.
virtualenv -p /Users/<USER_NAME>/.pyenv/versions/3.6.0/bin/python3.6 venv
source venv/bin/activate

# When you type `ls` you should see a new directory called `venv`
ls

# We need to activate the virtual environment
source venv/bin/activate

# Now we are working in a virtual env, so we can install python dependencies!
pip install pyjokes

# Start up the python REPL to test out this package
python

# Import the package into your current REPL session
import pyjokes

# Now test it out
pyjokes.get_joke()

# You probably didn't laugh, that's ok. Exit the REPL
exit()

# Let's practice exiting your virtual Environment. To get back into it, we'll need to use the `source` command from above

deactivate
```

## Anatomy of a Web App
Things are getting exciting. We are going to build our first web app. Last week you deployed some static HTML an CSS. A web app is different because it is hooked up to a database, can serve dynamic content, and do lots of other cool things.

[Django](https://www.djangoproject.com/start/) is the framework we will use to build our web app. It is based on python. Out of the box, it comes with lots features that make it fast to build a functioning web app.

Let's install Django in the global scope so that you can access it's command-line tool to create a new project
```
cd ~/projects
# pip3 is the package manager for python3, since we'll be using python3 for django, let's install it with pip3
pip3 install Django
```

Great. Now you can access the Django [cli](https://en.wikipedia.org/wiki/Command-line_interface). We'll use it to initiate a new Django project:

```
# the name of our project is `first_django_app`
django-admin startproject first_django_app

# now, if you use the `ls` command, you will see a new directory called `first_django_app`
ls

# let's take a look inside
cd first_django_app

# before we forget, let's create a virtual environment for our new project and activate it
# Subsitute your user name for <USER_NAME>
# If you don't know your user name, type this command `cd && cd .. && ls`. You should see it there.
virtualenv -p /Users/<USER_NAME>/.pyenv/versions/3.6.0/bin/python3.6 venv
source venv/bin/activate

# We'll need to reinstall Django in the local scope so that the app has access to it
pip install django

# Let's also create a requirements.txt file to track our dependencies
touch requirements.txt

# Let's write all currently installed packages to our requirements.txt file
# This command is super handy, you should update your requirement.txt file whenever you 
# install a new package (sad that it doesn't do it for you!)
pip freeze > requirements.txt
```

Great, we're setup to see this thing run. Do the following:
```
python manage.py runserver
```
You should see an output like this:
```
$ python manage.py runserver
Performing system checks...

System check identified no issues (0 silenced).

You have 13 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

June 06, 2017 - 20:14:29
Django version 1.11.2, using settings 'first_django_app.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```
You probably noticed the warning message. We'll need to take care of that, but first, let's see if our web server is running!

Go to [http://localhost:8000](http://localhost:8000).

You should see a default Django page confirming that your web server is running. Congrats!

Now, let's dive under the hood and start getting familiar with the code that was generated for us.
```
# You should have configured the subl shortcut during the setting up your dev machine step
# The period means "current directory". This command opens the current directory file structure
# in a sublime text editor
subl .
```
Great, now you should have Sublime open with a folder structure that looks something like this:

```
first_django_app/
  first_django_app/
    __init__.py
    settings.py
    urls.py
    wsgi.py
  venv/
  db.sqlite3
  manage.py
  requirements.txt
```
Follow along by looking at the code in each file while I describe their use below:

**__init__.py**:
In Django, each folder is also a `module`. This file, initializes the module. Many times, it will be blank. Wait... why do we need a blank file? Well, this signals to Django that we want the contents of the folder structure to be accessible to the app. It gives us some handy shortcut, like when we are importing code into separate files, we can write is as `import first_django_app.urls.py` instead of having to go and find that file in our filesystem. You can do interesting things with these files, but for now just know that you need it in every new folder you make in a Django app!

**settings.py**:
This file holds the global settings for your app. Lets look at some of the important pieces:
* DEBUG - This toggles whether a "Stack Trace" will be shown when there is an error in your app. For example, if you go to a url of your app, and something goes wrong in the code, it will display useful debugging information about where the error occurred, and what the environment was like at the time. It is very important that this is turned off when you deploy your app, otherwise the world will be able to access sensitive information.

* INSTALLED_APPS - This allows you to control which "apps" you are using in your django project. For now, we'll stick with the basic config.

* MIDDLEWARE_CLASSES - When your server receives requests from the web (for example, someone types in your url), your server automatically does a series of security checks and other operations, like formatting the data. These functions are called `middleware`. The items in this list are the middleware layers Django uses by default.

* TEMPLATES - Django is capable of sending back HTML, CSS, and other assets when a user requests a url. By default, Django uses templates to define what to send back to the user.

* DATABASES - By default, Django uses a database called sqlite3. This is a basic, lightweight database. It won't work for production, but it works for quick testing. Other common options are postgres or mysql. If you wanted to use one of those databases, you would change the configuration here.

**urls.py**:
This file controls which `routes` are exposed to the world, and what code should be executed when a user requests a route. A route is just a url, in a specific pattern. For example, `www.mysite.com/info`, will lead to a different page than `www.mysite.com/pricing`.

The first argument in each url is a regex (a function that will identify specific patterns) that will match the correct route. The second argument is a mapping of where to find the code to execute when the pattern is matched.

So, for `www.mysite.com/pricing`, you will need a url function like this `url(r'^pricing/', <CODE_LOCATION>)` where code location is the code you want executed. That code should return the response you want to show to a user when they visit that url.

**wsgi.py** - We'll skip this for now, this file is used when you deploy the app.

**manage.py** - This file give you access to lots of commands that django comes with out of the box. You run commands by typing `python manage.py <COMMAND_NAME>` in the terminal. You already used one of these commands when you ran the server: `python manage.py runserver`. Other helpful command we will use include: `makemigrations`, `migrate`, `shell`.

**db.sqlite3** - Remember how we said sqlite3 is a lightweight db, not used for production. This file is where that database saves it's data. It will be a binary file, so you can't really read it.

**requirements.txt** - You should already know what this file does, it tracks the packages installed in your app. You can manually update it with `pip freeze > requirements.txt`

## Your first Web App
Great, now let's make this web app useful for something!

We'll create a simple app that displays a different joke every time you refresh the page.

First, let's create an "app" inside django. An app is just a grouping for your code. They are designed to help separate code within your project into chunks based on function. Today, we only are going to have one major purpose for our project, but let's create a separate app anyway.

```
# This assumes you are in the base directory of your project
# Let's make a folder for our app
mkdir jokes

# create the `init` file that we need in every folder
touch jokes/__init__.py

# create a file for our views
touch jokes/views.py
``` 
create a folder and file for our template:
```
mkdir jokes/templates
touch jokes/templates/home.html

```
We're going to need the jokes package from earlier
```
pip install pyjokes
```
Cool, now let's write some code to make a useful app.

Open your app files in sublime
```
subl .
```
We need to add a view to our `views.py` file:
```
from django.views import View
from django.shortcuts import render

class Home(View):
    def get(self, request):
        context = {
            'joke': 'This is my joke!'
        }
        return render(request, "home.html", context)
```
* That code creates a class called `Home` that inherits from Django's class called `View`.
* Then, we create a function called `get` that will perform the logic we need to return a page to the user. The function is called `get` because when you type a webpage into your browser, you are actually doing a [`GET`](https://www.w3schools.com/tags/ref_httpmethods.asp) request to the server.
* We define a dictionary called `context`. These are all of the variables we want to have access to inside of our template.
* The template is rendered using the `render` function provided by django.

Add this view to our `urls.py` file. You need to import `Home` from `jokes.views`:
```
from django.conf.urls import url
from django.contrib import admin
from jokes.views import Home

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^', Home.as_view()),
]
```

Update your `settings.py` so that it knows you added a new app to your project. Remember the variable you saw in `settings.py` called `INSTALLED_APPS`? Let's add the name of our new app to the end of the list. Mine looks like this:
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'jokes',
]
```
Now, try it out!
```
python manage.py runserver
```
Now visit [http://localhost:8000](http://localhost:8000). You should see an error page that says something like:
`TemplateDoesNotExist at /`.

Hmmmm... why isn't this working? Oh, it's because we haven't told django where to find our templates.

You probably remember that when we looked at our `settings.py` file, we saw there was a variable called `TEMPLATES`. It has a lot of configuration in it, but the line we really care about is:
```
'DIRS': [],
```
This variable tells django where to find our templates. BUT... it's empty. So let's fill it in with the path to the templates directory we created.
```
'DIRS': ['jokes/templates'],
```
Save this and refresh the page. Aha! A blank page (better than an error!).

Add some text to our template so that we can make sure it is working. Add the following to `home.html`:
```
Check out this funny joke: What did the Pirate say on his 80th birthday? ... "Aye Matey!"
```

Save it and refresh the page. You should see your joke. Congrats!

People are going to get bored if they see that joke every time. Let's make it dynamic.

Take a minute to think about how we could do this? What would you do?

Let's add some logic to our view to get a joke and set it to a variable in `context`. Edit your view to look like this:
```
from django.http import HttpResponse
from django.views import View
from django.shortcuts import render
import pyjokes

class Home(View):
    def get(self, request):
        context = {
            'joke': pyjokes.get_joke()
        }
        return render(request, "home.html", context)
```

Now, we need to be able to access the variable `joke` in our view. Luckily, it's already available, we just need to know how to get it.

Django templates use a templating language. This is simply a way to imbed variables and logic into an html document. In django, multi-line functions use a syntax like this `{% CODE_HERE %}` and variables are accessed like this `{{ variable }}`.

For now, let's just edit our template to use the variable we are passing in. Change your `home.html`:
```
Check out this funny joke: {{ joke }}
```
The `{{ joke }}` in our template now will pull from the context we are passing into our view.

Save and refresh. A new joke!

Refresh again, another new joke! You just created a dynamic website. Nice!

## Deploy your Web App:
Right now, only people on our local machine can see these jokes. Let's share with the world. We will use a service called Heroku to deploy our web app. Heroku has a free tier. Essentially they shut off your server when you're not using it to save money. This makes it take several seconds to respond when you first request a page, but after that it works great!

Before you can use Heroku, you need to [create an account](https://signup.heroku.com/login). Do that now. You may be asked for a credit card, but you will not be charged unless you elect to have a non-free plan.

Heroku actually uses a cli to control their deployments. Let's download it.
```
brew install heroku
```
Now, we need to "log in" to the local cli. This command will ask for your credentials. When you type in your password, you won't see it, but it is working. Press enter when you are done.
```
heroku login
```
Great. Now we are authenticated. You should have seen a name (mine was "thawing-woodland-65133") and a url (mine was https://thawing-woodland-65133.herokuapp.com/).
You should have also seen a git address (mine was https://git.heroku.com/thawing-woodland-65133.git). This is because heroku used git to deploy.

This means we need to initiate git for our project. It's simple:
```
git init
```
Take a look at what files are ready to be committed to git
```
git status
```
Some of these files we don't want to track in git. Why? Well, some of them can be created each time you run the program, so it is a waste of space and distracting to check them into git. To handle this, we create a file called `.gitignore` (like git ignore, but all one word) in the base directory of our project. Then, we write the file or folder names or paths that we want to exclude from git.
```
touch .gitignore
```
Open sublime and edit your new `.gitignore` file. Add a line for `venv/` since we don't want to check in our virtual environment (all you have to do is type `venv/` and save). The trailing slash let's git know it is a directory.

**.gitignore:** 
```
venv/
```
Now, check the status again
```
git status
```
You should see that `venv/` is no longer in the list of files ready to be staged.

Then, add and commit our current code:
```
git add .
git commit -m "initial commit"
```
We need to make our local git aware of the remote heroku server. We doe this by adding a remote. You should use the git url you saw when you ran `heroku create` for this variable: `<YOUR GIT URL>`.
```
git remote add heroku <YOUR GIT URL>
```
When we run our server locally, we use `python manage.py runserver`. Heroku needs to know how to run our code when we upload it. For that, heroku asks that we create a file called "Procfile". Create that file in your project directory:
```
touch Procfile
```
Now, let's put in the command to run the server that heroku will run. Add this to your `Procfile`:
```
web: python manage.py runserver "0.0.0.0:$PORT"
```
Great, now we just need to "push" our latest code up to heroku. In this example, `heroku` is the name of the remote we want to push to, and `master` is the git branch we are pushing.
```
git push heroku master
```
You likely got an error readout. Read it through and try to determine what the problem was. What would you google to try to figure out how to overcome this?

One part of my error that stood out is: 
> django.core.exceptions.ImproperlyConfigured: You're using the staticfiles app without having set the STATIC_ROOT setting to a filesystem path.

I googled that error and found that i need to add some lines to my `settings.py` file to make it work.

But, then I read more in the error and saw that you can turn off static collection on heroku. Static files are things like images that you may need to use in your app, but that are not dynamic. In our case, we're not using any photos, so let's just disable static collection

The error message told me to run this. Let's try it.
```
heroku config:set DISABLE_COLLECTSTATIC=1
```
Now try pushing to heroku again to see what happens:
```
git push heroku master
```
Hey, looks like it worked! Let's go to the url and see (visit the url that heroku gave you when you typed `heroku create`). If you can't remember the url, try this:
```
heroku domains
```
You should see it listed there.

Alternatively, you can simply type this in the terminal:
```
heroku open
```

When you visit it, you will see an error message. Darn. But, it says "check your logs for details". Let's do that:
```
heroku logs
```

I see something like: 
> at=error code=H14 desc="No web processes running" method=GET path="/favicon.ico" host=thawing-woodland-65133.herokuapp.com request_id=ea333b95-4160-4aa5-97a1-88374e2d333d fwd="96.68.172.161" dyno= connect= service= status=503 bytes= protocol=http

So I googled "No web processes running django heroku". It seems like other developers have needed to run this code. It essentially allocates 1 machine to run your app. 
```
heroku ps:scale web=1
```

Now try again... Still an error. Let's look back at the logs. Mine have a line that says something like this:
```
2017-06-15T22:16:58.029668+00:00 app[web.1]: ImportError: No module named jokes
```
This is because we forgot an important step! We added a package to our django project, but didn't record it in our `requirements.txt` file. Heroku only installs what we have specified in our requirements.txt file, so it has no idea that we need the module called jokes! 

Do you remember the command to run to update our `requirements.txt` file?
```
pip freeze > requirements.txt
```
Make sure you now add and commit this to git
```
git add .
git commit -m "add jokes module to requirements.txt"
```
Great, try to deploy again and see what happens
```
git push heroku master
```
Now you should see a Django error at the page. Yay! (This means that django launched successfully!)

My error says:
> DisallowedHost at /

Django helps to make sure your site can only run at domains you intent. In your settings.py file, there is a setting called `ALLOWED_HOSTS`. By default it is empty. Change it too look like the following. The asterisk means allow any host (you can change later for better security)
```
ALLOWED_HOSTS = ['*']
```

Add and Commit your code. Then push to heroku. It should work!

You have just deployed a dynamic web app that will show a different joke every time you refresh. Congrats!


