## Data Sets
Instead of putting a long string with data. JavaScript provides a data type specifically for storing sequences of values called a array. 

Example: <br> 
let groupMembers = ['John', 'Lisa', 'Juan', 'Bella']; 

A group of values in a array. We can call individual items in the array by doing this: 
> groupMembers[2] = 'Juan' 

An array works just like a normal string with indexes but what if we want the second letter in bella's name..?
> groupMembers[3][1] = 'e' 

## Properties
Properties can give additional value. 
let myName = 'Tristan'; 

> myName.length = 7; 

The .length property give your the numbers of caracthers in a string. 
Almost every value in Javascript can have properties the exceptions are **null** and **undefined**. 

But how can we acces a property? We can do this by the .dot notation for example .length or with the square brackets[].
Some properties only work with the dot notation or are just easier to write like that: .length is easier than ['length']; 

## Methods
Properties that contain value's are generally called methods / .length doesn't contain a value because it works only 1 way. This example will show you how a method works to manipulatie array's: 

let groupMembers = ['John', 'Lisa', 'Juan', 'Bella']; 
> groupMembers.push('Tristan'); 

> groupMembers <br>
 _['John', 'Lisa', 'Juan', 'Bella', 'Tristan']_

With the .push method i can add a value at the end of a array by giving this method a value: .push('Tristan'); 

## Objects

With objects we can give more value to a variable by grouping objects and saving them to a 'key'. With objects we can for example make profiles for a group of people with nested objects. By doing this we store more value or meaning to a variable. We can actually store multiple array's as well. 

Example: <br> 

> let france = {
president: 'Emmanuel Macron',  
population: 66990000,
capital: 'Paris',
famousCitys: ['Paris', 'Nice', 'Marseille', 'Bordeaux'],
countryCode: 33, 
};

By making this object we actually created a profile of France. but what i want to acces the value 'Bordeaux' in this object how can we do this? 

> france[famousCitys][3]; = 'Bordeaux' 

## Array Loops

## Strings and their Properties