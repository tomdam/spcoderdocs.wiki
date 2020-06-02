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

//Get the table of latest infromation about the corona virus in the different countries
//------------

//here we use the HtmlAgilityPack project (https://html-agility-pack.net/) to scrape the page and get the html table 
//element that contains the data

var htmlnode = htmldocument.DocumentNode;
var htmltable = htmlnode.SelectSingleNode("//table[@id='main_table_countries_today']");
var thnodes = htmltable.SelectSingleNode("thead").SelectNodes(".//th");

var tbodyNode = htmltable.SelectSingleNode("(tbody)[1]");
var nodes     = tbodyNode.SelectNodes("tr[not(contains(@class,'row_continent'))]");

//create the DataTable object
var table = new DataTable("Corona");

var headers = thnodes.Select(th => th.InnerText.Trim().Replace("\n","").Replace(","," ").Replace("&nbsp;"," ").Replace("/"," per ")).ToList();

//create the columns in DataTable
foreach (var header in headers)
{
    table.Columns.Add(header);
}

//get the rows from html table and clean some of the values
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
//------------
```
At this point, you can use GridViewer to check the table variable:

![GridViewer](https://raw.githubusercontent.com/tomdam/spcoderdocs/master/imgs/corona5.PNG)

Now, since we have the data we want in the DataTable object, we are going to create the SharePoint list, add the appropriate fields to it and insert the data from DataTable to it.

```csharp
//------------
//first we need to connect to the SharePoint online site
//Here I use the main.Connect method, but you could also use the SPCoder's Explorer window for this.
//The third and the fourth parameters of the main.Connect method are username and password. It is possible to write those values in clear text, but here I use the SPCoder's encryption mechanism.

string myUsername = main.Decrypt("ENCRYPTEDUSERNAME");
string myPassword = main.Decrypt("ENCRYPTEDPASSWORD");

main.Connect("https://MYtenant.sharepoint.com/sites/SPCodertest/", "SharePoint Client O365", myUsername ,myPassword);
//after this we are connected to the SP Online site and have the context (ClientContext) variable available

//prepare the code for creating lists (you can also open the Utils.csx file in SPCoder and execute it instead of the following line)
execFile("Scripts\\CSharp\\SharePoint\\Utils.csx");
   
//Here we prepare the fields of the list
List<SPCoderField> myFields = new List<SPCoderField> (); 

for(int i = 0; i < headers.Count; i++)
{
    var header       = headers[i];
    string fieldType = "Number";
    if (header == "Country Other" || header == "Continent")  fieldType = "String";
    if (header =="#") continue;
    myFields.Add(new SPCoderField {Name = header.Replace(" ",""), DisplayName = header.Replace(" ",""), Type = fieldType, Group = "Corona", Values = null});
}    
//here we create the SharePoint list called Corona.
var list = CreateListWithFields(myFields, web, "Corona", context);

//------------
```
