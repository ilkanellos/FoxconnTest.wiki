# Installation Guide for Windows Server 2012 R2

## Getting the Web Server configurations ready

The general server roles and configurations were mentioned on the previous chapter. On this chapter the essential moves before the application's deployment will be discussed in order to set up the IIS server's environment correctly.

1. We run the Internet Information Services (IIS) Manager to get access to the web server's current state and configuration.

2. The first thing we want to do is to create a new "Application Pool" named ".NET Core" that does not have .Net CLR managed code.

![Setting up our application pool](http://i.imgur.com/BgAp2jH.png)

3. After our new application pool is configured, we go on to create a new empty web site on our server. We name it "FoxconnTest" and choose the newly created ".NET Core" as our application pool. After that we move on to configure the site's physical path, where our application will be published through Visual Studio and bind it to our server's IP address and desired port.

![Creating our new website](http://i.imgur.com/Vmo7jm4.png)

Our server is now ready to accommodate our web application. The next step is to go back to our Visual Studio solution and publish it on the web server.

**Warning:** Make sure the site's physical folder grants read permission to the "IIS_IUSRS" user group, otherwise an "insufficient permissions" error will occur.

## Publishing the solution to the Web Server

So far we have configured our Web Server and now we are ready to take the next step to implement our application. 

1. We open the "FoxconnTest.sln" on Visual Studio 2017 and we now have to configure the publish settings. This can happen by right clicking the "FoxconnTest" web application and selecting the "Publish" option.

![Starting to publish the web application](http://i.imgur.com/9nVNtP4.png)


2. Now we have to configure the publish settings for our application. On the "Connection" screen, we choose "Web Deploy" as our method and then we move on to configure our destination server's credentials. For the example, my web server's IP was 192.168.1.8 and then my Administrator's account credentials were passed on the wizard.

**Important notice:** The "Site Name" must EXACTLY match the website's name we configured on our server, otherwise a "site not found" error will occur when we try to publish our application.

![Publish settings configuration](http://i.imgur.com/3ClPA2J.png)

3. The next step is to configure our publish settings. We can either choose a debug or a release edition of the software we are going to publish. For the "Target Framework" option I chose the "netcoreapp 1.1" because it is the .NET Core runtime framework that I have installed on my server. We click "Save" and we proceed to publish the application to our server.

![Final Configurations](http://i.imgur.com/X7ABO58.png)


4. Our application is now published on our web server and if the process was followed correctly, we should be able to use it on a browser's window. 

![The application is now online](http://i.imgur.com/T2Oi9eS.png)


