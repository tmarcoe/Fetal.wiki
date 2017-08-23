## Date Commands    
### today   
The 'today' function returns today's date.   

### getDays(date start, date end)   
The 'getDays' command returns the number of days between the starting date and the ending date.   

### dayOfTheWeek(date day)   
The 'dayOfTheWeek' command returns a string that represents the day of the week (i.e. “Sun”, “Mon”, ”Tue” ,”Wed”, ”Thu”, ”Fri”, ”Sat”).   

### getCalendarDay(date date)
The 'getCalendarDay' command returns a number that represents the day of the month as per the date that's passed in.

### getMonth(date date)   
The 'getMonth' command returns the month (January = 1, December = 12) as per the date that's passed in.   

### getYear(date date)
The 'getYear' command returns the year as per the date that's passed in.   

## Misc Commands
### MapFile: “mapfile.xml”   
This command maps the account numbers to names, as contained in the map file. This allows account names to be used instead of account numbers and it makes the script more readable.

### alias( accountNumber, accountName)
Alias a single accountNumber to an accountName.

### import(classPath)
The 'import(classPath)' imports and object into the script. This allows the methods from the class to be called within the script. Once an object is imported in (it can also be publish from the calling method), the methods can be invoked by calling **object.method( any arguments go here).**   

**Note:** You will need to declare a Double (not double) in your method's argument list if you will be invoking it with a 'decimal' within the script, and you will need to declare a Long (not long) in your method's argument list if you will be invoking it with a 'number' within the script.

### lookup(daoObject, string sql)
The 'lookup' command executes the sql against the daoObject.