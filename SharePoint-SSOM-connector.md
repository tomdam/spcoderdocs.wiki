SharePoint SSOM connector is a SPCoder module that can be used to connect to SharePoint On-Premise site collection and to show its structure (Subwebs, Lists, Libraries) in SPCoder's Explorerview. In order for this connector to be used, you have to run SPCoder on a machine that is part of SharePoint farm.

### Connecting
You can connect to SharePoint site collection using SharePoint SSOM connector by entering the url to Explorerview address field, choosing "SharePoint Server Side" from combo box and clicking the Connect button.

The other way to connect to a SharePoint site collection is by calling the `main.Connect` method:

```csharp
main.Connect("http://sp2013/", "SharePoint Server Side");
```

![CSOM Connector](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/sharepointcsomconnector3.PNG)

### Usage
After the connection is made, SPCoder will add the Site collection object, Web object and ClientContext object to the Context window and name the variables `site`, `web` and `context`  (In case a variable with the same name already exists, it will append the number to the name, similar to `site1` or `site2`)

![CSOM connector](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/sharepointcsomconnector2.PNG)

You can also add any list/library/subsite to the context simply by dragging and dropping them from Explorerview to Context window.

You can then write your code to manipulate data in SharePoint:

```csharp
//Example 1: write titles of all items to Output
foreach( SPListItem item in list.Items)
{
    println(item["Title"]);
}

//Example 2:
Get all SharePoint 2013 Workflow subscriptions for SPWeb object
//In order to use this, add this #r directive to the top of SPCoderImports.csx file:
//#r "Microsoft.SharePoint.WorkflowServicesBase"

var wsm           = new Microsoft.SharePoint.WorkflowServices.WorkflowServicesManager(web);
var subscriptions = wsm.GetWorkflowSubscriptionService().EnumerateSubscriptions();
foreach(var s in subscriptions)
{
    println(s.Name);
}  
//Example 3:
//Display all subsites of site collection in output window:
void PrintSubSites(SPWeb web, string ident)
{
    Console.WriteLine(ident + web.Title);
    foreach (SPWeb subweb in web.Webs)
    {
        PrintSubSites(subweb, ident+"    ");
    }
}

PrintSubSites(web, "");

```
### Actions
SPCoder Explorerview shows the context menu when an item is clicked with right mouse button. When you right-click on an item added by SharePoint CSOM connector, the following menu actions are available:

* Site
	 * Open in browser - opens the SP site collection in browser
	 * Copy link - copies the link to SP site collection to clipboard
	 * Refresh - gets the latest site structure from the server and recreates the tree view
	 * Close - removes the site from tree view and removes any automatically added objects from Context window
* Web
	 * Open in browser - opens the SP site in browser
	 * Copy link - copies the link to SP site to clipboard
	 * Refresh - gets the latest site structure from the server and recreates the tree view under it
	 * Get PnP provisioning template xml - generates the PnP provisioning template xml and displays it in code editor - **This item was added using a plugin**
* List or library
	 * Open in browser - opens the SP site collection in browser
	 * Copy link - copies the link to SP site collection to clipboard
	 * Show items in grid - gets all the elements from selected list and shows them in GridViewer **This item was added using a plugin**

![CSOM Connector 4](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/sharepointcsomconnector4.PNG)

### Supported versions
You can use SharePoint CSOM connector to connect to SharePoint on-premise 2010, 2013, 2016, 2019 and SharePoint Online. SPCoder uses the latest nuget version of CSOM library provided by Microsoft. 