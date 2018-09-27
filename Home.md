## Welcome to the Atom wiki!

This is is a web based application allowing lecturers to view students in their classes, view their respective marks and run a prediction algorithm to tell whether the student is at risk of failure so that systems can be put in place to prevent said student from failing. 

## Architecture description

![](https://github.com/1272371/Atom/blob/master/img/client-server.gif)

![](https://github.com/1272371/Atom/blob/master/img/client-server2.jpg)

This application will follow a client-server model. The server will hold the actual website and the code that links to the machine learning algorithm, the plotting tools and the database. When the user opens the website they will be greeted by a login screen resembling the Wits Sakai system. We will be using restful API to connect theweb browser to the server. They will need to put in their username and password (should be linked to the Wits system so as to allow lecturers to use their Sakai login details). Once successfully logged in, they will be redirected to the dashboard. 

![](https://github.com/1272371/Atom/blob/master/img/dashboard_snapshots/dashboard.png)

Here they will be able to select from 3 tabs on the left side menu: Dashboard, Grade Book, Statistics. On the dashboard page the user will see a block showing information about the currently selected student, then another block with their marks, then another block to allow the user to select a new student (Need to fix). Underneath all this will be a graph plotting the prediction for the current student. 

![](https://github.com/1272371/Atom/blob/master/img/dashboard_snapshots/grade_book.png)

In the Grade Book the user will be able to see the marks of students within a particular class. 

![](https://github.com/1272371/Atom/blob/master/img/dashboard_snapshots/stats.png)

On the Statistics page the user will see graphical representations of the classes marks that they select etc.

# Flow Diagram

![](https://github.com/1272371/Atom/blob/master/img/diagrams/General%20Flow%20Diagram.png)

# Activity Diagrams

![](https://github.com/1272371/Atom/blob/master/img/diagrams/Grade%20Book%20Activity%20Diagram.png)

# Design

 * There is only one type of user that will be using this application and thus there will be only one view

## Login

An attempt to mimic the look of the Sakai login

## Homepage

### Dashboard

This page is designed in a block view format
  
* A block with basic information of the student  
* A block with a student's latest marks
* A block with a class list
* A block with the predictor graph


### Grade book

Marks of students displayed in a spread sheet format

### Statistics

Visual representation of the class data(ie Pie charts, etc.)

  