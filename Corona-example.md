In this example we will see how multiple **SPCoder** connectors can be used together. 
We are going to scrape the data from the page that tracks data about [Coronavirus Cases](https://www.worldometers.info/coronavirus/#countries) in different countries. 
![Corona](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/corona1.PNG)

Based on that data we will create the SharePoint online list and copy the coronavirus cases data to the List

![Corona list](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/coronaSP.PNG)

At the end, we will create new modern page with pie-chart webpart, that shows the Total cases per country:

![Corona chart](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/corona3.PNG)

# Implementation

Here we will go through the implementation details. You can copy the code below to SPCoder to try it yourself. All the code is also available in the _Scripts\CSharp\Examples_ directory in SPCoder repo.

The best way to try this out is to copy code blocks to SPCoder's code editor, select the code you want to execute and execute it by pressing F5 or using the Execute button.

```csharp
//Get the data using "Web page" connector
main.Connect("https://www.worldometers.info/coronavirus/#countries", "Web page"); 

//Get the table of latest infromation about the corona virus in the different countries, and save it to the SharePoint list
//------------
var htmlnode = htmldocument.DocumentNode;
var htmltable = htmlnode.SelectSingleNode("//table[@id='main_table_countries_today']");
var thnodes = htmltable.SelectSingleNode("thead").SelectNodes(".//th");

var tbodyNode = htmltable.SelectSingleNode("(tbody)[1]");
var nodes     = tbodyNode.SelectNodes("tr[not(contains(@class,'row_continent'))]");

var table = new DataTable("Corona");

var headers = thnodes.Select(th => th.InnerText.Trim().Replace("\n","").Replace(","," ").Replace("&nbsp;"," ").Replace("/"," per ")).ToList();

//create the columns in DataTable
foreach (var header in headers)
{
    table.Columns.Add(header);
}

var rows = nodes.Skip(1).Select(tr => tr
    .Elements("td")
    .Select(td => td.InnerText.Trim().Replace(",","").Replace("N/A","").Replace("+",""))
    //.Select(td => td.InnerText.Trim())
    .ToArray());

//add the rows to the DataTable    
foreach (var row in rows)
{
    table.Rows.Add(row);
}
```
At this point, you can use GridViewer to check the table variable:

![GridViewer](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/corona5.PNG)


