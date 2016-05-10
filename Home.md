Spartacus is a C# library I have been developing since 2008. It started as a hobbie, when I realized I was coding repeatedly to solve common day-by-day tasks. Open-sourcing Spartacus was the way I found to retribute to community and acknowledge its licenses and credits.

Spartacus contains three modules:

* **Spartacus.Database**: Encapsulations to access many different RDBMS in a similar, simplified way. Examples of supported RDBMS: Firebird, Firebird Embedded, PostgreSQL, MySQL, SQLite, Oracle, SQL Server, Microsoft Access, SQL Compact and many others through ODBC and OleDB.

* **Spartacus.Reporting**: PDF report engine, able to render PDF reports from a XML file defining the layout of the report, together with the data extracted by Spartacus.Database.

* **Spartacus.Utils**: Miscelaneous classes, to: 1) read from and write to CSV, XLS, XLSX and DBF files, with no need of third party applications or libraries; 2) deal with criptography of files and strings; 3) easy file explorer.

* **Spartacus.Forms**: Encapsulations to System.Windows.Forms. Allow automatic creation of simple graphical user interfaces.

Spartacus is tested on Windows/.NET and Linux/Mono. Spartacus reportedly works flawlessly on Mac OS X too, through Mono.