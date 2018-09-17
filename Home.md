## Welcome to the Atom wiki!

This is is a web based application allowing lecturers to view students in their classes, view their respective marks and run a prediction algorithm to tell whether the student is at risk of failure so that systems can be put in place to prevent said student from failing. 

## Architecture description

This application will follow a client-server model. The server will hold the actual website and the code that links to the machine learning algorithm and the plotting tools. When the user opens the website they will be greeted by a login screen resembling the Wits Sakai system. They will need to put in their username and password (should be linked to the Wits system so as to allow lecturers to use their Sakai login details). Once successfully logged in, they will be redirected to the dashboard. 

Here they will be able to select from 5 tabs on the left side menu: Dashboard, User Profile, Grade Book, Statistics and Settings. On the dashboard page the user will see a block showing information about the currently selected student, then another block with their marks, then another block to allow the user to select a new student. Underneath all this will be a graph plotting the prediction for the current student. 

In the User profile the user will see more information regarding the student under consideration. In the Grade Book the user will be able to see the marks of students within a particular class. Under the Statistics tab the user will see graphical representations of the classes marks that they select etc. They will be able to change the settings for the app under the Settings tab.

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

### User profile
(going to be changed to be a direct link from the dashboard student info block)
 This page is designed in a block view format

this page contains more details on the student

### grade book

marks of students displayed in a spread sheet format

### Statistics

Visual representation of the class data(ie Pie charts, etc.)

  