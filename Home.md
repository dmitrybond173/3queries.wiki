# ADO.NET Query

* Introduction
** Example1
* AdoNetProviderName and ConnectionString
* Connection String Builder
* ADO.NET SQL Parameters
* Adding Calculated Columns to DataTable
* Command Line Interface
* App.Config File
* Snippets Manager
* Hints

## Introduction
It is a simple and freeware .NET application to execute queries over ADO.NET data sources.
It is a quite useful tool in a .NET development practice. It allows to:

* check connectivity of particular ADO.NET data source
* check list of available ADO.NET Providers and build appropriate ConnectionString for it
* check some SQL query execution aspects - execution time, parametrization, etc
* check how ADO.NET handle calculated columns
* quickly retrieve and inspect data from particular ADO.NET data source

So, the idea is:

* On the "Parameters" tab you define what ADO.NET Provider you want to use and define "Connection String" describing how to connect particular ADO.NET data source.
* On the "Query" tab you define what SQL query you want to execute against ADO.NET data source described on the "Parameters" tab.
* Then you can click [Execute] (or press [F9]) to execute SQL query...

### Example 1: List of tables and columns in DB2 database
If you want to execute an SQL query loading list of tables and columns in DB2 database then you could use something like this:

Query:

```sql
SELECT DISTINCT tbname as TableName, name as ColumnName, coltype as ColumnType
  FROM sysibm.syscolumns 
 ORDER BY 1, 2
   FOR READ ONLY WITH UR 
```
