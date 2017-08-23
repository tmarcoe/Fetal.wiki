# Flexible Transaction Language

_(Fetal)_

**Abstract**

Corporations are in constant change. Companies merge and split off, joint ventures form and
dissolve, CFO's come and go. Picture a company with a website, we'll call it 'Acme Widgets
and Gadgets'. They use a FIFO inventory control system and everything is going along
smoothly. They catch the interest of a larger company, we'll call it 'Universal Gadgets Inc.',
which uses a LIFO inventory control system. In addition, they don't pay a salary to their sales
staff, it's commission only. The larger company buys the smaller company suddenly 'Acme
Widgets and Gadgets' has found itself in an IT nightmare. They not only need to reprogram
their inventory control system to accommodate LIFO, but now they are having to modify the
commission payout. Don't worry, the IT nightmare is shared by the financial department, who
is anxiously waiting for the modifications to be made. Everyone knows that the IT department
does their worst work when under pressure and financial is finding the end result sorely
lacking because of it. After all, financial personnel are typically not programmers. To top it off,
the IT had just finished the corporate management application, which now needs large parts
of it to be modified to accommodate the merger.
Oh yeah, did we mention that it's during this time that the merger is going to bring in huge
changes in IT staff? Key personnel will be looking for other jobs because they are afraid of the
changes that they see coming. This only compounds the problem further. To make things
worse, such stress brings out the worst in people and office politics goes from difficult to
downright nasty.
This is only one example of how IT can get sticky during those times of change. If the
government is involved, then it gets even worse.


Enter 'Flexible Transaction Language'. Flexible Transaction Language (also known as Fetal)
helps in several ways:
* It encapsulates the account functions so no other parts of the application needs to be
* modified.
* It makes accounting software easy to modify.
* It's easy to read, even for those without a programming background.
* Because it's easy to read, the approval process is put back in the hands of the financial
* department.
* It can be hot swapped without having to restart the application.


************Overview************
Fetal allows the programmer to encapsulate the accounting transactions and allow them to
change without effecting the core application. Currently, it is only written in Java but there are
plans to expand it to other languages.

************Properties File************
The properties file and location are passed in when the developer initializes a transaction. By
convention, the properties file is fetal.properties but the name and URL can be anything. Here
are the property names and meanings.

_fetal.properties_

transactionUrl – URL to transactions  
couponUrl - URL to coupon transactions   
blockUrl - URL to decision blocks   
mapPath - URL to map file   
mapPathOut - Path to map file   
quarantinePath - path to quarantine directory   
transPath - Path to transactions   
couponPatth – Path to coupon transactions   
blockPath – Path to decision blocks   

Notice the 3 URL's, which correspond to 3 different types of transaction files:    
* The first type is the most common type of transaction (also known as a rule).
* The 2nd are to process coupons
* The 3rd is only used internally, called a block _(see 'if' statement)_.

************Starting a Transaction************   
Before we start a transaction we must first create a class, which extends the FetalTransaction
class and override any database function. For the sake of clarification, we will call our class
'TransactionService' but you can call the class any name you wish, as long as it extends the
FetalTransaction class

The steps to start a transaction are as follows:   

