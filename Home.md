# Flexible Transaction Language

_(Fetal)_

**Overview**    

Fetal allows the programmer to encapsulate the accounting transactions and allow them to change
without effecting the core application. Currently, it is only written in Java but there are plans to expand
it to other languages. The account functions are biased towards e-Commerce, but there are plans to add
time based and labor based functions as well.
Basic functionality

Each transaction is contained in a separate file. With each transaction the sales receipt is loaded into an
internal sales receipt, where the library functions can manipulate the data and store them in there
appropriate accounts and ledger the activity. There is also functions to manage inventory and do basic
accounting. Future plans include functions for period end and year end.
The all of the statements are between 'begin' and 'end' these commands define the scope of the
transaction. Also, every line (except for an 'if' statement) is terminated with a semicolon (';'), which
defines the end of the statement.

************Setup and Integration************    
The Fetal libraries are designed to work with any database. The way this works is the 'Transaction'
class is defined as a abstract class. All of commands that require a method that's specific to your application, 
will need to be Overridden. Any function can be overridden if necessary. Before posting any information to Fetal, _**'initTransaction()'**_ must be called. The _'initTransaction'_ method initializes all the internal fields and tells the program where to find the properties file.

************Properties File************
The properties file and location are passed in when the developer initializes a transaction. By convention, the properties file is fetal.properties but the name and URL can be anything. 
A Sample properties file would look like this:    

_(fetal.properties)_    

    transactionUrl = file:///Repository/transactions/    
    couponUrl = file:///Repository/coupons/    
    blockUrl = file:///Repository/coupons/    
    currencyUrl = http://api.fixer.io/latest?base    
    baseCurrency = PHP    
    companyName = Peachy's Coffee    

Notice the 3 URL's, which correspond to 3 different types of transaction files:    
* The first type is the most common type of transaction (also known as a rule).
* The 2nd are to process coupons
* The 3rd is only used internally, called a block _(see 'if' statement)_.