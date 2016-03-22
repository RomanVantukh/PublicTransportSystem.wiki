Steps:
* Download and install Microsoft SQL Server 2014 and Microsoft SQL Server 2014 Management Studio from https://www.microsoft.com/en-US/download/details.aspx?id=42299
* Open Microsoft SQL Server 2014 Management Studio and create "PTS" database
* From PTS\PTS.Database open in Microsoft SQL Server 2014 Management Studio files: create.sql, procs.sql, insert.sql
* Execute files by **next order**: create.sql, procs.sql, insert.sql
* Download and install Microsoft Visual Studio 2015 from https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx
* Open PTS\PTS.sln using Microsoft Visual Studio 2015
* Open App.config in PTS.DesktopUI project
* Write in App.config <connectionStrings> section:
   - If you use **SQL Server Authentication**:
    \<add name="PTS" connectionString="Server=[server name];Database=PTS;User Id=[login];Password=[password]"/>
   - If you use **Windows Authentication**:
    \<add name="PTS" connectionString="Server=[server name];Database=PTS;Trusted_Connection=True"/>
* Instead of [server name], [login], [password] write your corresponding information(without [])
* In Solution Explorer find PTS.DesktopUI project -> Context menu -> Set as StartUp Project
* Click "Start".