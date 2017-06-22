# Week 2
* [Psuedocode](#psuedocode)
* [Introduction to Object-oriented programming](#introduction-to-object-oriented-programming)
* [Single-purpose Functions](#single-purpose-functions)
* [Build command-line programs](#build-command-line-programs)
* [Design Basics](#design-basics)
* [Introduction to HTML and CSS](#introduction-to-html-and-css)
* [Your first static site](#your-first-static-site)
* [Use Github](#use-github)

## Psuedocode
Psuedocode is the process of writing words to represent what you will write in code. Psudeocode is language agnostic (this same psuedocode could be implemented in Python, Ruby, etc.). It is a tool to help you organize your thoughts before coding, and also coordinate with other developers to make sure you are all aligned on the vision.

Here is a trivial example:

-----
#### Stock Price Example

**Situation**: you have a list of stock prices for the last month, and you want to find the lowest price.

Psuedocode:
```
* Set a variable `lowest` equal to the first value of the array of prices
* Iterate through all of the values of the array
  - Compare the current value to the value of `lowest`
  - If the current value is lower than `lowest`, set `lowest` equal to the current value
* return lowest
```
This translates into python as:
```
prices = [35.40, 32.10, 35.03, 44.00, 20.00]
lowest = prices[0]
for price in prices:
    if price < lowest:
        lowest = price

return lowest
```
-----

:white_check_mark: Practice: How would you psuedocode the following problems?
* You have a list of first names and a list of last names. Create every possible combination.
* You have a list of random numbers. Organize them from least to greatest.

Resources:
* https://www.khanacademy.org/computing/computer-programming/programming/good-practices/p/planning-with-pseudo-code

## Introduction to Object-oriented programming

How is code organized? A popular paradigm is `Object Oriented Programming`. This approach involves creating small, specialized groups of code that pertain to a certain domain. An easy way to think of it is that the code is parallel to real life objects. Here is an example:

-----
#### Animal Example
Let's say we want to represent different kinds of animals in code.

Animals may share many of the same characteristics (such as having a name, eating, and sleeping). Different categories have different special characteristics that are not shared between all animals (for example, dogs and cats have legs, while snakes do not).

In object-oriented programming, we represent animals by using `classes`. You can think of a class as a generic representation of something, kind of like a form that each individual animal can fill in with their specific details.

Let's Psuedocode how classes representing animals could look:

###### Animal Class:
* `name` -- Type: "attribute" -- (ex: "Zebra", "Horse", "Cow")
* `age` -- Type: "attribute" -- (ex: 1, 4, 7)
* `eat_food` -- Type: "function" -- (ex: when you call the `eat_food` function, the animal eats food)
* `sleep` -- Type: "function" -- (ex: when you call the `sleep` function, the animal sleeps)

###### Snake Class <-- Inherits from: Animal Class:
* `date_of_last_skin_shedding` -- Type: "attribute" -- (ex: "10/13/17")
* `slither` -- Type: "function" -- (ex: when you call the `slither` function, the snake moves by slithering across the ground)

###### Cow Class <-- Inherits from: Animal Class:
* `average_milk_production` -- Type: "attribute" -- (ex: 1.4 gallons)
* `make_moo_sound` -- Type: "function" -- (ex: "MOOOOOOO!!!")

-----

We just created classes for two animals, and a general class that is inherited into these two classes. Inheritance means that you give all of the parent functionality to the child. Then, the child can modify or add to that functionality.

So, in this case a `Cow` will also have `name` & `age` attributes, as well as `eat_food` & `sleep` functions. However, neither the `Animal` nor `Snake` classes have `average_milk_production` as an attribute. This makes sense, because it is an attribute that is specific to cows.

#### Why / How do you use classes?
Classes are great building blocks for your application. If you are tracking animals in the zoo, you want a standardized way to refer to the animals so that you know what to expect when you are writing and reading data. Also, as seen, you can group functions that are specific to one domain. This helps a lot with code cleanliness, readability, and usability.

An `Instance` represents one occurrence of a Class. For example, in a heard of cows, each cow is one instance of the `Cow` class. The instance stores values that are specific to that cow. This makes sense, because you want to name one cow "Bessie" and another "Andrew".

In python classes look like this:
```
class Animal(object):
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def eat_food(self):
        print('eating food')
    
    def sleep(self):
        print('sleeping')

class Cow(Animal):
    def __init__(self, name, age, average_milk_production):
        self.name = name
        self.age = age
        self.average_milk_production = average_milk_production

    def make_moo_sound(self):
        print ('MooOOooOO!')

```
You can use them like this:
```
cow = Cow('Bess', 16, 3.4)
cow.age
# => 16
cow.eat()
# => 'eating food'
cow.make_moo_sound()
# => 'MooOOooOO!'
```

:white_check_mark: Practice: Design classes to represent the following scenarios (Can do in psuedocode, python, or both!)
* You own a farm. You have an orchard, livestock, equipment, and workers to keep track of.
* You are creating a video game with different characters. Each may have some similar and some different abilities / attributes.

#### References:
* https://www.udacity.com/wiki/classes

## Single-purpose Functions
Code that is easily readable and reusable is extremely important. It is likely that code you write today will be edited a year from now by someone who has no idea how it is structured. Clearly-named, single-purpose functions can be a powerful tool to aid code readability and reuse. It also helps to keep you code [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

Take the following example:
```
from random import randint
def new(data):
  user = {}

  username = data['first_name'] + data['last_name']
  while len(username) < 10
    username += str(randint(0,9))
  user.username = username

  is_valid = False
  if len(data['ssn']) == 9:
    if data['ssn'][0] == 0:
      is_valid = True

  user.is_valid = is_valid

  return user
```
Compared with:
```
from random import randint
def new_user(data):
  user = {}
  user.username = create_username(data)
  user.is_valid = validate_user(data)
  return user

def create_username(data)
  username = data['first_name'] + data['last_name']
  while len(username) < 10
    username += str(randint(0,9))
  return username

def validate_user(data)
  is_valid = False
  if len(data['ssn']) == 9:
    if data['ssn'][0] == 0:
      is_valid = True

  return is_valid
```
Strive to keep your functions as simple as possible. Name them things that make sense and describe the specific action. When you get good at this, reading your code become incredibly easy!

:white_check_mark: Do the following:
* Consider: Why is the second example easier to read?
* Create a function that will print the lyrics to [YMCA](http://www.azlyrics.com/lyrics/villagepeople/ymca.html). Try to keep your code [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) as much as is reasonable. Make the code readable.

## Build command-line programs
The command line is a simple interface, which makes it great for experimenting with new code concepts. Here is an example script to show you how you can work with the command line:
```
# To run this code
# save it to a file
# in the terminal, cd into the directory where you saved it
# then type: `python <NAME OF FILE WITH EXTENSION>` in the terminal

exit = False

while not exit:
    welcome_prompt = '''
    Welcome to the command line. How are you feeling?
    1) Great
    2) Scared
    3) Sleepy

    Please respond with the number of your choice (1, 2, or 3)\n
    '''
    response = input(welcome_prompt)

    if response == 1:
        print("Awesome!")
    elif response == 2:
        print("Don't be scared, you're doing great")
    elif response == 3:
        print("Get some rest!")
    else:
        print("hmmm.... I don't recognize that response")

    print('')
    print('')
    print('')

    exit_response = input("Would you like to change your answer? 1) Yes 2) No \n")

    if exit_response == 2:
        exit = True

```
Without running the file, can you trace the code to understand how it will progress? Now, run the program and see if you were right!

To run the code, save it to a file called test.py (note, `.py` signifies that it is a python file). Then to run it, go to where you saved it in your directory, type `python test.py`. Here is the full example, assuming I save the code as test.py on my Desktop:
```
# This brings you back to your home directory
cd

# Move to Desktop directory
cd Desktop

# Run the file
python test.py
```

Now it's your turn.

:white_check_mark: Using your new Object Oriented Programming skills, create a program that is a basic CRM for a business. It should do the following:
* Have classes internally to represent Employees and Customers
* Employees should have a `name`, `ssn`, `annual_salary`
* Customers should have a `name`, `email`, `credit_card_number`
* The program should present a menu that allows you to add an employee, add a customer, and view a list of employees or customers

This is a relatively challenging assignment. Take a few minutes to strategize / psuedocode how you can tackle this.
* Could you benefit from class inheritance?
* What can you learn from the code above?
* How can you store data? (An array would be a good option)
* How can you use code structures like loops?
* How can you organize your code so that it is readable and clear?

## Design Basics
Here you’ll find an outline of a very simplified design process:
 
1. Jot down overarching goals of product
2. Sketch out screens with paper and pencil
3. High level mock-up (using Illustrator or SketchApp)
4. Begin coding
 
Today you will take a deeper look at what I’ve identified as the first step in the process, **Jot down overarching goals of product**.
 
Before starting any project, ask yourself these questions:  

* What is my end goal of this product?

* What do I want my product to “feel” like? 
 
Write your answers down somewhere you’ll see often! You’ll come back to those first questions again and again throughout the development of your product. The goal may change, or it may stay the same. But it is important to have an overall goal that brings you back to your user that you reference frequently. This helps you to not lose focus as you create, and keep what is the most important at the center of your product: **USERS**. 
 
 
:white_check_mark: Do the following:

* Think of 2-3 apps that you use frequently or are familiar with
* Write them down
* Jot down adjectives that come to mind about these apps, in separate lists 


When you finish making your lists, do the following:
* Open the apps on your phone and explore them
* Identify what design elements were used specifically that made you choose the adjectives on your lists
* Write down those design elements
 

  
*The importance of this activity is to help you realize that design is INTENTIONAL. The apps we use on a daily basis have an effect on us, positive or negative. Good design is intentional, not accidental. Good designers know what they want their users to feel as they experience their product, and they know how to make them feel that way*. 
 
:white_check_mark: Do the following:

* Start paying attention (!!!)  to all the apps, websites, commercials, billboards, and any type of advertisement you have contact with. Your homework is to appreciate them, critique them, write elements down that surprise you, that you hate, that you love. Start noticing how design is part of your day to day life. Because it is everywhere, and we can learn from it. It’ll make your product better.
  
* Subscribe to [Sidebar](http://sidebar.io/)  
* Check out [52 Weeks of UX](http://52weeksofux.com/tagged/week_1)

## Introduction to HTML & CSS
HTML and CSS are basic elements to web development. HTML controls the content of the page, css controls the styling.

Example HTML:
```
<div class="container">
  <img src="https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_120x44dp.png">
  <div id="caption" class="container">
    The google logo
  </div>
</div>
```

Example CSS:
```
.container {
  width: "100px";
  height: "100px";
  background-color: "blue";
}

#caption {
  font-size: "36px";
}

div {
  border: "2px solid black";
}

img {
  border: "1px solid green";
}
```

In the HTML, you will notice a few things:
* There are several types of elements (`div` and `img` in this example)
* elements can have attributes (`src`, `id`, `class`, for example)
* elements are nested

In the css, you will notice a few things:
* There are different prefixes (nothing, a period, a hash mark)
  - no prefix means you are targeting an element (like `div` or `img)
  - a period prefix means you are targeting all elements of a certain class (like `container`)
  - a hash prefix means you are targeting a single element identified by id (like `caption`). `id`s given to elements must be unique on the page

:white_check_mark: Do the [Codecademy HTML & CSS course](https://www.codecademy.com/learn/learn-html-css)

#### Resources:
* [HTML cheatsheet](http://www.simplehtmlguide.com/cheatsheet.php)
* CSS Frameworks:
  - [Twitter Bootstrap](http://getbootstrap.com/getting-started/#examples)
  - [Zurb Foundation](http://zurb.com/responsive)
* [Flex-box](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) (not supported by all browsers, but makes CSS MUCH EASIER)

## Your first static site
Let's be honest, you want to make something cool. Lets start with your personal site. When we are done, we'll have your site up on the web so you can show it off.

:white_check_mark: Do the Following:
1) Come up with a basic design for your site (I recommend a single page for now). Here are [some examples](https://onepagelove.com/gallery/personal) to give you inspiration.
2) Code the design using HTML and CSS. Call the file html file `index.html` and the css file `main.css`. When you're done you should have something that looks like this:

File Structure:
```
my_site/
  index.html
  main.css
```
index.html:
```
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="main.css">
  </head>
  <body>
    <div class="container">
      <h1>Abe's site</h1>
      <p>Hello everyone!</p>
    </div>
  </body>
</html>
```
main.css
```
.container {
  background-color: 'blue';
}
```
3) Get a [netlify account](https://app.netlify.com/signup) (FREE AND EASY!!! YAY!)
  * While signing up for Netlify, it will ask you to drop in the files for your site. Drop a folder containing `index.html` and `main.css`.
4) Follow the link they give you... and BAM! Up on the world wide web.

## Use Github
Now, you have your first functioning piece of code that you can show the world. We should use git to make dealing with this code easier, and more fool-proof.

Why git? Git is a version control system for programmers. It is helpful when you are the only one working on a project, and it is ESSENTIAL when multiple people are working on a project. Git is the language / framework you use to version control your projects, github is a cloud-based host that will put your code online for you and others to access.

Let's get started with git.
First, we'll set up git for you overall system. Include your github username and the email you use with github in these commands:
```
git config --global user.name "abeaclark"
git config --global user.email myEmail@gmail.com
```
Move into the base directory of your site (this is where your `index.html` is). Then, initiate git
```
git init
```
You should see a message saying it was initialized. This means that git is now tracking changes in your repo. 

Let's see what you have changed and not saved so far
```
git status
```
You should see a list of all of the files that are in your current directory. This is because you haven't "pressed save" (called "committing your code" in git jargon). So, we want to save our work.

Git allows you to selectively save some of your work. This is good if you made changes to several files, but only feel confident in the changes you made to some of them. You can choose to save only those files.

The way you tell git you want to save a file is by using the `git add <PATH TO FILE>` command. In our case, we want to save ALL of our files (since this is our first commit). We do this with the following command (Note that `.` means "all files in the current directory"):
```
git add .
```
Take a look at what this did for us:
```
git status
```
Now you should see something that says "Changes to be committed" with a list of your files. Great! We just told git that we want to save those files. Now it's time to actually save them. We do this by "committing" our code. A commit is a save point. To make life easier on developers who want to know what you did since the last time you saved, we are required to add a commit message. This describes what you did in the code. We can specify our message, and commit our code with this command:
```
git commit -m "Initial Commit"
```
The `-m` is called a flag. The flag means, I'm going to type the commit message right here in the command line. I chose to name the commit "Initial Commit" because it is the first time we are saving.

Now, let's see what the status is.
```
git status
```
Great, nothing to commit, we have saved all of our current work.

Now, earlier we talked about github. Github allows you to publish your code online so that other people can use it, or as a way to collaborate with a team. Let's push our code there.

First, we need to go to github.com and create a "repository" for our code. To do this, navigate to your profile, then the "Repositories" tab, then select "Create New Repository". (You may find another path that works for you, the key is, create a new repository). You can name it whatever you want, I'll name mine "first_project". (Note that I do not use spaces in my naming, this makes life MUCH easier for programmers). You can leave the rest of the settings as github has them by default.

Once you have created a blank repository, we need to have a way to "push" our local code into our cloud-based repository. To do this, copy the clone url for the git repository (should end in `.git` and is often behind the "Clone or Download" button). Mine looks like this: `https://github.com/abeaclark/first_project.git`.

Return to your terminal. We need to tell our local git repository that our cloud git repository exists.
```
git remote add origin <GIT URL>
```
This command has several parts:
* `git` uses the git command line tool
* `remote` tells git you are giving it a location to find a remote version of the git repository
* `add` tells git you are adding a new remote location (currently there are none)
* `origin` is what you name the cloud version found on github ("origin" is the conventional name, but can be whatever you like).
* `<GIT URL>` tells git which url to point at

Now git knows that it can communicate with your github repository ("repo" for short). Let's push our current code there.

```
git push origin master
```
This command pushes your current code to github. Did you notice the word `master` in the command? This is because git has the concept of multiple "branches". A branch, you can think of as one version of the code that someone is working on. The "master" branch is most up-to-date version of the code.

If you return to the github UI, you should now see that your code has appeared in the repo. Yay!

#### Github Integrations
One really nice feature of github is that it can integrate with lots of different services to make your life easier. One of them is Netlify! We can link github and netlify so that whenever you push code to master, it will automatically deploy that code to your live site. This is much nicer than having to drag and drop the files each time.

If you return to Netlify, you should see an option to create site from git. When you press this, it will walk you through oAuth-ing into github and then selecting the correct repository. After you get this set up, every time you run the command `git push origin master`, it will update your current site to reflect the code changes.
