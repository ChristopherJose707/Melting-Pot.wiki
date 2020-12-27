## Overview
Melting Pot is a social media web app with a backend built on MongoDB to save user auth, posts, comments, and other data. The data will be collected using user input. 

* Backend
  *  MongoDB/Express
  *  NodeJs
* Frontend
  *  React-Redux

## Backend: MongoDB/Express/NodeJs
The data will be stored in a document data structure. Some information may be embedded or referenced based on future design decisions.
  *  Technical challenges
    *  Connecting MongoDB and AWS for uploading images
    *  Connecting to Zoom API for creating events

## Frontend: React-Redux
The data will be visualized in a web application using react-redux with css3. The visualization will take the form of grid of recipes with name and short description underneath. Each grid will contain various information such as comments and number of shares. It will also provide search engine for users to look up recipe by category and keywords.
  * Technical challenges
    * Retrieving data using Axios request to MongodDB and displaying/styling the data
    * Effective search engine 