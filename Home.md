# Stepping up your JavaScript skill by Learning OOP(object-oriented programing)
# Table of Content
1. [Introduction](#Introduction)
2. [What is OOP](#What-is-OOP)
3. [Why is OOP important in your JavaScript Journey](#Why-is-OOP-important-in-your-JavaScript-Journey)
4. Four Pillars of OOP (Encapsulation, Abstraction, Inheritance, Polymorphism)
5. [Starting out with the course](Starting-out-with-the-course)
6. [Creating basic Object](#Creating-basic-Object)
7. [Accessing Object Properties](#Accessing Object Properties)
8. [Creating a method](#Creating-a-method-in-an-Object) 
9. [What is Constructor function](#What-is-Constructor-function)

In JavaScript and Programming in General we have Three programming paradigms which are Procedural Programming, Object Oriented Programming, and Functional Programming, Which are simply the different ways we can write or organize our code.

Starting out with JavaScript, procedural programming is the most obvious style to start with which is why I believe we were all introduced to procedural programming this style is basically writing sequential series of execution steps and tasks for the engine to execute your code step by step.

Moreover to advance as a JavaScript developer you need an in-depth knowledge of Object Oriented Programming (OOP). In this article, you will be learning all about OOP from the ground up. 

In this article you will learn how to create a basic JavaScript object, and then move on to more advanced concepts like constructors and classes.

Before continuing with this article you should have a basic understanding of JavaScript. Here is a link [FreeCodeCamp basic JavaScript Course](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#basic-javascript) but you can learn it as a paradigm on its own

Throughout this article I would be using OOP in place of Object-Oriented Programming.

So without further ado let's delve right in.


#### What is OOP
OOP is simply creating a default object template from which we can create different other objects. The default object template is usually referred to as a blueprint while the other objects created out of it are called instances.

#### Why is OOP important in your JavaScript Journey

 OOP comes with some pretty advantages that make it important in your JavaScript journey and they  include:

* OOP is faster and easier to execute
* OOP provides a clear structure for the programs
* OOP helps to keep the JavaScript code DRY "Don't Repeat Yourself", and makes the code easier to maintain, modify and debug
* OOP makes it possible to create full reusable applications with less code and shorter development time

#### Starting out with the course
To grasp the core concept of objects, you need to approach it like you're dealing with a real-life object that you see and interact with in your day-to-day activities. 

For example, when you leave your apartment for work, you will probably drive in your car or a public car, and on the way would see Mr. John jogging with His Dog and you probably see school the kids going to school, and you could also see birds if you look out of the window before you get to the office.

Now apartments, cars, dogs, school kids, and birds are all objects with their different qualities/properties and it's these various qualities that make each of these objects unique.

Apartments have bedrooms, cars have wheels, birds have wings, etc. and with these detail, rather than grouping cars and dogs together, we can group the different objects based on their qualities. making it well structured and easy to carry out any function on them.

Another important thing to note is that while grouping objects with the same qualities/Properties together you would notice that each also has different value/s e.g There are apartments that are 3bedrooms, while some are 4bedrooms, and so on. They are all apartments and would be grouped under one object but their values are different.


#### Creating basic Object
We are going to be the basic object of different users of a particular product.

```
let user = {
 firstName: "Sucess",
 lastName: "Ibekwe", 
 gender: "male", 
 age: 26
};

```

The code above is basically how an object is created, we start by declaring the name of our object which in this case is "user", and we set it equal to the different properties.

The opening and closing curly braces are called object literals, and your properties must be nested inside of the curly braces for it to be an object just like we need opening and closing square parenthesis to declare an array.

Properties of an object are not written in double quotes but if the value of the property is a string then you will have to wrap the string in double quotes (""), but if the value is a number we don't wrap them in double quotes.

The object uses comma (,) instead of semi-colons (;) to separate different properties. So after adding a property and its value, you need to add a comma (,) at the end before you can create another property. 

One important thing to note is that every object is made up of different property/value pairs. In the case of the user object created above, it is made up of three properties which are "firstName", "lastName", and "gender" and each of these properties has its own value, and I know you probably guessed what the values are already. They are "Success", "Ibekwe", and "male".

let's look at one more example by creating a dog object whose name is Spot and it's a caucasian breed with 4 legs.
`let dog = {name: "Spot", breed: "caucasian", numLegs: 4}`.

Now that we can create a basic object, let's look at how to access the properties of an object to get values of that property. This is very important because you will need to get the values of an object in order to work with it in your code.

#### Accessing Object properties
To access properties in an object we use the DOT notation. let's see how it works using the dog object that we created previously.

To get the value of the name property in the dog object, you start by writing the name of the object and then a dot (.) followed by the name of the property you want to access.

`
dog.name
`

when you do a console.log you will get the value of the property printed in the console

`console.log(dog.name)// this will print "Spot" to the console`

Create a JavaScript file in any code editor of your choice, copy the dog object and paste it in and then try to access the different properties using the Dot notation and console.log it to the browser to see the result. 

#### Creating a method in an Object
A method is a special type of property in an object, they act like a regular function in JavaScript, and they are used to create different functionality and behavior in an object

let's create a method for our dog object that will return the name of the dog and the breed.

```
let dog = {
name: "Spot",
breed: "caucasian",
numLegs: 4, 
sayName: function(){
return "The name of this dog is " + dog.name + " and it's a " + dog.breed + " breed.";
} 
}

```

We just added a method to our dog object and whenever that method is called the function will run. just as we can access other properties in an object we can also access methods in an object using the dot notation like so:

`dog.sayName` 

```
console.log(dog.sayName) // This will print "The name of this dog is Spot and it's a caucasian breed." to the browser console.

```

 As an exercise create your own method that will print the name of the dog and the number of legs i.e "The name of this dog is Spot and it has 4 legs"

#### Introducing the _this_ keyword into our object

The _this_ keyword is a very important tool when writing code in OOP. it is used to make our code more reusable. If you don't understand the concept of the _this_ keyword I would recommend you study it [drop link], but to go further in this article, just know that the _this_ keyword points to the object that is calling the method.

 let's see an example of how the _this_ keyword is used using our dog object.

```
let dog = {
name: "Spot", 
breed: "caucasian", 
numLegs: 4, 
sayName: function(){
return "The name of this dog is " + this.name + " and it's a " + this.breed + " breed.";
} 
}

```

In the sayName method, we replaced the `dog.name` to `this.name`, and the `dog.breed` to `this.breed`. if we run the function in the console we would still get the same result as the previous one

```
console.log(dog.sayName)// this will still print "The name of this dog is Spot and it's a caucasian breed." to the browser console

```. 
Since it's the dog object that is calling the `sayName` method, the _this_ keyword would point to the dog object

#### Why is it important to use _this_ keyword `this.name` rather than manually using the object name to access the property like this `dog.name`?

One major importance of the _this_ keyword is that it makes our code reusable. Imagine if we change the name of our object from dog to pet, that means we will need to change all the code in the method referencing the initial object name (dog). This really becomes a problem if we have up to 50 object where the code in the method is referencing the initial object name (dog).

let's look at an example. Let's change the name of our previous object from dog to pet and call the method using the new object name.

```
let pet = {
name: "Spot", 
breed: "caucasian", 
numLegs: 4, 
sayName: function(){
return "The name of this dog is " + dog.name + " and it's a " + dog.breed + " breed.";
} 
console.log(pet.sayName)// this will print "ReferenceError: dog is not defined" 
}

```
To be able to get the correct result we would need to change all the code referencing dog to pet.


Moreover when we use the _this_ keyword if the name of the object changes from dog to pet, the _this_ keyword would always point to the new pet object.

let's still look at an example. Let's change the name of our previous object from dog to pet and call the method using the new object name.

```
let pet = {
name: "Spot", 
breed: "caucasian", 
numLegs: 4, 
sayName: function(){
return "The name of this dog is " + this.name + " and it's a " + this.breed + " breed.";
} 
console.log(pet.sayName)// this will not throw any error, it will print "The name of this dog is Spot and it's a caucasian breed." to the console
}

```

You will appreciate the _this_ keyword as move on to create an object using the Constructor function.

#### What is Constructor function

A constructor is simply a function, like every normal function in JavaScript but rather than return values, it is used to create reusable properties and methods that will be used as a model to create new objects.

##### How to create a Constructor function


```
function Dog() {
  this.name = "Albert";
  this.color = "blue";
  this.numLegs = 2;
}

```












 

