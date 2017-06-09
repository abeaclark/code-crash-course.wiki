# Week 1
* [The Command Line](#the-command-line)
* [Sign up for Github](#sign-up-for-github)
* [Set up your dev machine](#setup-your-dev-machine)
* [Introduction to Software Packages](#introduction-to-software-packages)
* [Introduction to Python](#introduction-to-python)
* [Stretch Goals](#stretch-goals)

## The Command Line
Your Mac comes with a program called `Terminal`. Later, you will install a program called iTerm. These both give you access to the terminal or "shell" of the computer. This gives you direct access to the Linux or Unix that is running your machine. Everything you can do in the GUI, you can do in the terminal. 

For example, if I want to access the file system, I can do so. 

:white_check_mark: Try the following code in your terminal:

`cd` stands for 'change directory'. Without a following argument, it gets you back to your base directory, AKA: ~
```
cd
```
`ls` shows you all of the files that are at the current level of the file tree
```
ls
```
`cd <NAME>` brings you into a different folder, in this case "Desktop"
```
cd Desktop
```
Now you should see different files and folders then before (you will recognize them as being on your desktop)
```
ls
```
chose a file (not a folder) and type:
```
open <FILENAME_HERE>
```

This is just an introduction to the command line. This feel VERY unnatural at first, but over time it will become a huge time saver and a basic tool to being a developer.

:white_check_mark: Work through this course from codecademy: [Learn the Command Line](https://www.codecademy.com/learn/learn-the-command-line)

Try to make a habit of using the command line throughout our exercises. Learning the command line is like learning shortcuts in Microsoft Excel; It will make you a power-user over the long-term.

Another nice thing about the command line is that it gives you access to a "Practice Space" for many languages. 

:white_check_mark: Try the following exercise in your terminal:

Type this and press enter:
```
python
```
You should see something like this:
```
Python 2.7.11 (default, Jan 22 2016, 08:29:18)
[GCC 4.2.1 Compatible Apple LLVM 7.0.2 (clang-700.1.81)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```
You have just opened up the Python ["REPL"](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop). This gives you power to experiment with python syntax and functions. Try this:
```
while True:
```
Press Enter, Press Tab
```
print('You are going to be a great programmer')
```
press Enter

Ha! Your computer really believes in you! So, we just entered an infinite loop (It will continue forever if you let it). How do we get out?
```
<control> c
```
There, now you should be back to the REPL again.

Ok, we're done experimenting with python for now. Let's get back to our normal terminal. For most things in the Terminal, `<control> c` will kill them. But for REPLs, usually there is a different command. For python, it is: `exit()`

Type this and press enter:
```
exit()
```
Phew... now we're back to where we started.

## Sign up for Github

[Github](https://github.com/) -- Github is a cloud-based, free (for public repositories) place for you to store your code. You can collaborate with other developers on projects. You can also find LOTS of very helpful "Packages" that other developers have built that help you accomplish specific tasks in the language of your choice.

Work through these tasks:
* :white_check_mark: [What is Github?](https://guides.github.com/activities/hello-world/)
* :white_check_mark: [Introduction to git](https://www.codecademy.com/learn/learn-git)


## Setup your dev machine

Software development makes use of lots of tools that don't come standard on most computers. Many tutorials you will find will say things like "install git", "use brew to install the cli", or something similar. It is easiest if you can set up many of these things up front, that way you are ready when you need them.

:white_check_mark: Do the following (for Mac users):
* [Install Google Chrome](https://www.google.com/chrome/browser/desktop/index.html)
* [Install iTerm2](https://github.com/nicolashery/mac-dev-setup/tree/2.0#iterm2)
* [Install Homebrew](https://github.com/nicolashery/mac-dev-setup/tree/2.0#iterm2) and [Homebrew Services](https://github.com/nicolashery/mac-dev-setup/tree/2.0#homebrew-services)
* [Install and configure git](https://github.com/nicolashery/mac-dev-setup/tree/2.0#git)
* [Install and Configure Sublime Text 3](https://www.loginradius.com/engineering/beginners-guide-for-sublime-text/)
* Install pyenv / python
  - `brew install pyenv`
  - `.bash_profile` is located in your home directory. (you can get there by typing `cd`). Open it by typing `open .bash_profile`. 
  - Paste this code somewhere in your bash profile: `if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi`
  - `pyenv install 3.6.0`
  - `pyenv global 3.6.0` This sets our global python version
  - Note, pyenv also installed a program called `pip` that is used to download python packages
* Install virtualenv. `brew install virtualenv`
* Install node. `brew install node`
* Install Postgresql. `brew install postgresql`, then `brew services start postgresql`

**NOTE:** To install some programs, you will need to type in your system password. When you type it in, it will not appear in the terminal (to protect your privacy), but it is working. 

## Introduction to Software Packages
Thank goodness, you don't have to start from scratch every time you write software. Developers have written and published lots of tools to help you along the way. Lots of times, for simple projects you can simple string together pieces of code that others have written!

You have likely heard of lots of languages (Python, Java, Javascript, Go, Ruby, R, etc.). The list could go on and on. Each language generally has the same basic functionality, but different benefits and tradeoffs. Typically the core language will contain functionality that is needed for almost any program (like logic operators, math, etc.).

Then, people write "packages" that you can add to the language that do specialized tasks (Like handling interactions with a database, sending an email, encrypting passwords, etc.). This way, any user of the language doesn't have to have all of the code to do every possible thing under the sun, but can mix and match packages to suit their needs.

Each language also has a package manager. The role of the package manager is to make sure that you know the version of each package you are using at any given time, as well as giving you a simple way to receive update to that package or add new packages.

#### Common Languages and their package managers:

**Language** | **Package Manager** | **File name**
--- | --- | ---
Javascript | npm | `package.json`
Python | pip | `requirements.txt`
Ruby | gems | `gemfile`
obj C, swift | cocoapods | `podfile`

We will be using Python and Javascript primarily in these lessons. Do you remember seeing some of these package managers during the `Setup your dev machine` step?

Here is an [example package.json file](https://github.com/sahat/hackathon-starter/blob/master/package.json) from a node.js app. node.js is how you run javascript when not in the browser.

:white_check_mark: Do the following:
* Read over the file, what do you notice?
* Look at the `dependencies` section. Google a few of the names in this format `node.js github <PACKAGE NAME HERE>`. See if you can figure out what several of the packages do based on the README in each repository you find.

Packages are typically "Open Source", which means that they are maintained and developed by a community of developers. The code is often hosted on github for development. Then, it is periodically "pushed" to the package management service (`npm`, `pip`, etc.). Each time the developer pushes new code, she adds a new version tag. Version tags use the [Semantic Versioning spec](http://semver.org/).

The numbers you see next to each package refer to the version of the package you want to use in the app.

## Introduction to Python
Python is a powerful, yet relatively simple language. It is often used for data science or scientific research. It is also often used for backend web development. This week, focus on getting the basics of python down. In coming weeks, we'll build on these basic skills to develop more complex programs.

:white_check_mark: Work through [Codecademy's Intro to Python](https://www.codecademy.com/learn/python)

## Stretch Goals
(These will take some googling on your part)

* Use your new python skills to create a command line program. The program should ask for user input, and respond with an output of your choice. For example, the program could ask "How are you today?", the user inputs "Good", and the computer replies, "Thanks!"
* Get started on the [Codecademy HTML & CSS course](https://www.codecademy.com/learn/web)
* Get started on the [Codecademy Javascript course](https://www.codecademy.com/learn/learn-javascript) (You'll notice a lot of similar structures to what you saw in python!)
