# Python For Noobs

[Home](index.html) [Other Useful Sources](other_sources.html) [About The Author](author.html)



<!-- if-else conditions, scope, loops, iterable items(lists, dicts, sets, tuples ), iterable functions, generator objects, functions, ternary functions, list comprehension, lambda functions-->

1. Datatypes
2. Variables
3. Basic Functions
4. if-else conditions
5. Scope
6. Loops
7. Iterable Data types
8. - lists
   - sets
   - tuples
   - dicts

   Generator Objects
9. Functions

![python logo](python.png) [www.python.org](https://commons.wikimedia.org/wiki/File:Python-logo-notext.svg), Public domain, via Wikimedia Commons

- Wikimedia Commons for header image

***



### Data-types

Datatypes are basically forms of data used in a programming language. To put it simply, humans can understand about three: boolean, integer and linguistic. Python on the other hand uses: int(integers), float(decimal-numbers), bool(truth/false), lists, sets, tuples, dicts, generator and much more. To be specific it uses 15.

\#to test what datatype something is we are using\
\#the "type()" method in python\
print(type(1))\
print(type("Hello World"))\
print(type(0.4))\
print(type(\[1,2,3]))\
print(type({1:"book1", 2:"book2"}))

### Variables

Variables can be thought of stickers taped to objects than boxes that contain the data. This is because the variable actually doesn't store the value but keeps where the object is in memory, when you create a variable python stores it in a dictionary(yes, it works like one), and then when you enter the variable name it looks at what the name is paired with in the dictionary which would be the memory adress of the object. Python's "dictionary" isn't that simple it is called a namespace but we will get to that later in "scope".

\#variables have to follow naming conventions x = 2 y = "a string" z = 0.4 #these are wrong ways #13x = 23 #\_23 = 2 #for = 123 #in python you can't use reserved words(function names) #you can't use non-alphanumeric values #you can't start with a number #you can't have a space

### Basic Functions

This is where we will be going over some basic python functions and maybe operator practices.

\#To kick off, we will start with some math operators #to add two(or more) values, we can use regular old math symbols #here are a few: #addition: 1+1+3 a = 2+3 print(a+4+2) #subtraction: 2-3 a = 5-2-1 print(a-4) #division: 2/2 4/24 print(4/21) #multiplication: 8\*8 82\*3\*1\*4 print(42\*23) #modulo: 3%2 5%2 print(4%2) #round: round(42.234) print(round(2.41)) #floor: 3//2 5//2 print(342//234)

Whew. That was enough math for today. Lets look at some other "real Functions"

\#print(any valid datatype): print(1) print("hello world") print(\[1, "Your name", 3]) print(1+2) input("Tell the user what to type"): name = input("enter your name")) age = input("enter your age") #notice: the input function always gives you a string datatype, "1" and 1 may look like the same on the terminal, #but when you add them it will return 11 #len(any valid datatype with a legnth): print(len(\[1, 2, 3])) print(len("the-m-files")) print(len((1, 2, 3))) #set print(len) #type(dataype you don't know) #since we already know what this one #does we are going to skip this one #because i don't want to waste your time

Ok, that was fun(i hope it was). now, we will get into how to convert between data-types. If you remember how i said that the "input" function only outputs string datatypes even if you asked for a number? and when you tried to add someone's age plus a random number for whatever reason it didn't work? Well now, we can make it work.

\#for now we will only learn to convert #between 3 datatypes and others later #int: #this basically makes it so that it converts other #datatypes into integers #(considering that they are valid inputs) age = int("13") print(age+1) #this wont work: print(int("the-m-files")) #str: #this converts datatypes to strings #considering that they are valid print(str(11)+"is my age")) #float: #this is really close to int, but only works with decimals(int only works with whole numbers) print(float("23.1342"))

Finally. WE are DONE! I know this has been a long section but we are done with the basics. I think we can conclude that you know how to do some basic stuff. With the things you have, I want you to go ahead and build your first project: make a small program that asks your age and calculates what year you were born on. if the age is greater than 110, print to the terminal: you are lying, you can't be that old and be good with devices.

### If-Else conditions

In python, there is a way to check whether or not to run a following peice of code. We can let your program decide what it should run based on what a set of conditions turn out to be. Enough talk and lets get coding

\#If statements: if True: print("True is always True so this will print") #to tell python what code to run if a condition is met you have to indent all the lines on block per every layer of nesting. #the indented lines of code will be executed #to actuall make the if statements useful #we have to use boolean operators! #boolean operators are basically functions that return a true or false value when paired with stuff #here are a few boolean operators\*: # value == value: #this checks if two values are equal, returns true if yes and false if no #value < value: #this checks if an object is less than another #if it is less, it returns true and if not it returns false #value > value: #this checks if an object is greater than another. if yes returns true and if not returns false #value >= value: #this checks whether an object is greater or equal to the other object. if yes, that means that it will return true, if not it will return false. #value <= value: #this checks whether an object is less than or equal to another object. If yes, that means taht it will return true and if not it returns False #value != value: #this checks whether an object is NOT equal to another object. #Ok, now get ready for keywords #and: #this keyword makes it so that you can combine multiple boolean statements and all of them have to return true for the if statement to execute. print(1 == 1 and 2 != 1 and "the-m-files" == "the-m-files") age = 13 sleeps_with_blankie = False if age > 12 and sleeps_with_blankie == False: print("You are a mature teenager") #or: #this keyword also lets you combine multiple boolean statements but unlike the "and" keyword, this only cares if one of the combined bool statements return true and then the entire if conditions resolves to true and executes password = "password" if password == "password" or password == 123: print("Password too common, please choose another")

Ok, that is a good chunk of stuff we covered. Oh, yeah? what were you asking? "Is this section over?" No, hAHahA. This is just the beggining. This is actually when the lesson starts. All the stuff you were reading before this part were just background knowledge to understand what is going to happen...

\#Layering If statements... #off the bat, we are starting with the basic if. #if: movie = "R" #rated age = 10 if movie == "R" and age <= 17: print("You are good to watch this movie") #that was a good if statement but what if we #want more? We know that the audience is not #17, so what if you want to print something else #that is were we can sneak in else. #else: if movie == "R" and age <= 17: print("You are good to watch this movie") else: print("Nice try kid, but you can't watch this movie") #Ok, but what about all the other conditions #that could happen, we know that the kid can either be 17 or not, but what about a different scenario? #well, that is why we have our trusty, old elif: flower = "Daisy" if flower == "Poppy": print("This is a poppy") elif flower == "Tulip": print("This is a tulip") else: print("This is a Daisy")

God, dammit. That is the bare minimum amount of stuff I can teach you before I stopped making sense! I guess its alright. For a begginer its good to stop there without going too deep into system architectures and other shebang full of nonsense that sometimes even I don't understand.

### Scope

So, once again we meet?(variables asking you). Anyways, you know how I said we will be coming back to that part where I was talking about some dictionaries, variables address, python finding variables in an order? Well! it is your lucky day because I will be ranting about how that thing works!

In python there are some variable naming practices that you should follow, which I already talked about. Here is the important thing though: the difference between namespaces and scopes. A lot of programmers(begginers) usually use them interchangebly but they mean different things. A namespace is like a phonebook. It has the person's house and their number, only in our case that number is the location where our value/data is stored and the person's name is the variable's name. If we want to know the value of x and use it in our program, the python interpreter finds it in that phonebook and them go gets the data from the house. A scope though is like the neighborhood the phonebook covers. Lets say you are living in a different city, and want to get data from a person's house living in neighborhood x. you give the magical mailman(python) the persons name in that neighborhood and expect him to go to that person's house and get the data back to you. He obviously can't do that becuase there might be a person with the same name in your neighbor hood, and he wouldn't know where to start searching. To make him do his job you would have to give him where it is located, right? and thats what they basically mean. namespace:think of phonebook, where the names are stored. Scope: think of until where the phonebook covers.

scope is basically, the area where you don't have to specify which namespace to get the variable's data from. Namespace is the phonebook per scope.

<!-- this part has inline css so that the external doesn't have any influence in it -->

<!-- HTML generated using hilite.me -->

```
#a scope in python is the namespace which variable share, python can have many namespaces across levels of nestedness.
#you can't use a variable in a lower nested level in a level above it but can use variables from higher levels lower.

#here are some usecases:

age = 12

def sayage():
    age = 10
    return age

#notice, there are actually two varaibles named age and each store a different value.
#you aren't changing the value of age from above but simply restoring one from below:

#so that is how these to will work:
print(age)
print(sayage())


#but then how does this work:

#well, first python searches for age in it's current namespace(local scope) and then if it didn't find it, it will look someplace else.
age = 12

#so this is the age from the main level:
def sayage():
    return age

print(age)
print(sayage())

#so here is a simple thing:

age = 12 # is a global variable

def sayage():
    age = 10 #and this age is a local variables
    return age


#-----------------------------#
#             LEGB            #
#-----------------------------#

#LEGB, is the rule python uses to search for a variable/constant in localscopes
#it stands for local, enclosing, global and built-in. it will search for that variable in that order and when it finds it, it will stop
#if it doesn't recongnize any of that(doesn't find it) it will return a notfound error.


#here is a small sample that will explain it to you:

def outer():
    x = 10

    def inner():
        x = 5
        return x

    return inner()

#so suppose what do you think will happen if we do this:
print(outer())

#well, the reason it returns 5 is because when python searches for x from line 60 it finds x = 5 in local scope so it just returns that
#and since outer returns whatever the return value of inner is it will print 5

#but suppose we remove the x = 5 from the inner:

def outer():
    x = 10

    def inner():

        return x

    return inner()

#this time it will return 10 because it didn't find it in the local scope so it searches up and finds x=10 so it returns that.
print(outer())


#and finally if we had already defined x outside of the function it will just use that(global level)

x = 15

def outer():

    def inner():

        return x

    return inner()

#so this time when invoking outer we get 15
print(outer())
```

###### https\://hilite.me/ --> credits for making my source code html highlited: [Click to View my github Source code](https://github.com/the-m-files/Python-devlogs/blob/main/Day75-scope.py)

### Loops

Loops in python are self explanatory, a loop is a peice of code that keeps executing a certain number of times, in python you can either loop through an iterable like a string, list, or dict or using the range keyoword we can iterate over a range of numbers and do something.

<!-- HTML generated using hilite.me -->

```
#the first type of loops are iterables, lets see how they work
#lets use a string to keep things easy

name = input("enter your name to check how many letter 'a' there are: ")
a_in_name = 0
for letter in name:
  if letter == "a" or letter == "A":
    a_in_name +=1
print(a_in_name)

#there is an easier method called "count()" but obviosly my students didn't know it

print(name.count("a"))

#coming back to the loops again, here is an example with a list:

grades = [100, 78, 89, 94, 99, 65, 90, 80, 55]

for grade in grades:
  if grade < 55:
    print("Failure")
  else:
    print("Passes")


#and finally here is the one with range:

for i in range(0, 10):
  if i%2==0:
    print(i, "is even")
```

###### here is my sourcecode link" [My github sourcecode](https://github.com/the-m-files/Python-devlogs/blob/main/miscellaneous-loops.py)

### Lists Basic

Lists are exactly like what they sound like. they are just lists, that can contain almost any object in them, have a lot of aplication uses and are mostly a begginers guide to more advanced datastructures.

<!-- HTML generated using hilite.me -->

```
#lists
#lists are the most basic and begginer friendliest type of iterable, 

#to make a list here is how you define it:

mylist = [1, 2, 3, 4, 5, 6] #a list can have multiple same characters and be any legnth long and can be dynamically updated. 

#to get the n-th item of a list, you can use the basic syntax like this:

print(mylist[0]) #lists start counting from 0.

#to add something to your list you can use the append method. 

mylist.append(7) #append basically adds whatever value you give it to the end of the list.
#to be honost lists can contain anything:

random = [2, "banana", "monkey", 42, True, False, 0, [31, 23 , 4]] #yeah, lists can contain other lists too. and other datatypes. 

#to replace something in a list we can also use a similar syntax like this:
mylist[3] = "this position has been replaced" 
print(mylist[3])

#to merge two different lists, we can simply use the add operator
print(mylist+random)

#to insert an element in a specific position we can use the insert property

mylist.insert(2, "this was inserted at line 28")


  
```

###### Source code is from my repo:[link to github page](miscellaneous-basic-list-stuff.py)

### Sets

Sets originate from a mathematical standpoint. A set in mathamatics is basically a group elements or objects that all have something in common(yes nothing in common is something too). Meaning that sets can't have elements or objects that repeat or there aren't any indexes. they have their own operation systems but i am not going to cover those because those are not begginer level even though they are easy.

<!-- HTML generated using hilite.me -->

```
#alrighto, we are at sets now!

#so sets in python are basically just a combination of unordered items, meaning that they don't have
#index values.

#these are the requirements of a set:

#1.) their values have to be hashable(meaning be able to be decoded or immutable)
#2.) they can't have duplicates
#3.) they have higher memory requirements because they use dict like structures within them

#to add an element in a set we can do this:

myset = set(1, 3, 4)

#myset = {1, 3, 4} works too.

myset.add(5) #this is going to be placed randomly because sets don't have indexes

print(myset)

#to add multile items at once we can use the update method:

myset.update([11, 34, 42]) #has to be similar to lists

#to remove something there are two choices:
nums = {10, 20, 30}

nums.discard(99)  # No error
nums.remove(20)   # Removes 20; nums is now {10, 30}
```

###### Source code is from my repo:[link to github page](miscellaneous-sets.py)

### Tuples

Tuples in python are basically a group of elements in a ceratin order, thats all they are. They also happen to be hashable and are heterogenous(they can store other datatypes).

<!-- HTML generated using hilite.me -->

```
#this is about tuples basically

#here are the requirements to be a tuple:

#can't change or alter once created
#meaning it isn't immutable

# Standard tuple
coordinates = (34.05, -118.24)

# Tuple without parentheses (tuple packing)
user = "the-m-files", 14, "Software Engineer"

# Single-item tuple (requires a trailing comma)
single_item = ("retron",)

# Tuple unpacking into separate variables
lat, lon = coordinates
print(lat)  # Output: 34.05
```

###### here is my sourcecode on github:[click to open](https://github.com/the-m-files/Python-devlogs/blob/miscellaneous/miscellaneous-basic-tuples.py)

### Dictionaries(dict)

In python there is a datatype called a dictionary, a dictionary is supposed to store key-value pairs and retrieve the value if you give it the key. They are called hashmaps or hashtables in other langauges because they use a hash to calculate where th item is in memory. They take a lot of memory than lists but are really fast even if there are a million items

<!-- HTML generated using hilite.me -->

```
#dicts are literally just real life dicts but they work a bit differently

#here are the quilifactions to a dict:

#1.) dicts don't have index values, they are sorted by key-value pairs.
mydict = {"home":12, "games":2}

#to add something to a dict we can use these handy syntaxes:

mydict["play"] = 14

#we can also use the setdefault method to get some value from a dictionary but also add it on the fly

mydict.setdefault("math", 0) #finds math if finds it then returns that value, if not then return 0
#also would add the value math:0 to the dict on the fly so the next time it doesn't add it.

#to remove something from a dict we can use the pop method or remove method

#i know I said that the dict doesn't have an index, but python uses an internal index value list to calculate stuff
#here is how pop would work:

subjects = {
    "math":2,
    "ela":2,
    "science":1,
    "music":0.5,
}

subjects.pop(-1) #removes the last item

print(subjects)

#to add multiple elements to a dict, we can use the update method similar to the lists

subjects.update({"health":0.2, "robotics":1.3, "PE":2.1})

print(subjects)
```

### Generator Objects

In python a generator object is a memory location that holds data. It loads the data lazily meaning that it only goes and gets it when you request it, We can't read a generator object with our eyes we need to unpack it or keep requesting stuff.

<!-- HTML generated using hilite.me -->

```
#A generator object basically loads items lazily, meaning it only gives it upon request.
#you just can't read a generator object by looking at it because it is just a memory address
#you have to unpack it or get a certain value.

#here is an example of a generator object

#dont worry about this function, you will understand it later
def square(input):
  for i in range(0, input+1):
    yield i**2 #this is what makes the generator object instead of return

generator = square(10)
print(generator)
print(next(generator)) #requests the value and goes and gets it
print(next(generator))
print(next(generator))

#this is obviously a bad way becuase it is taking to much work.
#we can unpack this into a list and print it all out at the same time:

print(list(generator))
```

###### here is my github sourcecode: [Click To Open](https://github.com/the-m-files/Python-devlogs/blob/miscellaneous/miscellaneous-basic-generator.py)

### Functions

Finally, we are at the last part. This is where we will be going over functions very briefly(not that deeply) and make our own custom functions while learning how they work

In python a function is only ran when it is invoked with its respected arguments. Meaning you can store a function to a variable and then invoke the variable which will run the function. This is object oriented programming side but we will stop here before it gets too complex

<!-- HTML generated using hilite.me -->

```
#Today we are continueing our last lesson. and learning about mostly two things. The "return" keyword and default function values

#to understand why we need the return value here is a good example:

def add(a,b):
    print(a+b)

print(add(1,1))

# when you runn this you could see that it returned "none"
#but running the same function bellow will give you 1+1

def add(a,b):
    return a+b
print(add(1,1))

# in python if you don't give a value for every attribute to a function it will raise errors. to stop this we can set a default value like this:

def multiply(a=1,b=1):
    return a*b

print(multiply(3))

#Bonus!
#It is also possible to specify the type of an attribute to a function,
#look bellow for to see how it is done

def repeat_str(word, times):
    return word*times

print(repeat_str('Hello world', 4))

#the function above is practically just a reg function

def repeat_str(word:str, times:int) -> str:
    return word*times
print(repeat_str("Classified_str", 4))

# by adding ":" after the attrubute you can specify what type of value you are expecting and adding -> lets you decide what type of value the function will give back
```

###### here is my github sourcecode link: [Click to open](https://github.com/the-m-files/Python-devlogs/blob/main/Day3-Function-cont.py)
