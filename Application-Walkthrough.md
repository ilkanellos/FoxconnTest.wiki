# Application walkthrough

## Introduction

As was previously stated, the application's purpose is pretty much straightforward and simple. Its' job is to list or manipulate the data of the Employees model as they are served by the SQLite "Foxconntest.db" file. On this chapter, I will go through to present the application's views and later on, explain the http routes that can be followed to use the application's modules.


## Views

### Index

The first view that the user faces when running the application is the "Index" view, where by default all the SQLite database's entries are listed in the form of an html table. From here, the user can select the page's links to navigate to the rest of the application's functionalities. 

![Index view](http://i.imgur.com/ZLNtfcA.png)


### Create new entry

The "Create" view can be accessed by the "Create New" link found in the upper left corner of the Index page. This view is used to create a new Employee record that will be added to the "FoxconnTest.db" database. All the user has to do is fill in the forms containing the Employee's information and click the "Create" button.

![Creation of a new Employee record](http://i.imgur.com/aoYr0EK.png)

If everything works correctly, our new Employee should now show up in the list of the Index view.

![Our user was created successfully](http://i.imgur.com/3TV9euJ.png)

### Details View

The "Details View" as the word suggests, focuses on the data of the selected Employee and shows them in a new browser window. For convenience reasons, an "Edit" link was added in the details page, so that the shown data can be manipulated directly without having to go back to the index view.

![The details view of the newly created Employee](http://i.imgur.com/w665eDX.png)

### Edit View

The "Edit View" is the place where the application's user can edit the data of a selected object and commit the changes by clicking the "Save button". 

![Edit View ](http://i.imgur.com/tCRG8Yu.png)

For example, if I edit the email address to "somethingelse@test.com" and save it, the new data will be shown in the index view.

![Edited Employee's data](http://i.imgur.com/EKE8NUm.png)


### Delete View

In case the user wants to delete a certain record, it is possible to do so, through the Delete View. The object is selected based on its' "employee_id" attribute and after receiving the user's confirmation (click of delete button), the selected record is erased from the database.

![Delete view, confirmation prompt](http://i.imgur.com/g4gP7W7.png) 

After the user clicks "Delete" the record should no more show on our index list.

![Deleted succesfully](http://i.imgur.com/ZLNtfcA.png)


## Possible HTTP routes

Apart from the GUI provided by the application, all functionality can be achieved through the browser's http routes too. Here I will list all the possible http routes and their function. To make the example easier I will use the IP 192.168.1.8:8092 as the server (and the port) we want to connect to.


![FoxconnTest Http routes](http://i.imgur.com/H2Gkpai.jpg)
