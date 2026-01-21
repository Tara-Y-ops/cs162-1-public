# Hierarchical Todo List App

## Description

The goal of this assignment is to create a web application that allows users to
create hierarchical todo lists. The application should allow users to create
multiple lists, and each list should be able to contain multiple items. Each
item should be able to contain multiple sub-items, and so on. The user should
be able to create, edit, and delete lists and items. The user should also be
able to move items between lists.

Your visual design can be very straightforward. In practice, a
true recursive solution is difficult to style in a way that is both
visually appealing and easy to use. For this reason, you are allowed to
limit the depth of the hierarchy to 3 levels. (This means that
each list can contain items, and each item can contain sub-items, and
each sub-item can contain sub-sub-items, but no further.)

The true value of a hierarchical todo list is that it allows users to
hide the sub-items of a given item. This allows users to focus on the
most important tasks, and to hide the details until they are ready to
deal with them. For this reason, your application should allow users
to hide and show the sub-items of any item.

## Submission

1. Your primary submission must be a Zip file containing all the
code and documentation for your project. This will allow your grader
to run your code and interact with the app.
2. You need to demo your project. Provide a link in your
`README.md` file to a screen recording of you using your app and
explaining what you are doing. Demo all the features of your project.
 The screen recording should be at most 5 minutes long but probably
 more like 3 minutes long in most cases.
3. You need to provide a schema illustrating how different parts of the application are connected.

## Installation

As part of your submission you must include a Zip file with all the necessary
code and dependencies (eg. `requirements.txt`), and a `README.md` file. To get your
application to run should only require the following steps:

**Flask on macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
python3 app.py
```

**Flask on Windows:**

```bash
python3 -m venv venv
venv\Scripts\activate.bat
pip3 install -r requirements.txt
python3 app.py
```

**Node.js:**

```bash
npm install
npm start
```

**Please download your assignment and run it with the above commands before finalizing it!**

## Hints and best practices

- Write a clear README to give an overview of your project, its
features, and where the different parts of the code are located.
- Focus on how the tool is built, and not what is being built.
- Write detailed code comments. The code comments should explain
the intent of the different parts of your code. (Or get a tool
which comments your code for you!)
- Make sure your screen recording is shared/viewable by your
grader. [Loom](https://loom.com/) is a great tool that runs in
your browser and is free for educational (`.edu`) accounts. (You
don't have to use Loom if you prefer something else.)
- Please don't worry about polishing your demo! It's fine if you
make mistakes, and it's fine if you have to repeat yourself. The
purpose of the demo is to show that you have a working app, and to
give you a chance to explain what you did.
- Make sure that the virtual environment `venv` is **not** included
in your Zip file. Virtual environments are not portable, and if you
installed it on your laptop then it is unlikely to work anywhere
else.
- Remember that you can use AI tooling like ChatGPT and Github Copilot to generate
any and all code. I have found Copilot to produce good documentation, and works well
with a multiple directory/file project. ChatGPT can produce fairly large initial
prototypes (which Copilot can then modify). In this course directly asking ChatGPT
to produce exactly what is needed and submitting it is not cheating and is encouraged.
- Please reach out to the TAs or your instructor if you have spent multiple
hours on the same bug.

## MVP Requirements

1. The app needs to be standalone and only depend on the installation (no third party services are allowed.)
The app should run locally without internet connection.
3. The app should have multiple users. Each user should only see their own tasks.
4. Users should not be able to modify any other user's tasks.
5. Forgot password functionality is *not* required.
6. Users should be able to mark tasks as complete. (This can either hide the
task, or delete it entirely.)
7. Users should be able to collapse (or expand) a task. This means that all
subtasks are hidden from (or shown to) the user.
8. Users should be able to move a top level task to a different list. (No other
permutation is required, for example moving a sub-sub-task to a sub-task is too
complicated for an MVP.)
9. Your data should be saved somewhere durable, but the exact schema/approach
is not important for this assignment. Sqlalchemy is recommended, but oher choices
are also all fine.

## Extensions

1. Allow the todo items to be infinitely nested and ensure that they render nicely to the screen. (Nice here is relative - pretty much any representation that is 10 layers deep will look awful. Just make sure that all the text is visible, and the columns are of a reasonable width)
2. Allow each user to move tasks / subtasks around arbitrarily.
3. Test your code! Unit tests are the best, and a suite of good tests will get a bonus 4 for #testing.

## Modifications

You can do this using exclusively Flask, and you can do this using exclusively React. But you will probably have a better product if you use a bit of both. There are cases where you might want to be strategic, for example, you might want to focus your efforts exclusively on the backend for this project, and for the final project. 

More generally, if you want to deviate in any way from the above guidelines, that is (probably) fine! Please stay after class
and let your instructor know what you would like to do. They will help ensure that the modification is appropriate. (Preferably also make a note in your README of which class, and when the discussion happened.)