1. Instantiate the TransactionService class (the class that extends FetalTransaction.class).
2. Initialize the transaction and load properties file.
3. Set the description for the ledger.
4. Publish any variables you wish the transaction to operate on (this includes objects and DAO's).
5. Load the transaction.
6. Close the transaction.

_**Instantiate the transaction**_   
This is done in the standard way – new TransactionService();

_**Initialize the transaction properties**_   
To initialize the transaction properties, you need to call 'initTransaction(propertiesUrl)', where
'propertiesUrl' is the URL that points to the fetal.properties file. This can be local to the
application or in a URL on another computer, as long as it's accessible.

_**Set the description for the ledger**_   
This tells the ledger routine what to put in the ledger description. After all, what good is a
ledger if the transactions don't have any description? You can tell that the money moved from
one account to another but it's helpful to know why. This is done with the 'setDescription'
method. Usually, it is customary to pass in a baseline description that is extended with each
ledger entry. For example:
Our baseline description is "Purchase of inventory (SKU #9999999)" but with our script we
have:   

`begin`   
`string cash = "1000"; // Cash account`   
`string inventory = "1003"; //Inventory account`   
`decimal amt = register.getAmount(); // Amount of purchase`   
`decimal tax = register.getTax(); // Sales tax on inventory purchase`   
`string desc = getDescription; // Description of the ledger`   
`decimal total = amt + tax; // Total amount sale + tax`   
`credit(total, cash);`   
`string cashDesc = desc + “ Credit the cash account”;`   
`ledger(C, total, cash, cashDesc); // Record in the ledger`   
`string invDesc = desc + “Debit inventory”;`   
`debit(total, inventory); // Debit the inventory account`   
`ledger(D, total, inventory, invDesc); //Record in the ledger`   
`end`   

_**Publish any variables you want the transaction to operate on**_
Any transaction needs data coming in to operate on. To get data into the transaction, use the'publish' command. The format is as follows:   
'publish(name, type, value)'

Where name is the a string that passes the variable name, type is an enum VariableType and
has the following values:
* VariableType.DECIMAL – for floating point numbers (internally it's a double).
* VariableType.NUMBER – for integers (internally it's a long).
* VariableType.BOOLEAN – for Boolean variables.
* VariableType.STRING – for character strings.
* VariableType.DATE – for date objects.
* VariableType.OBJECT – this is used to import objects into the transaction.
* VariableType.DAO – this is used to get DAO's (data access objects) into the transaction.
The value is the 'value' of the variable.   
_**Load the transaction**_
This is done with the command 'loadRule(ruleName)' where 'ruleName' is the file name that contains the transaction script.

_**Close the transaction**_
This is done at the very last. It clears out the variables and the alias map to ready the
transaction object for the next transaction. This is necessary when the Fetal engine stays
alive, like in the case of Spring framework, where the TransactionService is autowired.   

# Commands   
_**Transaction Commands**_   

**begin**
The 'begin' command defines the beginning of the transaction. Every transaction must start with 'begin'.   

**end**
This command commits the transaction. If end is not called, no updates will remain in the
database.   

_**Accounting Commands**_   

**credit(amount, accountNum)**   
The 'credit' command credits the amount defined by amount from the account defined by 'account'. The account record should contain a flag that tells the application that it's a debit normal account in order to make a credit will decrease the amount.  

**debit(amount, accountNum)**
The 'debit' command debits the amount defined by amount from the account defined by account. The account record should contain a flag that tells the application that it's a debit normal account in order to make a debit will increase the amount.   

**ledger('D' | 'C', amount, accountNum, ledgerDescription)**   
Each entry needs to be posted to a journal. The 'ledger' command takes 4 arguments;
1.'C' or 'D' determines whether the ledger entry will be a debit or a credit.   
2.is the amount to be posted.   
3.is the account number.   
4.is the description that goes in the ledger record. (see getDescription)   

**getBalance( accountNum)**
The 'getBalance' command gets the balance of the account, referred to by accountNum.   

**getDescription**
The 'getDescription' command gets a baseline description that can be used when posting the financial transactions.

_**Date Commands**_
**today**   
The 'today' returns today's date.   

**getDays(date start, date end)**   
The 'getDays' command returns the number of days between the starting date and the ending date.   

**dayOfTheWeek(date day)**   
The 'dayOfTheWeek' command returns a string that represents the day of the week (i.e. “Sun”, “Mon”, ”Tue” ,”Wed”, ”Thu”, ”Fri”, ”Sat”).   

**getCalendarDay(date date)**
The 'getCalendarDay' command returns a number that represents the day of the month as per the date that's passed in.   

getMonth(date date)
The 'getMonth' command returns the month (January = 1, December = 12) as per the date
that's passed in.
getYear(date date)
The 'getYear' command returns the year as per the date that's passed in.
Misc Commands
MapFile: “mapfile.xml”
This command maps the account numbers to names, as contained in the map file. This allows
account names to be used instead of account numbers and it makes the script more
readable.
alias( accountNumber, accountName)
Alias a single accountNumber to an accountName.
import(classPath)
The 'import(classPath)' imports and object into the script. This allows the methods from the
class to be called within the script.
Once an object is imported in (it can also be publish from the calling method), the methods
can be invoked by calling object.method( any arguments go here).
lookup(daoObject, string sql)
The 'lookup' command executes the sql against the daoObject.