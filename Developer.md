To get started with contributing, you will need: [Meteor](https://www.meteor.com/), [GitHub](https://github.com/), 
[IntelliJ](https://www.jetbrains.com/idea/), and a modern web browser. 

Once you have all of these installed, clone the GitHub repository with a CLI using:

```
git clone https://github.com/textbookmania/Tomato
```

Open IntelliJ and create a new project of the Static Web type.

Select the Tomato directory as your project location and select finish.

Now go back to your CLI and change to the Tomato app directory using:
    
```
cd Tomato/app
```
    
Invoke the application for the first time using:
    
```
meteor -settings ../config/settings.development.json
```

Or, if you are in production, you might want to use:

```
meteor -settings ../config/settings.production.json
```

The settings file will setup the user accounts.  

Meteor will now load the requisite files and packages for your application.  

Once it is complete, go to your web browser and enter:

```
http://localhost:3000/
```

Meteor will refresh itself within the browser window as you develop on IntelliJ.  

Now you're ready to start developing Textbook Exchnage!