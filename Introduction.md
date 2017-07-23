# Foxconn .Net Core Technical test
## Architecture and Design Document

# Introduction

This document describes the architecture and design of a .Net Core Web application named "FoxconnTest" which was designed and implemented as part of the technical test for the position of Backend developer.
FoxconnTest is a web application that allows the full management of an embedded Sqlite database which contains data about the employees. The user can list and edit all existing records, ask for a more detailed view of a specific individual and delete a certain record if he wishes to. 
The purpose of this document is to describe the major architecture and design principles that were followed to reach the end-product. Since it is a rather small and straightforward project, the application's code will be reviewed by the following perspectives:

1. Logical View, which contains the relationships between components and their interactions, along with a class UML diagram.
2. System specifications and requirements to host the application.
3. Short manual on how to setup and use the application
4. Technology that was used for the development of the application.