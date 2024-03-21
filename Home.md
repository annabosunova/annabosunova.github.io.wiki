Welcome to the annabosunova.github.io wiki!  
Week 1.     
       - Learned about front-end and back-end web development and ideas.  
       - Learned about variety of web development tools and text editors.  
       - Set up the web development environment (in Visual Studio Code).  
       - Created a GitHub repository for a version control of the code.  

Week 2.  
       - Learned about html document structure, attributes and elements.  
       - Created personal webpage by utilizing the new knowledge of html.  

Week 3. 
       - Learned about CSS, syntax and rules. 
CSS can reference different HTML elements by: Tags, ID reference and a class reference.  
Colors use RGB values.  
Size use pixels, em (size of the font multiplied by a specified number em) or a percentage.  
Text can be aligned right,  left or center.  
Floats can be right or left.  
Vertical alignment must be top, middle or bottom.  
Fonts can be any specific font or family, fonts can be downloaded.  
Important to consider fixed layout or fluid layout for styling elements.  

There are three ways to apply CSS to HTML elements:  
Inline CSS: Used for single HTML element.  
Example: <p style="color:red;"> some text </p>. 
Internal CSS:  
External CSS:    

Week 4.  
       - Learned about Flexbox. 
display:flex; - creates two invisible axis main axis and cross axis,  
now items will be positioned on the main axis.  
By default main axis is set to be horizontal. 
To change that we can do the following:  
flex-direction: column; and now our items will be positioned vertical.  
flex-direction: row;  will make main axis horizontal again, but we don't have to specify that because its default.  
justify-content aligns items on the main axis:  
examples:  
justify-content: flex-start; aligns items in the beginning of the main axis. 
justify-content: flex-end; aligns items in the end of the main axis.  
justify-content: center; aligns items in middle of the main axis. 
justify-content: space-between; evenly distribute items along the main axis. 
justify-content: space-around; similar to space-between but now the edges also have space around.  
justify-content: space-evenly; evenly distributes space between all the items.  
  
To align items along the cross axis, align-items property is used.  
align-items: flex-start;
align-items: flex-end;
align-items: center;
align-items: baseline; aligns each item's baseline text. 
  
To allow items to go to the next line if they don't have enough space,  
flex-wrap: wrap; property is used. it is set to nowrap property by default.  
  
When flex-wrap property is set to wrap, we can align items along the cross-axis. 
align-content is used for this:  
align-content: flex-start; and etc.  
to create a gap between wrapped elements,  
property gap is used,  
for example: gap: 1em;  

