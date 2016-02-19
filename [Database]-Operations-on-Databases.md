**Spartacus.Database** is able to connect to most known RDBMS systems. Once you are connected, you can perform some operations on the database you are connected to.

* **1. Basic Operations**
* 1.1. Execute
* 1.2. ExecuteScalar
* 1.3. Query
* **2. System.Data.DataTable**
* **3. Reusing Connections**

## 1. Basic Operations

We are assuming you know how to connect to a database using Spartacus (if not, check this [wiki page](https://github.com/wind39/spartacus/wiki/%5BDatabase%5D-Connecting-to-a-Database)). Supposing you are connecting to a PostgreSQL database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Postgresql("127.0.0.1", "5432", "testdb", "postgres", "password");
```

You can perform the following operations.

### 1.1. Execute

Executes operations that alter structure or data on your database. For example: *create table*, *alter table*, *drop table*, *create index*, *drop index*, *insert*, *update*, *delete* and many others, according to the RDBMS technology.

```C#
v_database.Execute("create table example (field1 integer, field2 character varying)");
v_database.Execute("insert into example (field1, field2) values (1, 'William')");
v_database.Execute("insert into example (field1, field2) values (2, 'Ivanski')");
v_database.Execute("insert into example (field1, field2) values (3, 'Spartacus')");
v_database.Execute("insert into example (field1, field2) values (4, 'GitHub')");
```

### 1.2. ExecuteScalar

Useful when you need to select a single value from your database.

```C#
string v_count = v_database.ExecuteScalar("select count(*) from example");
Console.WriteLine("Table example has {0} rows.", int.Parse(v_count));
```

### 1.3. Query

Query returns a *System.Data.DataTable* object containing all the data returned by the RDBMS for the specified SQL query.

```C#
System.Data.DataTable v_table = v_database.Query("select * from example", "EXAMPLE");
```

*System.Data.DataTable* can be used in many ways, as we will see in the next section.


## 2. System.Data.DataTable

*System.Data.DataTable* is composed by one or more *System.Data.DataRow* and one or more *System.Data.DataColumn*. Following are some examples on how to iterate through its elements.

```C#
System.Data.DataTable v_table = v_database.Query("select * from example", "EXAMPLE");

foreach(System.Data.DataRow r in v_table.Rows)
{
    foreach(System.Data.DataColumn c in v_table.Columns)
        Console.Write(r[c].ToString() + "|");
    Console.WriteLine();
}

for (int i = 0; i < v_table.Rows.Count; i++)
{
    for (int j = 0; j < v_table.Columns.Count; j++)
        Console.Write(v_table.Rows[i][j].ToString() + "|");
    Console.WriteLine();
}
```

*System.Data.DataTable* can be used to directly feed grids on Windows Forms and ASP.NET:

```C#
// Windows Forms
System.Windows.Forms.DataGridView v_grid;
...
v_grid.DataSource = v_table;
```

```C#
// ASP.NET
System.Web.UI.WebControls.GridView v_grid;
...
v_grid.DataSource = v_table;
v_grid.DataBind();
```

## 3. Reusing Connections

If you are performing many sequential operations on your database, you may need to keep the connection alive with your database, to increase performance. Note that this is not recommended in web applications.
To reuse a connection, simply call **Open()** after you instantiated your database object. After all operations, call **Close()**.

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Postgresql("127.0.0.1", "5432", "testdb", "postgres", "password");

v_database.Open();

// all your operations go here

v_database.Close();
```