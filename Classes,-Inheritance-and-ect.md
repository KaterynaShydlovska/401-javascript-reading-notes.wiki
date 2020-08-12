### Name 3 advantages to Test Driven Development 

1. Writing a test that fails because of code absence (red).
2. Writing a code after which test is passed (green).
3. Refactoring - checking the code structure and its improvement without changing its external behavior. The expected result of refactoring is obtaining a perfectly written code.

resource: https://www.codica.com/blog/test-driven-development-benefits/


### In what case would you need to use beforeEach() or afterEach() in a test suite?

It necessitates a lot of time and effort up front, which can make development feel slow to begin with. Focusing on the simplest design now and not thinking ahead can mean major refactoring requirements. It's difficult to write good tests that cover the essentials and avoid the superfluous.terEach() in a test suite?

```
module.exports = {

  before(browser) {

    // > this will get run only ONCE, before all the tests <

  },

  beforeEach(browser) {

    // > this will get run before every test case <
  }


  tags: ['your', 'tags', 'go', 'here'],

  'Test Case No.1': (browser) => {

     // > this test does something here <

  },

  'Test Case No.2': (browser) => {

     // > this test does something else here <

  },

  'Test Case No.3': (browser) => {

     // > this test does something else here <

  },

  afterEach(browser) {

    // > this will get run after every test case <

  },

  after(browser) {

    // > this will get run ONCE, after all tests have run <

  }

};
```

Lastly, quoting the DOCs:

The before and after will run before and after the execution of the test suite respectively (in our case, the test-file), while beforeEach and afterEach are ran before and after each test case (test step).

resource : stackowerflow

### What is one downside of Test Driven Development

It necessitates a lot of time and effort up front, which can make development feel slow to begin with. Focusing on the simplest design now and not thinking ahead can mean major refactoring requirements. It's difficult to write good tests that cover the essentials and avoid the superfluous.

### What’s the primary difference between ES6 Classes and Constructor/Prototype Classes?

A child of an ES6 class is another type definition which extends the parent with new properties and methods, which in turn can be instantiated at runtime. A child of a prototype is another object instance which delegates to the parent any properties that aren't implemented on the child.

### Name a use case for a static method


The static keyword defines a static method for a class. Static methods aren't called on instances of the class. Instead, they're called on the class itself. These are often utility functions, such as functions to create or clone objects.

### Write an example of a Higher Order function and describe the use case it solves

Higher-order functions allow us to abstract over actions, not just values. They come in several forms. For example, we can have functions that create new functions.


```
function greaterThan(n) {

  return m => m > n;

}

let greaterThan10 = greaterThan(10);

console.log(greaterThan10(11));

// → true

And we can have functions that change other functions.

function noisy(f) {

  return (...args) => {

    console.log("calling with", args);

    let result = f(...args);

    console.log("called with", args, ", returned", result);

    return result;

  };

}

noisy(Math.min)(3, 2, 1);

// → calling with [3, 2, 1]

// → called with [3, 2, 1] , returned 1
```

resource : https://eloquentjavascript.net/05_higher_order.html

**_functional programming_** - n computer science, functional programming is a programming paradigm where programs are constructed by applying and composing functions. ... When a pure function is called with some given arguments, it will always return the same result, and cannot be affected by any mutable state or other side effects.

**_pure function_** -  a pure function is a function that has the following properties: Its return value is the same for the same arguments (no variation with local static variables, non-local variables, mutable reference arguments or input streams from I/O devices).

**_higher-order function_ **- A higher-order function is a function that can take another function as an argument, or that returns a function as a result.

**_immutable state_ **- Immutable state is state that cannot be changed.

**_object_** - An object is a collection of properties, and a property is an association between a name (or key) and a value. ... In addition to objects that are predefined in the browser, you can define your own objects.

**_object-oriented programming (OOP)_** - Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects", which can contain data, in the form of fields (often known as attributes or properties), and code, in the form of procedures (often known as methods).

**_class_ **- class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods)

**_prototype_** - The prototype is an object that is associated with every functions and objects by default in JavaScript, where function's prototype property is accessible and modifiable and object's prototype property (aka attribute) is not visible. ... Every function includes prototype object by default.

**_super_ **- It is used to call the constructor of the parent class and to access the parent's properties and methods.

**_inheritance_ **- In the classical inheritance, methods from base class get copied into derived class. In JavaScript, inheritance is supported by using prototype object. 

**_constructor_ **- A constructor is a function that creates an instance of a class which is typically called an “object”. In JavaScript, a constructor gets called when you declare an object using the new keyword. The purpose of a constructor is to create an object and set values if there are any object properties present.

**_instance_ **- Instance method are methods which require an object of its class to be created before it can be called. To invoke a instance method, we have to create an Object of the class in within which it defined.

**_context_ **-Context in JavaScript is related to objects. It refers to the object within the function being executed. this refers to the object that the function is executing in. Example 1. this is determined by how a function is invoked.

**_this_ **- The this keyword refers to the current object in a method or constructor. The most common use of the this keyword is to eliminate the confusion between class attributes and parameters with the same name (because a class attribute is shadowed by a method or constructor parameter).

**_Test Driven Development (TDD)_** - Test-driven development (TDD) is a development technique where you must first write a test that fails before you write new functional code. TDD is being quickly adopted by agile software developers for development of application source code and is even being adopted by Agile DBAs for database development.

**_Jest_** - est is an open JavaScript testing library from Facebook. Its slogan is "Delightful JavaScript Testing".

**_Continuous Integration (CI)_** - Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect problems early.

**_unit test_** - Unit testing, a testing technique using which individual modules are tested to determine if there are any issues by the developer himself. It is concerned with functional correctness of the standalone modules. The main aim is to isolate each unit of the system to identify, analyze and fix the defects.