CSS Unit Descriptions:  
px (Pixels): A single dot on a screen. Absolute unit.  
% (Percentage): Represents a percentage of the parent element's size.  
em (Relative to the font-size of the element): The font-size of the current element.  
rem (Relative to the font-size of the root element): The font-size of the root element (html).  
vw (Viewport width): Represents 1% of the viewport's width.  
vh (Viewport height): Represents 1% of the viewport's height.  
ch (Width of the "0" (zero) character in the element's font): The width of the "0" character in the element's font.  
ex (Height of the "x" character in the element's font): The height of the "x" character in the element's font.  
pt (Points, 1/72 of an inch): Commonly used in print media, equals 1/72 of an inch.  
cm (Centimeters): A metric unit of length equal to one hundredth of a meter.  
mm (Millimeters): A metric unit of length equal to one thousandth of a meter.  
in (Inches): A unit of length equal to 1/12 of a foot and 1/36 of a yard.  
fr (Fractional unit): Represents a fraction of the available space in the grid container.  

clamp(min, preferred, max) used to specify a value within the range. 

Week 5
What is a DOM, DOM manipulation. 

DOM - Document Object Model. 
It is a JavaScript object that represents the page you see in the web browser and provides you with an API to interact with it.  
When HTML document is loaded web browser constructs the DOM and represent is as a tree structure. 
JavaScript can access the DOM to dynamically change its structure, content and style. 
 
To access the elements of html document we can do the following:  
document.getElementById("ID"); (document is an object)
document.getElementByClass("className");  

To change some of the elements of the object we can do the following:  
document.element = "new-value"; to assign a new value
document.element.style.color = "color"; - to change the style of the element

Examples:  

const body = document.body // assign dom element (html element to a variable body which can be used to select or add objects)
append - adds elements(nodes) to the specified element, can add multiple elements
appendChild - does the same thing but cannot add strings because it is not a node. Can only append one thing at a time.
use example: body.append(“Hello World”)

To create a DOM/HTML element:
document.createElement(‘element’)
Example:
document.createElement(‘div’)

To be able to manipulate with the created element we declare a variable and assign the above example to it:
const div = document.createElement(‘div’)

Then we have to add the created element to the HTML page:
body.append(div) - this will add div to the body of our html page
or
body.appendChild(div)

To add text to the html element:
html-element.innerText = “Add Text” - Prints text with all the styling applied 
or
html-element.textContent = “Add Text” - Prints text as it is
The difference noticeable when you are trying to access them via console.log 

example:
div.innerText = “Hello World”

To remove element from the html page we can use:
remove() can be used directly by specifying the element, e.q.
const element = document.querySelector(“#id_of_the_element)
element.remove()

removeChild() cannot be used directly by calling the element you want to delete
e.q. 
const div = document.querySelector(“div”)
const element = document.querySelector(“#element”) - element referenced by id

div.removeChild(element)
or
div.remove(element) - but it is easier to directly access the element and remove it

In HTML, besides the commonly used input types like text, checkbox, radio, and submit, there are several other input types available for various purposes. Here's a list of some of the commonly used ones:

1. button: Creates a clickable button, but does not submit the form data.

2. color: Provides a color picker interface for selecting a color.

3. date: Allows the user to select a date from a calendar interface.

4. datetime-local: Allows the user to select both a date and a time, without time zone information.

5. email: Validates that the entered text is in the form of an email address.

6. file: Displays a file input field, allowing users to upload files from their device.

7. hidden: Hides the input from the user interface, but its value can still be submitted with the form data.

8. image: Similar to the submit button, but it submits the form and includes the coordinates of where the user clicked on the image as form data.

9. month: Allows the user to select a month and year from a dropdown menu.

10. number: Restricts input to numeric values, with optional min and max attributes to define a range.

11. password: Hides the entered text, commonly used for password inputs.

12. range: Allows users to select a numeric value from within a specified range.

13. reset: Resets the form to its initial state when clicked, clearing entered data.

14. search: Represents a text field for entering search strings.

15. tel: Validates that the entered text is in the form of a telephone number.

16. time: Allows the user to select a time (hours, minutes, and optionally seconds).

17. url: Validates that the entered text is in the form of a URL.

18. week: Allows the user to select a week and year from a dropdown menu.

Week 6
State - the values of all variables your app is working with at any given point
React is open source
To create new react app:
nam init react-app firstapp 
cd firstapp
npm start - will open new window in the browser with the address bar pointing to localhost:3000 with the react app
Does not use inheritance, use composition instead
Flexible, great for customisation, complex UIs, great for code reusability
Entire website in react is a collection of components.
SPA - a technology that loads a single web page and performs updates to the DOM on this single web page based on user interaction with this webpage.
React allows developers to build SPAs.

Components 
are reusable, used multiple times and easily inserted anywhere where needed
can exist within the same space independently from each other
many developers can work on the same project without interfering with the code of other developers components
high performance rendering
React uses virtual DOM to update browser DOM only when needed.
React app must have at least one component - Root component.
Root component may include header, sidebar, main

React is scripted using special syntax - JSX (JavaScript XML). It is known as syntax extension to JavaScript.  
All react components names that use JSX syntax must start with the capital letter i.e “Heading.js”.
React treats lowercase components as regular html elements.
For react code to be understood by a browser we need to transpile JSX code to plain JavaScript 

React structure:
node_modules
public: contains all visible elements on the page
src: all essential files to run react application
	index.js - the most important file in the src folder - imports everything that this react app needs to function 
	app.js - render the root components of the app

	app.css - contains the styles for the app.js component
	index.css - contains the styles for the entire app
App.test.js - 
setupTest.js - Files related to the App performance and testing
reportWebVitals.js -  

	logo.svg - displayed on the start page of the default app

Component - small piece of functionality 
Module - series of components

import ComponentName from ‘./ComponentName.js’- imports components 
export -exports component

props - special react object that works in a similar way to a JavaScript object and its property can be accessed by ‘.’ notation.
Allow to pass data between components 
Sends data from root component to a child(s) components not vice versa.
Example Usage:

Index.js
import React from ‘react’;
import ReactDom from ‘react-dom/client’;
import App from ‘./App.js’;

ReactDOM.createRoot(
	document.querySelector(‘#root’)
).render(<App title = “Welcome” />)


App.js
import React from ‘react’;
export function App(props) {
	return (
		<h1>{props.title}</h1>
	);
);



Pure function - is the function that will always return the same output for the same argument values that are passed in.
When declaring a component using props it must never modify its own props.  
 Developers use props when they want the app data to be dynamic.   

Week 10. 
Node.js is the sever side component of JavaScript, a runtime environment. Allows to write JavaScript on a server.   
Using Node.js can improve application performance. Node is commonly used to build back end services also called APIs.  
Node does not have window object.  
It does have global object.  
In node every file is a module. Variables and functions defined in that module are scoped to that module.They are not available outside of that module. 
Express.js is a framework that helps build Node.js applications.  
Express.js simplifies application development on Node.js. 
In Node.js modules are files containing related, encapsulated JavaScript code that serves a single purpose.  
Can be a single file or a folder containing files.  
Reusable.  
import() and require() statements are used to call a module or a package into an external application.  
The require() statement can be called from anywhere in the app code, is bund dynamically and is synchronous.  
The import() can only be called at the beginning of a file, is bound statically, and is asynchronous.  
V8 - is the most famous JavaScript engine.  
NPM - Node Package Manager. 
A callback function is a function that is passed as an argument to another function, to be executed later once the asynchronous operation is completed or some condition is met. Callback functions are a fundamental concept in asynchronous programming in JavaScript, particularly in Node.js where much of the I/O operations are non-blocking and asynchronous.  





