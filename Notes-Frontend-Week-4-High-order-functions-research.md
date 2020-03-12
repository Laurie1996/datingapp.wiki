# A higher order function 

A higher order function is a function that takes a function as an argument, or returns a function . Higher order function is in contrast to first order functions, which don't take a function as an argument or return a function as output

 A Higher-Order function is a function that receives a function as an argument or returns the function as output.

## Example 1#

Let’s say we have an array of numbers and we want to create a new array which contains double of each value of the first array. Let’s see how we can solve the problem with and without Higher-Order Function.

### Without Higher-order function

const arr1 = [1, 2, 3];  
const arr2 = [];  

for(let i = 0; i < arr1.length; i++) {  
  arr2.push(arr1[i] * 2);  
}// prints [ 2, 4, 6 ]  
console.log(arr2);  

### With Higher-order function map

const arr1 = [1, 2, 3];const arr2 = arr1.map(function(item) {  
  return item * 2;  
});console.log(arr2);  


## Example 2#

Let’s say we have an array containing the birth year of different persons and we want to create an array that contains their ages. For example:  

###  Without Higher-order function

const birthYear = [1975, 1997, 2002, 1995, 1985];  
const ages = [];for(let i = 0; i < birthYear.length; i++) {  
  let age = 2018 - birthYear[i];  
  ages.push(age);  
}// prints [ 43, 21, 16, 23, 33 ]  
console.log(ages);    

### With Higher-order function map

const birthYear = [1975, 1997, 2002, 1995, 1985];  
const ages = birthYear.map(year => 2018 - year);  
// prints [ 43, 21, 16, 23, 33 ]  
console.log(ages);  