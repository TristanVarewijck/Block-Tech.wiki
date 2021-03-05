## what is JavaScript closures? 
_"Closures in JavaScript is a feature where an inner function has acces to outer functions variables"_

**So closures can acces three different scope chains:** 

1. Has acces to its own scope, the variable defined within its curly braces {} 
2. Has acces to the variables of the outer functions. 
3. Has acces to the global variables.

Code example: 

```
let a = 20; 

function myFunction(){ 
let b = 10; 

function mySecondFunction(){
let c = a + b
return c 
}

return mySecondFunction()
} 

let sum = myFunction() 
console.log(sum) // 30 
```

The second function has acces to the function where its in and has a global acces thats why this work so well together. and this possible with the JavaScript feature Closure.

## Note 
return holds a value that you can use later when you want to save or reuse a function that uses return. 

## Resource
- [JavaScript Closure | JavaScript Closure Explained | JavaScript Tutorial For Beginners | Simplilearn](https://www.youtube.com/watch?v=O6GS_mjlpz0)
- [return](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/return)
- [A simple guide to help you understand closures in JavaScript](https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4)