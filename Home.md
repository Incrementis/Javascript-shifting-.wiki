# Welcome to the Javascript-shifting- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

***

Javascript`s array contain the [_**shift**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) method.

The method _**shift**_ erases the first element in an array and shifts the remaining elements to left, as the following example should show:

```javascript
var anArray = [1,2,3];

console.log(anArray);       //Outputs [1,2,3]
console.log(anArray[0]);    //Outputs 1
console.log(anArray[1]);    //Outputs 2
console.log(anArray[2]);    //Outputs 3
console.log(anArray.length);//Outputs 3

//Shifting to left means that the remaining elements 
//are new indicated from left to right
anArray.shift();

//Value 2 has now the index 0!
console.log(anArray);       //Outputs [2,3]
console.log(anArray[0]);    //Outputs 2
console.log(anArray[1]);    //Outputs 3
console.log(anArray.length);//Outputs 2

```

## Content
The user interaction part, after pressing the button "_START & RESET_", could look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-shifting-/blob/master/wiki_images/Figure1.png)



STILL IN WORK!