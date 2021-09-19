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

```
AdoNetProviderName = IBM.Data.DB2
ConnectionString = Provider=IBMDADB2.1; Location=vmW2k8x64:50000; Data Source=PT2010; User ID=alta; Password=P@zzw0rd;
```

In this connection string you can see following names of computer environment objects:
* vmW2k8x64 - name of computer where DB2 instance is running
* PT2010 - name of DB2 database to connect
* alta - name of DB2 database user
* P@zzw0rd - password for specified DB2 database user

## AdoNetProviderName and ConnectionString

The *AdoNetProviderName* and *ConnectionString* parameters defines what *ADO.NET Provider* to use and what *ADO.NET data source* to connect.

But it could be configured in a bit more convenient way using substitution parameters.
Identifiers enclosed with "$(", ")" will be replaced with a value of appropriate parameter.
For example text pattern "$(DbServer)" will be replaced with the value of "DbServer" parameter.

So, the same connection parameters could be defined like this:

```
AdoNetProviderName = IBM.Data.DB2
ConnectionString = Provider=IBMDADB2.1; Location=$(DbServer):50000; Data Source=$(DbName); User ID=$(DbUser); Password=$(DbPassword);

DbServer = vmW2k8x64
DbName = PT2010
DbUser = alta
DbPassword = P@zzw0rd
```

With such approach you could easyly replace *ADO.NET Provider* name and *Connection String* without re-typing all connection-specific constants in connection string.

**Note:** Only 2 parameter names are reserved for special purposes - "AdoNetProviderName" and "ConnectionString".
Exactly these 2 parameters are defining what ADO.NET Provider to use and what ADO.NET data source to connect.

## Connection String Builder

It is a very useful feature. It allows you to see all supported parameters for Connection String and add them to your Connection String just in-place.

Please click menu -> Parameters -> Connection String Builder... also you can press [F4] to activate it.

## ADO.NET SQL Parameters

Inside SQL query you could use references to ADO.NET SQL Parameters.

But please keep in mind - different ADO.NET providers use different formats of SQL parameters.
For example MS SQL supports named SQL parameters, so you can use SQL like this:

```sql
SELECT * FROM User WHERE name = @userName
```

For such SQL query you need to define a named ADO.NET SQL Parameter with name = "@userName".

Some other ADO.NET providers do not support named SQL parameters, instead they do use a "?" (question mark) in a place where parameter value is expected.
For example:
```sql
SELECT * FROM User WHERE name = ?
```

Anyway, on the "Parameters" tab you can describe set of ADO.NET SQL Parameters and then use them in SQL query.
For example:

```
sql.prm.@userName = string:ADMIN
sql.prm.@options = int32:4
sql.prm.@accessLevel = int64:45789734897123
```

As you can see SQL parameter definition format is:
`{"sql.prm."} + {SQL parameter name} + {"="} + {DbType of SQL parameter} + {":"} + {parameter value}`

DbType of SQL parameter should be one of: AnsiString, Binary, Byte, Boolean, Currency, Date, DateTime, Decimal, Double, Guid, Int16, Int32, Int64, Object, SByte, Single, String, Time, UInt16, UInt32, UInt64, VarNumeric, AnsiStringFixedLength, StringFixedLength, Xml, DateTime2, DateTimeOffset. So, it is exactly the list of values defined in the System.Data.DbType enum data type.

If SQL parameter name started with "#" and it is a valid number then application will create and use un-named SQL parameter (I mean the descendant of DbParameter class which has ParameterName property not initialized).

## Adding *Calculated Columns* to DataTable

You could add calculated columns to resultset retrieved from a data source.

In particular, you could define *calculated columns* on "Parameters" tab.
For example:

```
table.column.MyCalculatedColumn1(double) = UnitPrice * Qty * 0.97
table.column.MyCalculatedColumn2(int) = max(ProjID)
table.column.MyCalculatedColumn3 = min(RevFilename)
```

As you can see the definitions format is following:
     table.column.ColumnName[ (ColumnType) ] = ColumnExpression
So, mandatory parts are only ColumnName and ColumnExpression, the ColumnType (which is specified in a round brakets) is optional; by default ColumnType is string.

Please note: the list of all supported operators for calculated columns could be found here: [microsoft documentation]: http://msdn.microsoft.com/en-us/library/system.data.datacolumn.expression.aspx.



