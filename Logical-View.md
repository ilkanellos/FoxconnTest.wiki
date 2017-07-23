# Logical View

## High-level design (Architecture)

FoxconnTest was designed and developed using the Model-View-Controller (MVC) principle, which means that the application consists of three different parts that interact with each other to produce the outcome.
![Figure 1 Application Architecture](https://lh3.googleusercontent.com/J2vk_QZEl2II-351p4223-vfL_gskrOSXVT9g_s9476YYFLVbdHloGPCTl0mdpREwyEzkTwAHj5n3N8HxUqWCA1e36p4PEZY2awCJ-lVGPDBAcaKCCofG3kVh4U6ttMP3rmmXo1rPsNEMSoCFVgjdhl3t1OOLRCjvlgtceXwEiddnzv7T5Xvmnpkqq-dxhTOumhjCbNMUsWSBhcXGHJ1XpIu7Ni_5l8JDEwIP0JZUArpLbuZv4bU9EfILsfoL9SsDBl88OY2RM936GQUffI6IXkpB3-HGNYfvAMD_ik05w1QsbkKruRA12Hr4f1LiLI3XC07wcnaMs-S7kam9uI5grATYmFS-5PGWF6tSGH_CWuTpNF0lKcObdtxsvAMACZ2S46QZLM4WCoC70A_mT5r0Zulrp5v43f5U56PXXPPDRu3tqNeQWbO52jXAr8kGHuvbrHhpJE0Gkh5D4ZtvkMoxIOP54aV91_CMwSD6EWjg1hJludOM3hJjpxzCx9OoHT5-OnsWfGf_xcP3VCEKfAaedJ_xaiTMT0SdnXcnWD2oBRkksVNV4vC3Rr-lO5tLu8k4u4Xe8AsFVWSGurUPgUMNMyqjOMTSW2hmBkJoH0TKgZ3gW0PNVLWx_4=w577-h417-no)

As we can see, at the lowest level of the application, there is the SQLite database file, which is called "FoxconnTest.db" and contains all the data needed for the application in a table called "Employees". The data by themselves though, would be pretty much useless if there was not an application model designed to be able to manipulate and organize those data into Employee programming objects. The application's Model component is the one that is assigned to convert the SQL data into a database programming context that is understandable by the application. At the next level, there is an ambiguous interaction between the Model Component and the Controller Component. The Controller Component is responsible to send commands to the Model and update its' state (edit or delete an object). Finally, the View Component that is attached to and handled by the controller, is responsible for the visual representation of the data through the continuous update of the Model's state through the Controller.

## Detailed Class Design (UML Diagram)

![UML Diagram](https://lh4.googleusercontent.com/K7TNn8c2qzq7VvplrBIIDrO67VsJQPd0OBoYhJuFeayacHCxRZak0Z6PhUPrRcWEMCj88z6ff0y5l9Y=w1920-h950-rw)