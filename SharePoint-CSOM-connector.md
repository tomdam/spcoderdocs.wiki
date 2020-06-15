SharePoint CSOM connector is a SPCoder module that can be used to connect to SharePoint On-Premise or SharePoint Online site collection and to show its structure (Subwebs, Lists, Libraries) in SPCoder's Explorerview. 

### Connecting
You can connect to SharePoint site collection using SharePoint CSOM connector by entering the url to Explorerview address field, choosing one of the proposed ways for authentication and clicking the Connect button.

![Connect](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/explorer5.PNG)

The other way to connect to a SharePoint site collection is by calling the `main.Connect` method:

```csharp
main.Connect("SP-Online-site-url", "SharePoint Client O365", "sponlineemail", "sponlinepass");
//Instead of clear text version of "sponlinepass" you can use the "Crypto helper" window to encrypt the password, and then use the encripted value, like this:
main.Connect("SP-Online-site-url", "SharePoint Client O365", "sponlineemail", main.Decrypt("encryptedsponlinepass"));

//This will connect to SharePoint online using the App permissions. ClientId and ClientSecret will be taken from app.config file (SPCoder.exe.config)
main.Connect("SP-Online-site-url", "SharePoint Client O365 APP");
//you can also pass the ClientId and ClientSecret as parameters instead of username/password

main.Connect("SP-Online-site-url", "SharePoint Client O365 APP", "Your-ClientId", "Your-ClientSecret");
//You can use the same encription method shown in previous example if you need to save the clientid/clientsecret in your source code file

//For SharePoint On-Premise you can use the following values
//Windows authentication
main.Connect("SP-On-Premise-site-url", "SharePoint Client WIN", "ADusername", "ADPass");
//FBA authentication
main.Connect("SP-On-Premise-site-url", "SharePoint Client FBA", "FBAusername", "FBAPass");

```

![File system connector](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/sharepointcsomconnector2.png)

### Usage
After the connection is made, SPCoder will add the Site collection object, Web object and ClientContext object to the Context window and name the variables `site`, `web` and `context`  (In case a variable with the same name already exists, it will append the number to the name, similar to `site1` or `site2`)

![File system 2](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/filesystemconnector3.png)

You can then write your code to call the members of `System.IO.DirectoryInfo` object. For instance, the following code  writes the names of all subfolders to Output window:

```csharp
var folders = directoryinfo.GetDirectories();
foreach(var f in folders)
{
    println( f.FullName);
}
```
### Actions
SPCoder Explorerview shows the context menu when an item is clicked with right mouse button. When you right-click on an item added by File connector, the following menu actions are available:

* Files 
	 * Open - displays the content of the file in SPCoder code editor
	 * Open in application - opens the file in system application
	 * Show data in grid - gets the content of the first sheet of excel file and shows it in GridViewer - **This item was added using a plugin** - _only available for .xlsx files_
* Subfolders
	 * Open in explorer - opens the folder in System file explorer

![File system 4](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/filesystemconnector4.png)

![File system 5](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/filesystemconnector5.png)