# Overview

The front-end technologies used in this project were chosen so as to deliver a responsive, lightweight, and expandable single page web application. Each section below provides more information on each technology used, and contains both a general description of what the particular technology does as well as how it was used in the development of the Fair Breeze Career Fair Facilitator. The architecture section contains diagrams to assist in visualizing how they all work together.

# Technologies

## Angular
Angular is a front-end framework based on TypeScript. It facilitates the management of projects through the use of components, modules, and services. The components generally are comprised of a HTML file, a CSS file, and a TypeScript file. The utility of the components lies in the fact that they encapsulate related files, making it easy to connect HTML files to their respective stylesheets and scripts.

## JavaScript/TypeScript
JavaScript and TypeScript are scripting languages with object-oriented capabilities. The latter is the base scripting language used by Angular, and allows the implementation of JavaScript functionality with the added feature of type-checking.

## NPM
The Node Package Manager (NPM) is a package manager for JavaScript. It allows for simple connection to an online database of packages that can be installed with ease using the NPM command line interface (CLI).

## HTML5
The ubiquity of HTML made it an obvious choice for the markup language for the front end of Fair Breeze, and serves as the skeleton of each page available for the client to view.

## CSS3
For styling, we used CSS as it interacts well with elements of the document object model (DOM). Abstracting away the process of styling webpages, it allows a cleaner HTML document by allowing styles to be applied externally rather than in the HTML tags themselves.

## Bootstrap
Bootstrap is another web-based front-end framework that provides an extensive resource for HTML and CSS style templates. Common types of forms, content containers, and buttons make it an invaluable resource for any client application.

# Architecture

## Student Activity Diagram
The following diagram represents the different activities a student user can take as they navigate through Fair Breeze's website. The key is as follows:
* Rectangles -- Pages
* Ovals -- Buttons
* Diamonds -- Tabs within pages

![Imgur](https://i.imgur.com/QvMHnZl.png)

## Company Activity Diagram
The following diagram represents the different activities a company user can take as they navigate through Fair Breeze's website. The key is the same as above, but we reiterate it here for convenience:
* Rectangles -- Pages
* Ovals -- Buttons
* Diamonds -- Tabs within pages

![Imgur](https://i.imgur.com/Pxb2X6t.png)