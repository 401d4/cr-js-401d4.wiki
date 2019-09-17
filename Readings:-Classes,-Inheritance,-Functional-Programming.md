### 9/17/2019
### Reading materials:
* [inheritance](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)
* [ydkjs - objects](https://github.com/getify/You-Dont-Know-JS/tree/master/this%20%26%20object%20prototypes)
* [eloquent js - functional programming](https://eloquentjavascript.net/1st_edition/chapter6.html)
* [functional programming in js - fcc](https://www.freecodecamp.org/news/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276/)
***
### Inheritance
Inheritance in most class-based object-oriented languages is a mechanism in which one object acquires all the properties and behaviors of another object.

#### Two Types:
1. Classical Inheritance (non-javascript)
2. Prototypal Inheritance (Behavior delegation pattern)
*  Each object has a private property which holds a link to another object called its prototype.
*  That prototype object has a prototype of its own, and so on until an object is reached with null as its prototype.
  ![](https://miro.medium.com/max/1024/1*wgVmoipm1IhKMDluvwuW4Q.png)