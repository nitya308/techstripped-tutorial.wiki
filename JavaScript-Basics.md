## Functions in JavaScript

Here's an example of a function in JavaScript

```
function sayHello(word) {
  console.log("hello " + word); // prints an output to the console
}
```
The `function` keyword defines the function. The name of the function is `sayHello` and it takes `word` as a parameter.
`console.log()` in JS is like saying `print()` in other languages. It writes a line of output to the console.

This function is run like
```
sayHello("Kaylie")
```

Here's a different syntax for the same JS function. This is a syntax that we use a lot in React Native.

```
const sayHello2 = (word) => { 
  console.log("hello " + word);
}
```
This defines a function as a constant so you can pass it around and give it to objects or use its name! We'll see examples later. `sayHello2` is the name of this function, `word` is the parameter is takes and we call it like this:

```
sayHello2("Nitya")
```
[Here's a link](https://codepen.io/Nitya-3908/pen/zYeqJGN) where you can practice writing some functions! Click on `console' at the bottom of the website to see the output.

### Exercise!

In the same link, write a few additional basic functions _(in both syntaxes)_!

1. Write a function called `add5()`. Take in a number `num` as a parameter, add 5 to it and console.log it.
2.  Write a function called `sumNum()`. Take in two numbers `num1` and `num2`, add them and print them!

Here are some solutions you should look at when you're done!

## Objects in JS
EVERYTHING in JavaScript is an Object
Objects are basically dictionaries of key-value pairs called properties. A key value pair for example would be:
```
{ name: "Tim"}
```
name is the key and "Tim" is the value. 

Here are some examples of a JavaScript object.

```
var foo = {};  //empty object

var bar = {
  name: 'Anna', // notice how keys are in not quotes and values are in quote
  'state': 'nh',
  age: 23,
}
```
If we wanted to print the name we would say
```
console.log(bar.name)
```
OR
```
console.log(bar['name']).
```
**Play around with [this codepen](https://codepen.io/Nitya-3908/pen/XWOdxax)! Create some objects and print their properties.**

## Some special functions

There are some really cool special functions in JS that we use a lot.

The first is the **map** function. It's used on arrays. It loops over every element in the array and applies a function to it!

Here's an example:

```
fruits = ["apple", "banana", "cherry", "plum"]

fruits.map((fruit)=>{
  console.log("I ate a " + fruit)
})
```
This outputs
```
"I ate a apple"
"I ate a banana"
"I ate a cherry"
"I ate a plum"
```
Let's break this down. 

`fruits.map()` loops over every element in the array of fruits. Now we define what to do inside the brackets `()`

```
fruits.map((fruit)=> {
  // do something here
})
```
Here we are giving it the following internalfunction to execute. 
```
const functionWithNoName = (fruit) => {
  // do something here
}
```
Each time, this function is called with a different fruit as map loops over the array.

### Practice and more examples

[Here's](https://codepen.io/Nitya-3908/pen/rNPeqYZ) a link with some examples. Practice with this and make sure you're confortable looping over arrays.

This even works with arrays of objects! For example:
```
students = [
  {name: "Nitya", year: 5}, 
  {name: "Macy", year: 6}, 
  {name:"Ben", year: 12}]

students.map((student)=> {
  console.log(student.year)
})
```
This prints `5, 6, 12`

That's it for JavaScript basics and pretty much all you need to know to get started with React Native!

