# Logical View

## High-level design (Architecture)

FoxconnTest was designed and developed using the Model-View-Controller (MVC) principle, which means that the application consists of three different parts that interact with each other to produce the outcome.

![Figure 1 Application Architecture](https://lh3.googleusercontent.com/g9G1yZhHrfF67YG3NLMzwrO8hm2uAm2A6C6ExYk62TyktVgm5c4LaMyOZglcvSJyg90ZqYJGXX8-v9-gWSjGC6GSJfWM0QYsXIm_7P0jEZJjseFEuSOB8rP2audPlmzwhZVJTHSaiVrQKo_a1I3ARkMkQE_w9yZ0xOitiLYrefK0WsDbRFLdmflc5bZPIUrxiESO2Z590KHyJ2zy3fhTkvxwIczg4bCBPcI9E-ByhV43ZxHyEg5MCcZUI5L4O79ESsg-vjGlDUC8H5laPsonEbju9fv9RQVSU0ltzlu49dAvmlSenzHrgMi-MuGX11bel__sHMjbLWWFF25_2BcH3PptgxNmWZ25yZ6nLtOWOyH5iU1iHKZAzTR9hJd-lmIct-il66h5mHXKHkXXFsOjp8rn6jLmi7f5U0_YTE1X5f5dc0g_3JNoJr4iskpjRlh6kXSve8jPVlx-7j-3ouEqE9kcLvibcEvykqW8g-WBb3j5d3HcyvSWLfsrcKhfSnA9ncMvAbb37IeKsSqtQ_w1jE6QKEDSYsqzrUPIMSDvNFEir92NN9bH0-uvMYzbSUMZ8pntKKuew7FatapuBO2b2mmwp45tZdHcfE7slE_Dmke3__KIHqHneKTo=w516-h950-no)

As we can see, at the lowest level of the application, there is the SQLite database file, which is called "FoxconnTest.db" and contains all the data needed for the application in a table called "Employees". The data by themselves though, would be pretty much useless if there was not an application model designed to be able to manipulate and organize those data into Employee programming objects. The application's Model component is the one that is assigned to convert the SQL data into a database programming context that is understandable by the application. At the next level, there is an ambiguous interaction between the Model Component and the Controller Component. The Controller Component is responsible to send commands to the Model and update its' state (edit or delete an object). Finally, the View Component that is attached to and handled by the controller, is responsible for the visual representation of the data through the continuous update of the Model's state through the Controller.

## Detailed Class Design (UML Diagram)

![UML Diagram](https://photos.app.goo.gl/uKXrh95KqREB2E1g2)