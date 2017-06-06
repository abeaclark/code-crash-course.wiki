# Week 3
* [Code Hygiene](code-hygiene)
* [Database Schema Design](database-schema-design)
* [SQL](sql)
* [ORMs](orms)
* [Environments](environments)
* [Anatomy of a Web App](anatomy-of-a-web-app)
* [Your first Web App](your-first-web-app)
* [Code Hygiene](code-hygiene)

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

## Environments


## Anatomy of a Web App
## Your first Web App