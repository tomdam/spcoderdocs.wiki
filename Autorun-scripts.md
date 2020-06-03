Autorun scripts is a feature of SPCoder that allows you to automatically execute some C# code on SPCoder startup.

There are 4 default autorun scripts and users can also add their own. The default autorun scripts are:

* Base Imports Script 
* Base Script
* Base Plugins
* Base AutoConnect Script

### Base Imports Script
Used for adding the assembly references to Roslyn execution context. If you want to call code from new assembly, you first need to add the reference to it in this file. It is equivalent to "Add reference" in Visual Studio's solution explorer.