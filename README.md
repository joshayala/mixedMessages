# Auto MadLib Generator

## Description
The purpose of this project is to build a message generator program that will randomly assign at least 3 different components each time the program is run. The Auto MadLib Generator program creates a silly statement about random humans or animals doing random things at random places for random periods of time. The project was developed for the Mixed Messages Project, which is part of the Full-Stack Engineer Career Path in Codecademy.

## Project Goals
+ To Build a message generator program using JavaScript
+ Use Git Version Control
+ Use the Command Line
+ Develop locally on a computer

## Technologies
+ JavaScript
+ Node.js

## How to use
To run this program, you'll need [Node.js](https://nodejs.org/) installed.
1. Clone the repository
2. Using the Command Line/Terminal, navigate into the project's directory
3. Run the program with Node
```
$ git clone https://github.com/joshayala/mixedMessages.git
$ cd mixedMessages
$ node main.js
```
The program's output will be returned in the Command Line/Terminal.

## Status
The goals for the assignment have been completed as of February 1, 2024, however additional components for this project are in the process of consideration.

## What I'd Do Differently Now
*Looking back in December 2026. The code is intentionally left as I wrote it in February 2024 so it shows where I started.*

+ **Declare the loop variable.** `for (thing in madLibMaterial)` creates an accidental global. It only runs because the file isn't in strict mode; as an ES module it would throw a `ReferenceError`. Today I'd write `Object.values(madLibMaterial).map(randomString)`.
+ **Make sentence order explicit.** The sentence structure depends on the order the object's keys were written in. A template such as `` `${subject} ${desire} ${action} ${place} ${duration}` `` makes the intent obvious.
+ **Keep spacing out of the data.** Every word has a trailing space baked in (`'walrus '`), which makes the lists easy to break when editing. I'd store clean words and `join(' ')` them.
+ **Separate generating from printing.** `autoMadlib()` builds the message and `console.log`s it in one step, so it can't be reused or tested. I'd return the string, export the function, and add a small test with Node's built-in `node:test`, passing in a predictable random function.
+ **Consistent naming and proofreading.** The keys mix singular, plural, and spelling (`Subjects`, `Action`, `Durration`), and the word lists have typos (`mailmain`, `playpin`, `racoon`).
+ **Add a `package.json`** with a `start` script so the project runs with `npm start`.

## License
This Project has an MIT License.