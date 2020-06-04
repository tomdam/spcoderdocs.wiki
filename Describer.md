Describer is a feature of SPCoder that allows you to explore the properties of any object from SPCoder context. Describer window is by default opened in central dock position. It can be activated by right clicking the item in Context and choosing the _Describe_ option in context menu or by clicking the _Describer_ button on Toolstrip or main Window menu.

## Describer window
Describer shows all the properties of the object in text format, so they can easily be checked or selected and copied if needed.

![Describer 1](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/describer113.PNG)

The text input field also accepts the expressions, so you can either write just variable name (`main` in first example) or an expression (`main.AccessibilityObject` in other example).

If you need to check the inner property of an object, you can just double-click its name and it will automatically be appended to the previous expression. So you just need to click _Describe_ button to view its properties (_Bounds_ in second example).

![Describer 2](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/describer112.PNG)

### Describer settings
Describer window contains several settings.

* **Sort** - you can sort properties by names or values, ascending or descending
* **Max value size** - maximal number of characters of the property value that will be displayed. This can be useful when working with large strings
* **Editable** - controls if it should be possible to edit the content of the displayed text. Values of properties can not be edited, just the displayed text.
* **Word wrap** - controls if word wrap should be turned on in display text control.
* **MSDN link** - in case the type of a property comes from Microsoft, this link will open the msdn page for that type (Bounds in the third example is of type System.Drawing.Rectangle so clicking on the MSDN link in third example will open the Microsoft documentation page for that type.
* **Breadcrumbs** - with this you can track the path of your object graph, and easily check properties of some previous object.
* **Indexer** - If your variable contains items that can be accessed using an indexer, like an array, you can use the Up/Down indexer control to display its items.

![Describer 3](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/describer111.PNG)

Example [MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.rectangle) page:

![Describer 4](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/describer4.PNG)