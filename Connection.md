SQL Server Administration Tool uses connection, created by the DataGrip. Thus, at the first step there should be created connection before use this plugin.

When the connection is created in the DataGrip, you can attach it to MS SQL by two ways:
- Using "Attach connection" button in MS SQL Tool window and choosing appropriate connection in the popup
![First way](https://raw.githubusercontent.com/scrappyCoco/SQL-Server-Administration-Tool/master/screenshots/CreateConnection1.png)
- Using context menu over created connection to your SQL Server
![Second way](https://raw.githubusercontent.com/scrappyCoco/SQL-Server-Administration-Tool/master/screenshots/CreateConnection2.png)

After these steps the introspection will be occurred and the object tree will be available.
![Objcct tree](https://raw.githubusercontent.com/scrappyCoco/SQL-Server-Administration-Tool/master/screenshots/ToolTree.png)

At this time plugin has the restriction for only one attached connection.