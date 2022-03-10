
# Simple TS Boiler Plate


### How it Started.
I got a sudden shower thought and decided to build my own backend boilerplate for my own personal projects.

https://github.com/raiden808/express-objection-knex-boilerplate


### Notable Packages
* Objection (ORM)
* TypeScript (Who doesn't love TS?)
* Express JS

### Why Choose those Packages?

**Objection** - You get all the benefits of an SQL query builder but also a powerful set of tools for working with relations, transactions, CRUD functions and data modeling.

Objection is built on top of Knex.js which is an SQL query builder library.

**TypeScript** - I wanted to make my codes more predictable, with the help of it, everything stays the way it was initially defined.

**Express** - Personally I find it simple to use this framework, it has been around for quite some time now and has many resources available.

### The Folder Structure

An attempt to follow the Model Viewer Controller model folder template.

Functions, Routes, Service and Controllers are isolated for a non cluttered files system.
<img style="float: right;" src="https://user-images.githubusercontent.com/19511252/157653382-4e904a89-d3c6-4dd0-89b2-994860c9ed50.png">




### A Quick Rundown on some Basic Features

I'm trying to do a simple Todo List app, just to test out my boilerplate.

### Controller
Just simple "add" function for my todo list. This is where the validation happens.
![909b4cc3908436be5845b585](https://user-images.githubusercontent.com/19511252/157653904-064eae6f-1de1-4367-a316-3d95b7c87938.png)



### Service
logic should always happen inside here, not in the controller file.

I'm using Transactions whenever I do Add or Update function. In order to rollback whenever there's an error.
![880543fabbd38df4d260b9e6](https://user-images.githubusercontent.com/19511252/157654433-deeb5df4-1795-45cc-9b56-8e51a2a9f3b2.png)


### That's it folks <3 <3 <3 
