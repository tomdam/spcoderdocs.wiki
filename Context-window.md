Context window is a feature of SPCoder which you can use serves as a link between objects in Explorer view and Roslyn C# engine. By adding a .net object to the Context window, you also add it to Roslyn C# engine and you can use it in your code.

## Context window
By default the window is located at the bottom of the main screen.

![Context 1](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/context1.png)

### Usage
Every SPCoder connector adds one or more objects to the context after successful connection to the data source is established. For example, after you connect to SharePoint online site, 3 objects will be added to SPCoder Context:
* **context** - ClientContext object, which can be used from the code to make additional calls to SharePoint API
* **web** - Web object, that represents the root web site
* **site** - Site object, that represent the site collection 

You can add new objects to context by dragging them from the Explorer window's tree view and dropping to the Context window.

After adding the object to Context, you can use it in code

![Context 2](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/context2.png)

