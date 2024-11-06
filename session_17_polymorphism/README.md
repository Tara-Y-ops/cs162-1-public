## Polymorphism
Polymorphism is a core concept in programming, particularly in object-oriented programming,
which lets you use a single interface to interact with different types of objects. In
simpler terms, it means that a function or a method can process objects differently based
on their type. For example, imagine a `draw()` function: it might work with different shapes
like circles, squares, and triangles. Each shape class could have its own version of
`draw()`, and polymorphism lets you call `draw()` on any shape object without worrying about
the specifics—each shape knows how to “draw” itself.

In today's class, we will look at several aspects of polymorphism and how it allows a higher level of #abstraction. Here are some of the topics we cover. Work through the topics, and think about how best these topics come together to deepen your understanding of polymorphism.

### Dunder methods
Dunder (short for “double underscore”) methods in Python are special methods with names
that start and end with double underscores, like `__init__`, `__str__`, or `__add__`. They let
you customize the behavior of built-in operations for your objects. For example, `__init__`
is called when you create a new instance of a class, while `__str__` defines what should be
shown when you print an object. Dunder methods make it possible to integrate your custom
classes with Python’s syntax and operations, like making two objects addable or comparable,
just like numbers or strings.

### Logging handlers
Logging handlers in Python are part of the logging module, which helps you track events during the runtime of a program. Handlers are responsible for determining where your log messages go—such as the console, a file, or even over the network. For example, a FileHandler sends logs to a file, while a StreamHandler outputs them to the console. You can use multiple handlers to send logs to different places simultaneously, and each handler can have its own level and formatting, making logging flexible and highly customizable for different needs.

### Abstract Base class
An Abstract Base Class (ABC) in Python is a blueprint for other classes, meant to define a set of methods that subclasses must implement. Think of it as a set of rules or a checklist. If you have an ABC called Vehicle with an abstract method `move()`, any subclass like Car or Bike must define exactly how they “move.” You can’t create an instance of an ABC directly; it’s designed solely to ensure consistency in how subclasses behave, making your code more organized and reliable.

## Questions:

### 1. DIY Class hierarchy

Using AI tools, create a class hierarchy of your own design. You should have
at least 6 classes, and at least 2 levels of inheritance. You should have at
least two polymorphic methods that are overridden in the child classes.

For example, you can have `Animal` as the base class, `Mammal` and `Bird` as the
first level of inheritance, and `Dog` and `Cat` as the second level of inheritance.
You can then have a polymorphic method `speak()` and `act()`.

**Please don't do an animal hierarchy!** I want to see your creativity!

Come to class, with your code ready to paste for the prep poll.

### 2. The Python base `object`

Python provides certain functionality to all classes.

At the REPL, typing `type(x)` will show what type of variable `x` is, while
`dir(x)` will reveal all the methods that x has. Investigate the default behavior
of t. Examine the behavior that python gives using the following few lines of code:

```python
class BlankClass(object):
    '''This is a Blank class for CS162.'''
    pass
t = BlankClass()

class ClassWithAttr(object):
    x1 = 1
    x2 = 2

my_attr = ClassWithAttr()
my_attr.x3 = 3
```

Now find out about the following methods:

1.  help(t)
2.  type(t)
3.  dir(t)
4.  hash(t)
5.  id(t)
6.  hasattr(my_attr,'x3')
7.  getattr(my_attr,'x3')
8.  delattr(my_attr,'x3')
9.  vars(my_attr)
10. bool(t)

_Come to class able to give clear explanations of what is going on in each of
the above methods, and when one might use them._

### 3. Dunder methods

Using AI tools create a Python class that implements 5-10 interesting dunder
methods.
A good list of dunder methods can be found [here](https://mathspp.com/blog/pydonts/dunder-methods).

Please choose the dunder methods yourself, and make sure that you choose
methods that you understand. You should be able to explain what each method
does, and when it is called.

1. Write calling code that shows off the functionality of your dunder methods.
2. Add docstrings to your class and the dunder methods, and use the `help()`
   function to show off your documentation.
3. Bring your code to class and be prepared to paste it into breakout notes.

### 4. Logging

Logging is very useful, and a great example of polymorphism in action.

First, read through the following tutorial, so that you
know how to use the logging library correctly:
https://realpython.com/python-logging/

Now read up on the different logging handlers here:
https://docs.python.org/3.5/library/logging.handlers.html#module-logging.handlers

Look at the source code for the logging handlers here:
https://github.com/python/cpython/blob/3.5/Lib/logging/handlers.py

1. Build up a list of the classes defined in the logging library, and all
   the parent classes that they inherit from.
2. Now choose a class that inherits from logging.Handler and list all the
   methods that one can call on that handler.
