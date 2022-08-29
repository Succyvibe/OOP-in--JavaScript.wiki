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

In JavaScript and Programming in General we have Three programming paradigms which are Procedural Programming, Object Oriented Programming, and Functional Programming, and they are simply the different ways with which we can write or organize our code.

Starting out with JavaScript, procedural programming is the most obvious style to start with which is why I believe we were all introduced to procedural programming at the start of our JavaScript journey. This style is basically writing sequential series of execution steps and tasks for the engine to be able to execute the code step by step.

Moreover to advance as a JavaScript developer you need an in-depth knowledge of Object Oriented Programming (OOP). In this article, you will be learning all about OOP from the ground up. 

In this article, you will learn how to create a basic JavaScript object, and then move on to more advanced concepts like constructors and classes, and finally the four fundamental principles of OOP.

Before continuing with this article you should have a basic understanding of JavaScript. Here is a link [FreeCodeCamp basic JavaScript Course](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/#basic-javascript) but you can learn it as a paradigm on its own

Throughout this article I would be using OOP in place of Object-Oriented Programming.

So without further ado let's delve right in.


#### What is OOP

OOP is one of the programming paradigms that builds its concept around "objects", these objects are used as a blueprint to describe real-world features. The object may contain data(properties) and code(method), the methods can be used to create procedures or behaviors for the different data. The object makes it possible for us to pack data and its corresponding behavior into one block.

OOP was developed to help developers organize their code, to make it more flexible and easier to maintain (In a more general term it is known as avoiding spaghetti code)


#### Why is OOP important in your JavaScript Journey

OOP comes with some pretty advantages that make it important in your JavaScript journey and they  include:

* OOP is faster and easier to execute
* OOP provides a clear structure for the programs
* OOP helps to keep the JavaScript code DRY (`Don't Repeat Yourself`), and makes the code easier to maintain, modify and debug
* OOP makes it possible to create full reusable applications with less code and shorter development time


Benefits of OOP include:

Modularity. Encapsulation enables objects to be self-contained, making troubleshooting and collaborative development easier.
Reusability. Code can be reused through inheritance, meaning a team does not have to write the same code multiple times.
Productivity. Programmers can construct new programs quicker through the use of multiple libraries and reusable code.
Easily upgradable and scalable. Programmers can implement system functionalities independently.
Interface descriptions. Descriptions of external systems are simple, due to message passing techniques that are used for objects communication.
Security. Using encapsulation and abstraction, complex code is hidden, software maintenance is easier and [internet protocols](https://www.techtarget.com/searchunifiedcommunications/definition/Internet-Protocol) are protected.
Flexibility. Polymorphism enables a single function to adapt to the class it is placed in. Different objects can also pass through the same interface.

#### Starting out with the course

To grasp the core concept of objects, you need to approach it like you're dealing with a real-life object that you see and interact with in your day-to-day activities. 

For example, when you leave your apartment for work, you will probably drive in your car or a public car, and on the way would see Mr. John jogging with His Dog and you probably see school the kids going to school, and you could also see birds if you look out of the window before you get to the office.

Now apartments, cars, dogs, school kids, and birds are all objects with their different qualities/properties and it's these various qualities that make each of these objects unique.

Apartments have bedrooms, cars have wheels, birds have wings, etc. and with these detail, rather than grouping cars and dogs together, we can group the different objects based on their qualities. making it well structured and easy to carry out any function on them.

Another important thing to note is that while grouping objects with the same qualities/Properties together you would notice that each also has different value/s e.g There are apartments that are 3bedrooms, while some are 4bedrooms, and so on. They are all apartments and would be grouped under one object but their values are different.


#### Creating basic Object

We are going to be creating a basic object.
An object is a non-primitive data-type that allows a developer to store different collections of data. Each object is made up of a key/value pair separated by commas and they are wrapped in curly braces {}, and the curly braces are known as an object literal. 

#### Syntax

```
const objectName = {

   key1: value1,

   key2: value2

}

```

The variable objectName declared above represents the name of the object, key1 and key2 represents the various properties and value1 and value2 represent the individual values of key1 and key2.

Ok now let's create our first object using the above syntax

```
// object creation
const person = { 
    name: 'Success',
    gender: 'male'
    age: 26
};
console.log(typeof person); // object

```

The code above is basically how an object is created, we start by declaring the name of our object which in this case is "person", and we set it equal to the different key:value pairs.

The opening and closing curly braces are called object literals, and all key:value pairs must be nested inside of the curly braces for it to be an object just like we need opening and closing square parenthesis `[]` to declare an array.

The keys of an object are not written in double quotes but if the value of the key is a string then the string will be wrapped in single or double quotes (""), but if the value is a number we don't wrap them in double quotes.

The object uses comma (,) instead of semi-colons (;) to separate different key:value pair. So after adding a key:value pair, you need to add a comma (,) at the end before you can create another key:value pair. 

One important thing to note is that every object is made up of different key:value pairs. In the case of the person object created above, it is made up of three keys which are `"name"`, `"gender"`, and `"age"` and each of these keys has its own value, and I know you probably guessed what the values are already. They are "Success", "male", and "26".

let's create one more person object.

```
let person = {
name: "Lucy", 
gender: "female", 
age: 24
}

```

Now that we can create a basic object, let's look at how to access the properties of an object to get the values of each key. This is very important because every developer will need to get the values of an object in order to add some functionality or when implementing logic in your code.

#### Accessing Object properties

To access the properties of an object we either use the DOT notation or Bracket notation. let's access the properties in the person object we just created.

1. Using dot Notation

Here's the syntax of the dot notation.
`objectName.key`..

where `object.Name` is the name of the object followed by a dot `(.)` and the `key` represent the name of the particular property we want to access

Example,

```
const person = { 
    name: 'Success', 
    gender: 'male',
    age: 26, 
};

```

To get the value of the name property in the person object, we start by writing the name of the object and then a dot (.) followed by the name of the property we want to access.

// accessing property

```
person.name

console.log(person.name); //this will display the value Success in the console.

```

Create a JavaScript file in any code editor of your choice, copy the person object and paste it in and then try to access the different properties using the Dot notation and console.log it to the browser to see the result. 

2. Using bracket Notation
Here is the syntax of the bracket notation.

objectName["propertyName"]

For example

```
const person = { 
    name: 'Success', 
    gender: 'male',
    age: 26, 
};

```

To get the value of the name property in the person object using the bracket notation, we start by writing the name of the object and then wrapping the property name with opening and closing square bracket `[""]`.


// accessing property

`person["name"]`;



```
console.log(person["name"]); // this will display the value Success in the console.

```

#### Creating a method in an Object

A method is a special type of property in an object that has a function value, they act like a regular function in JavaScript, and they are used to create different functionality and behavior for the data in an object

let's create a method for our person object, that will welcome the person.


```
const person = { 
    name: 'Success', 
    gender: 'male',
    age: 26, 
    welcome: function(){
    console.log('Welcome Success')
}
};

```

We just added a message method to our person object, and just as we can access other properties in an object we can also access methods in an object using the dot or bracket notation like so:

```
dog.message()

console.log(dog.message()) // This will print "Welcome Success" to the browser console

``` 

**note** In the case of a method, function is used as the value for a key, in the context of the message key. That's why we used person.message() instead of person.message to call the function inside the object.

 As an exercise create your own method that will print "Success, welcome to OOP".

#### Introducing the _this_ keyword into our object.

The _this_ keyword is a very important tool when writing code in OOP. it is used to make our code more reusable. If you don't understand the concept of the _this_ keyword I would recommend you study it [drop link], but to go further in this article, just know that the _this_ keyword can be used to perform three tasks:
1. To access a property of an object from within a method of the same object.
2. To point to the object that is calling a method.
3. To declare reusable properties in construction function

 let's see an example of how the _this_ keyword is used using our person object.

```
const person = {
    name: 'Success',
    gender: 'male',
    age: 26,

    // accessing name property from within a method by using this.name
    message: function() { console.log('Welcome' + ' ' + this.name); }
};

person.message();

```

In the message method, we replaced the `person.name` to `this.name`. if we run the function in the console we would still get the same result as the previous one which is `'Welcome Success'`

We got the same result as the previous one when we used `this.name` because of the second task we listed above that the `this` keyword performs. Since it's the `person` object that is calling the `message` method, the `this` keyword inside of the `message` method will refer to the person object that is calling the method. 


#### Why is it important to use _this_ keyword `this.name` rather than manually using the object name to access the property like this `person.name`?

One major importance of the _this_ keyword is that it makes our code reusable. Imagine if we change the name of our object from person to user, that means we will need to change all the code in the method referencing the initial object name `person`. This really becomes a problem if we have up to 50 object where the code in the method is referencing the initial object name `person`.

let's look at an example. Let's change the name of our previous object from person to user and call the method using the new object name.

```
let user = {
name: "Success", 
gender: "male", 
age: 4, 
message: function(){
return "The name of this user is " + person.name + " and it's a " + person.gender"
} 
console.log(person.message)// this will print "ReferenceError: user is not defined"
}

```
To be able to get the correct result we would need to change all the code referencing person to user.


Moreover when we use the _this_ keyword if the name of the object changes from person to user, the _this_ keyword would always point to the new user object and not the old person object.

let's still look at an example. Let's change the name of our previous object from person to user1 and call the method using the new object name.

```
let user1 = {
name: "Success", 
gender: "male", 
age: 4, 
message: function(){
return "The name of this user is " + this.name + " and it's a " + this.gender."
} 
console.log(user1.message)// this will print "The name of this user is Success and it's a male". 
}

```

You will appreciate the _this_ keyword as move on to the Constructor function.

#### What is Constructor function

A constructor is simply a function, like every normal function in JavaScript but rather than return values, it is used to create reusable properties and methods that will be used as a model to create a new object, it does that by using the `new` keyword when calling the constructor.


let's see how that works in the next section.


##### How to create a Constructor function

```
// constructor function
function Person () {
    this.name = 'Success',
   this.gender= 'Male'
    this.age = 26
}

// create an object
const person1 = new Person();

```

**syntax breakdown**

We created a `Person` construction function and defined the various properties using the `this` keyword. To create a new person object from the construction function, we created a variable called `person1` which will be the name of the new object and we assigned it to the Person constructor by calling the Person function with the `new` keyword attached to it.

**Note** that the `this` keyword inside the constructor always refers to the object that is calling the constructor function.
The `new` keyword simply sends a command for a new instance of `Person` called `person1` to be created.

Now our `person1` object will have all the properties defined inside the `Person` constructor function, and just like every object we can access the properties of the `person1` object and we can also modify the different properties using the `dot` notation.

```
console.log(person1.name);
console.log(person1.gender);
console.log(person1.age);
These will display 'Success', 'Male', and 26 in the browser console.

```
In nutshell, constructor functions are used to create objects, and it is considered good practice to capitalize the first letter of a constructor function, from the constructor we can create different objects.

#### Creating different Objects with Constructor Function

```
// constructor function
function Person () {
    this.name = 'Success',
    this.gender = 'Male',
    this.age = 26,

     message = function () {
        console.log('Welcome' + ' ' + this.name);
    }
}

// create objects
const person1 = new Person();
const person2 = new Person();

// access properties
console.log(person1.name);  // Success
console.log(person2.name);  // Success

```
but there is a drawback here, every object created out of the Person constructor function will have the same property value, what if we want objects with different property values? for example, a person object whose name is Lucy and is a female.

To make our constructor more dynamic we can extend it to accept arguments, this allows us to create different objects with different property values.
let's see how it works using the Dog constructor, but this time extend it to receive arguments.

```
constructor Person(name, gender, age){
this.name = name;
this.color = gender;
this.age = age;
message: function(){
console.log(`You just created a new Dog object called ${this.name}`)
}

};

```

now we can create different objects from the constructor function with different properties.
example:

```
let person1 = new Person("Success", "Male", 26)
let person2 = new Person("Lucy", "Female", 20)

```
we have been able to create different objects with their different property value using the constructor function.
The person2 object will create a new instance of `Person` with `name`, `gender`, and `age`, set to `Lucy`, `Female`, and `20`.

This functionality makes our constructor more flexible by allowing properties to be defined for each `Person` at the time of creation. It is this flexibility that makes the constructor function useful.

#### Prototypes

A prototype allows us to inherit properties from an object. Every object in JavaScript has a default prototype property which acts as an accessor property that gives us access to the [[Prototype]] of the object through which it is accessed. 

From the previous Person constructor, we defined a `message` method. This method is available for every object we create with the constructor function.
The `person1` and `person2` objects we created will automatically have the message method.

But if we don't want all the objects that we created to have the message method, we can store the message method in the constructor prototype like so:

```
Person.prototype.message =function (){
 console.log(` You just created a new Dog object called ${this.name}`)
};

```

Now all instances of Person have the message property, and we can access it using the dot notation like so:
person1.message

#### Let's put everything together.

```
// constructor function
function User () {
    this.name = name;
    this.gender = gender;
    this.age = age;
   
}

// creating objects
const user1 = new User("Mark", "Male", 44);
const user2 = new User("Lucy", "Female", 30);

// adding property to constructor function
Person.prototype.message = function(){
console.log(`You just created a new User object called ${this.name}`)
};

// prototype value of User
console.log(User.prototype); //this will the display the message in the console.

// inheriting the property from the prototype
console.log(user1.message);
console.log(user2.message);

In the above program, we have added a new property gender to the Person constructor function using:
Dog.prototype.message =  function(){
console.log(`You just created a new Dog object called ${this.name}`);
};

```

The object user1 and user2 inherit the property message from the prototype property of the User constructor function.

Hence, both objects user1 and user2 can access the message property.

The prototype is used to provide additional properties to all the objects created from a constructor function. 

### Add Methods to a Constructor Function Using Prototype
You can also add new methods to a constructor function using prototype. For example,

```
// adding a method to the constructor function
User.prototype.sayHello = function() {
    console.log('hello' + ' ' +  this.name);
}

user1.sayHello(); // hello Mark
user2.sayHello(); // hello Lucy

```

In the above program, a new method sayHello is added to the User constructor function using a prototype.

### Changing Prototype

If a prototype value is changed, then all the new objects will have the changed property value. All the previously created objects will have the previous value. For example,

``` 
// constructor function
function User() {
    this.name = 'Success'
}

// add a property
Person.prototype.age = 26;

// creating an object
const user1 = new User();

console.log(user1.age); // 26

// changing the property value of prototype
User.prototype = { age: 46 }

// creating new object
const user3 = new Person();

console.log(user3.age); // 46
console.log(user1.age); // 26

```

**Note**: You should not modify the prototypes of standard JavaScript built-in objects like strings, arrays, etc. It is considered a bad practice.

### JavaScript Prototype Chaining

If an object tries to access the same property that is in the constructor function and the prototype object, the object takes the property from the constructor function. For example.

```
function User() {
    this.name = 'Success'
}

// adding property 
User.prototype.name = 'Peter';
User.prototype.age = 26

const person1 = new Person();

console.log(user1.name); // Success
console.log(user1.age); // 26

```

In the above program, a property name is declared in the constructor function and also in the prototype property of the constructor function.

When the program executes, person1.name looks in the constructor function to see if there is a property named name. Since the constructor function has the name property with value 'Success', the object takes value from that property.

When the program executes, person1.age looks in the constructor function to see if there is a property named age. Since the constructor function doesn't have age property, the program looks into the prototype object of the constructor function and the object inherits property from the prototype object (if available).

`Note: You can also access the prototype property of a constructor function from an object.`

```
function Person () {
    this.name = 'John'
}

// adding a prototype
User.prototype.age = 26;

// creating object
const user3 = new User();

// accessing prototype property
console.log(USer.__proto__);   // { age: 26 }

```

In the above example, a person object is used to access the prototype property using __proto__. However, __proto__ has been deprecated and you should avoid using it.

### Classes
classes is a modern JavaScript feature, it was introduced in the ES6 version of JavaScript. Has the same functionality as the constructor function but it is seen as syntactic sugar, used for creating objects in a more easy and fast way.

The class creates a blueprint from which we create different objects.

To grasp the concept of class, we have to see it as the design of a building designed by an architect. The design contains all the details about the various sections of the building like the floors, doors, windows, etc. It is based on these designs, we can build a house. House is the object.

Furthermore, multiple houses can be made from the same design, so also we can create multiple objects from a class.

#### Syntax

```
 // creating a class
class Person {
  constructor(name) {
    this.name = name;
  }
} 

```
We use the `class` keyword to create a classes and define the properties inside a constructor function, from it then we can create as many objects that we want.

example

```
// creating a class
class Person {
  constructor(name) {
    this.name = name;
  }
}

// creating an object
const person1 = new Person('John');
const person2 = new Person('Jack');

console.log(person1.name); // John
console.log(person2.name); // Jack

```

From the example above, we created two objects using the class constructor. Creating objects from classes is exactly the same way we create objects from a constructor function.

We declare the name of the object and then assign it to the class with `new` keyword.

#### Defining Methods in a Class.

Just like we can define a method in a constructor function, We can also define methods in a classes. But defining methods in a class is more easy and fast.

Example 

```
class Person {
    constructor(name) {
    this.name = name;
  }

    // defining method
    greet() {
        console.log(`Hello ${this.name}`);
    }
}

let person1 = new Person('John');

// accessing property
console.log(person1.name); // John

// accessing method
person1.greet(); // Hello John

```
 
From the example we defined the method by simply giving the name of the method followed by opening and closing parenthesis `()`., and we accessed the method using the dot notation, we called the method using its name followed by () `person1.greet()## `


### Four fundamental Principles of OOP
#### Abstraction

#### Encapsulation

#### Inheritance

#### Polymorphism

1. **Abstraction:**  This is one of the most important concepts of OOPs. It is basically the act of ignoring or hiding the unnecessary detail that doesn't matter from the end user, this allows us to get an overview perspective of the attributes we're implementing instead of messing with details that don't really matter to our implementation.

Abstract

example analogy: let's examine a Phone. We interact with our phones every day, but we only have access only to features like the power button, volume button, and screen, while the properties like how the phone vibrates or how the temperature or charging level is implemented are abstracted away from us. That's possible due to abstraction.

2. **Encapsulation:** Keeping properties and methods private inside the class, so they are not accessible from outside the class. Some methods can be exposed as a public interface(API).

3. **Inheritance:** This is a process whereby a parent class properties and methods are made available for the child class to inherit from. With inheritance, we can reuse common logic that is common among different objects.


4. **Polymorphism** A child class can overwrite a method that it inherited from a parent class.














 

