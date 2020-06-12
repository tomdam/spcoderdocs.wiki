Github connector is a SPCoder module that can be used to connect to a specific Github repository and to show the file structure in SPCoder's Explorerview. 

### Connecting
You can connect to a Github repository by entering the repo url to Explorerview address field, choosing the Github connector and clicking the Connect button.
The other way to connect to a Github repository is by calling the `main.Connect` method:

```csharp
main.Connect("https://github.com/tomdam/spcoder", "Github repo");

main.Connect("https://github.com/dotnet/roslyn", "Github repo");
```

![File system connector](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/filesystemconnector2.png)

### Usage
After the connection is made, SPCoder will add the root folder to the Context window and name the variable `directoryinfo` (In case the variable with the same name already exists, it will append the number to the name, similar to `directoryinfo1` or `directoryinfo2`)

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
SPCoder Explorerview shows the context menu when an item is clicked with right mouse button. When you right-click on an item added by Github connector, the following menu actions are available:

* Files 
	 * Open - downloads the file and displays its content in SPCoder code editor
	 * Copy link - copies the link to file to clipboard
* Subfolders
	 * Open in browser - opens the github page for the folder in browser
	 * Copy link - copies the link to file to clipboard

![File system 4](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/filesystemconnector4.png)

![File system 5](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/filesystemconnector5.png)