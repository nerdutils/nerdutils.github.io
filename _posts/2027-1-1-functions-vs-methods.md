---
layout: post
title: Functions Vs. Methods
description: In python a method is an attribute to an object or class. A Function on the other hand is something defined by others or yourself to take in inputs and do something with them.
tags: [Python]
style: fill
color: success
---

# Functions VS Methods
In python a method is an attribute to an object or class. A Function on the other hand is something defined by others or yourself to take in inputs and do something with them.
The main difference is that methods can only be inflicted on the object rather than anything else and also they are contained within the objects rather than externally placed. 

Here is a comprehensive example:

```python
def somefunc(a, b):
  return "you gave me " a, b

somefunc(2, "slaps") #functions are always called like this
```
meanwhile methods:
```python
print("lol".upper())
``` 
- They are always called by using the dot because of them being built into the objects
- You will get this if you new OOP(object oriented programming)

