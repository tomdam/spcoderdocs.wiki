The Explorer window is similar to solution explorer in Visual studio. It can be used for connecting to data sources supported by SPCoder.

By default the window is located on the left side of the main window. You can connect to the data source by entering the _address_ to the text input field, choosing the _connector_ and clicking the _Connect_ button.

![Explorer 1](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/explorer1.PNG)

## Connectors
SPCoder contains different connectors (modules), so you can easily connect to the following data sources or "endpoints":
* SharePoint on-premise (Server side object model)
* SharePoint on-premise (Client side object model) - Windows and FBA auth
* SharePoint online (Client side object model) - Regular user and APP auth
* File system - get the content of a folder or a drive
* Github repo - get the content of the repo master branch
* Web page - download the page and parse it's content


![Explorer 3](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/explorer3.PNG)

After you connect to the data source, the content will be added to tree view in Explorer window. The content of the treeview depends on the type of connector:
* File system - files and subfolders 
* Github repo - files and subfolders 
* SharePoint connectors - Site, subwebs, lists and libraries
* Web page - parsed html tags of a web page

### Treeview menu actions
Every node in tree view can show some actions when user right clicks it. The list of actions depend on the node type.

![Explorer 4](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/explorer4.PNG)

