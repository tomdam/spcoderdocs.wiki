**SPCoder** is the desktop application for _writing_ and _executing_ **C#** code in real time, without the need for other tools (like Visual Studio). It uses [Roslyn](https://github.com/dotnet/roslyn) for analysis and execution of the C# code.

The built-in code editor is available, with syntax highlighting and autocomplete features.
SPCoder also contains various useful features like Grid viewer, Properties window, Describer window, which can be used for inspecting the variables.

SPCoder can be extended by creating the new modules, plugins or autorun scripts. You can find more about those in the documentation.

Some of the standard use cases for SPCoder are:
* 	Testing and learning C# language features
* 	Creating project prototypes
* 	Retreiving the data from various data sources
* 	Cleaning the data
* 	Doing data migrations
* 	...

SPCoder supports execution of C# expressions. 
That means you can write something like this: 
`	Console.WriteLine("Hello world")`
select it and press F5 or Execute button and it will write the string "`Hello world`" to the output window, without the need for creating the class and the Main() method.
It also supports all the other features of C# language, so you can create classes, instantiate objects, call methods, invoke delagates, etc.

![](https://github.com/tomdam/spcoderdocs/blob/master/imgs/main.PNG)


