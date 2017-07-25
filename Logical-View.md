# Logical View

## High-level design (Architecture)

FoxconnTest was designed and developed using the Model-View-Controller (MVC) principle, which means that the application consists of three different parts that interact with each other to produce the outcome.

![Figure 1 Application Architecture](https://photos.app.goo.gl/2t9ZDq7EcYHS3xTv1)

As we can see, at the lowest level of the application, there is the SQLite database file, which is called "FoxconnTest.db" and contains all the data needed for the application in a table called "Employees". The data by themselves though, would be pretty much useless if there was not an application model designed to be able to manipulate and organize those data into Employee programming objects. The application's Model component is the one that is assigned to convert the SQL data into a database programming context that is understandable by the application. At the next level, there is an ambiguous interaction between the Model Component and the Controller Component. The Controller Component is responsible to send commands to the Model and update its' state (edit or delete an object). Finally, the View Component that is attached to and handled by the controller, is responsible for the visual representation of the data through the continuous update of the Model's state through the Controller.

## Detailed Class Design (UML Diagram)

![UML Diagram](https://photos.app.goo.gl/uKXrh95KqREB2E1g2)