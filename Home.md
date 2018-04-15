# Welcome to the Javascript-shifting- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-variadic-functions-and-arguments-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-slicing-/wiki)
***

Javascript`s array contains the [_**shift**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) method.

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
The user interaction part, after pressing the button "_START & RESET_", could look like the content as seen below by starting "**index.html**" in a web browser. The content is a marginal and unimproved [tic tac toe](https://en.wikipedia.org/wiki/Tic-tac-toe) game.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-shifting-/blob/master/wiki_images/Figure1.png)

* Between "Bar" and the button "_START & RESET_" there is a row of circles and stars. They symbolize the players and the systems turn. The order is from left to right.
* The circles are for the player.
* The stars are for the system.

* The player has to click an empty field beneath "_Board_" to occupy it. 
* The systems AI should only be able to understand that a field is empty and places randomly a star on such.
* 🅱️ utton "_START & RESET_" resets the current game and/or starts a new game.
* 🅱️ utton "_SHIFT_" uses the _**shift**_ method to erase the players current turn and thus commences the systems turn.

The colored areas are partly for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files (folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.