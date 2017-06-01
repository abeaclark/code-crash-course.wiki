TO BE UPDATED!!!

# Week 2
* [Psuedocode](#psuedocode)
* [Introduction to Object-oriented programming](#introduction-to-object-oriented-programming)
* [Build command-line programs](#build-command-line-programs)
* [Introduction to databases and ORMs](#introduction-to-databases-and-orms)
* [Design Basics](#design-basics)
* [Introduction to HTML and CSS](#introduction-to-html-and-css)
* [Your first static site](#your-first-static-site)
* [Deploy a static site](#deploy-a-static-site)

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

#### References:
* https://www.udacity.com/wiki/classes

## Build command-line programs
## Introduction to databases and ORMs
## Design Basics
## Introduction to HTML & CSS
## Your first static site
## Deploy a static site