# System requirements and specifications

## Generic information

The .Net Core platform was designed to provide cross-platform solutions. Therefore, FoxconnTest can be used on any operating system with the right configuration. Currently, the solution has been deployed and tested on Windows 8.1 Pro (x64) and Windows Server 2012 R2 (x64) with total success. The solution provided in this Git can either be further developed or executed on Visual Studio 2017, or it can be deployed on a Web Server to act as web application. The SQLite database file is located on the root folder of the project, so that it can constantly be updated through the users' interaction with the program.

### Windows 8.1 Pro (x64) system requirements

* Visual studio 2017 with .Net Core support (developed and tested on Community Edition)
* .Net Core runtime framework
* Web browser for the application to run (tested on Windows Internet Explorer and Google Chrome)
* SQLite DB Browser to have a more direct access to the editing of the "FoxconnTest.db" data (optional)

### Windows Server 2012 R2 system requirements

* IIS Web Server role enabled with all options enabled (Web Server, FTP Server, Management Tools)
* Application Server role enabled with .Net Framework support, COM+ Network Access and Web Server (IIS) support.
* Windows Deployment Services installed (optional)
* .Net Core runtime environment downloaded and installed (can be downloaded from the official Microsoft website), otherwise the hosted application will throw an "http 500.19 error" on startup.
* Microsoft Web Platform Installer 5.0 is strongly recommended for the IIS server configuration.
* **Make sure the Web Management Service (WMSVC) is up and running on the IIS server**
