Many to many relation

***
- Situation:	I have two tables tblRoute and tdlBusStation that related using many to many relation. Using tblRouteBusStation I solve this in SQL, but how implement
			adding new route with list of bus stations in desktop application?
- Task:		Implement adding route with list of bus stations
- Action:	I add two DataGrids into window that represent route adding. First DataGrid I use for showing stations that haven't been added to route. And second represent station added to route. For add some station we select station and click "+" button(similarly remove using "-").
- Result:		We can use two DataGrids for adding some bus station to route.

***

Time interval
- Situation:	I use TIME type in database for DepartureTime(tblTimeTable). I want to get all schedules in which DepartureTime is between from(TIME) and to(TIME).
- Task:		When from < to all is ok but what if from > to? This variant is acceptable for search(for example, I want search between 23:00 and 02:00)
- Action:		In procs.sql I create next user defined fuction fnInTimeRange(@from TIME, @to TIME, @time TIME) that return BIT. It means that if time between this 
			interval function return 1, otherwise 0.
- Result:		fnInTimeRange in https://github.com/RomanVantukh/PublicTransportSystem/blob/master/PTS/PTS.Database/procs.sql

***

Separation modes
- Situation:	Would be great separate administrator and user mode.
- Task:		Separate administrator and user mode.
- Action:		In database I add Mode column to tblCustomer(0 - administrator mode, 1 - user mode). On desktop application I hide add, modify and delete buttons for user.
- Result:		User have less access to application than administrator.

***

Sending customer information
- Situation:	Each window should "know" who use application, so it must be way to send customer information between windows(start from login window)
- Task:		Sending customer information between windows.
- Action:		Add customer argument to window constructor.
- Result:		All windows "know" customer.

***

Time parsing
- Situation:	Not so "good" parsing string to TimeSpan in my situation. I mean next: "8" in my situaltion should be "08:00:00" in TimeSpan, but it is "8.00:00:00".
			TimeSpan doesn't parse negative	as I want: "-12" using TimeSpan.TryParse return "-12.00:00:00", but I expect exception.
- Task:		Add my own parser.
- Action:		I write static class TimeParser for this problem https://github.com/RomanVantukh/PublicTransportSystem/blob/master/PTS/PTS.DesktopUI/TimeParser.cs
- Result:		Parsing result that I expect.