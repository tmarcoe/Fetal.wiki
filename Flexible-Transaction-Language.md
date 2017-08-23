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

************Internal Receipt************    
After 'initTransaction()' is called and just before loading the rule, the user is required to provide information about the sale if any receipt functions are to be used. The first step is to call _'loadSalesReceipt()'_ and give it a key. The key is the retrieval key for the receipt and it can be in the form of String, Integer or Long. All sales information is calculated from the sales receipt. This allows the library to be used for coupons also. This routine takes your sales receipt and keeps an internal copy. If you use Fetal without loading the sales receipt but then the receipt functions will return a '0' or a null string.

************Java Integration Helper Methods************    
There are a few helper methods that allow Fetal to be integrated to your application. These manipulate
the internal Fetal structures so that data can be effectively passed from your application into the Fetal
script. 

Once you instantiate a transaction class, you can also pass data in using the _'addVariable()'_ method. 
There are 2 internal classes; _SalesItem_ and _SalesHeader_. _SalesHeader_ is created when the Transaction
class is instantiated and _SalesItem_ is used to create line items and add them to a Map called 'items'.
SalesItem has 3 fields; price (double), tax (double) and qty (int).    
**Note:** All of the aforementioned methods should only be called after the _'initTransaction()'_ method.

_**initTransaction(propertiesUrl)**_
As mentioned earlier, this method must be called before anything else, since it clears all internal structures. Also, Fetal needs to know where to find the properties file, which is passed into the method ('propertiesUrl'). The propertiesUrl parameter is a simple string but it needs to be in the URL form (see Fetal properties example). It also does not need to reside on the same computer. It can be at any accessible location on the network.

_**addSalesItem(key, SalesItem)**_    
The add sales item method will add a SalesItem object to the internal sales receipt and increment sum
the fields in the SalesHeader object. 

_**loadSalesReceipt(key)**_    
Load sales receipt populates Fetal's internal sales receipt. The key is used to retrieve the sales receipt
from the database and it can be either a string, an integer or a long. To use this class, obtain a list of
database records (List<?>), instantiate a SalesItem object, populate the SalesItem fields and call
'addSalesItem' using the SalesItem object and the key (usually the SKU). The key is used to load
specific items from the sales receipt.

_**setFilePath(String FilePath)**_    
The 'setFilePath' method is used just before loading a rule or a coupon to tell Fetal where to get the
script file.

_**loadRule(String rule)**_    
The 'loadRule' method loads the script commands that are stored in a file name called 'rule'. Generally,
this method is overridden but it does not need to be.

_**loadCoupon(String coupon)**_    
The 'loadCoupon' method loads a coupon file that is called 'coupon'. As with the 'loadRule' method, the
'loadCoupon' method is generally overridden but does not need to be.

_**addVariable(String name, String type, Object value )**_    
The 'addVariable' method allows variables to be added to the script externally. The arguments name, is
Flexible Transaction Language (Fetal) the name of the variable, type is the type of the variable and value is the assigned value.

**Note:** It is not recommended to use the next 2 methods. They are here for any special cases. Instead, it is recommended to use the 'initTransaction()' methods. The 'initTransaction()' method calls these next 2 methods.

_**clearSalesItems()**_    
The 'clearSalesItems' method cleans out Fetal's internal fields and starts the programmer off with a
clean slate. If this is not called, receipts from the previous call can “leak” into the current call.

_**clearVariables()**_    
The 'clearVairables' method clears all of the internal variables. After calling this method, no named
variables will exist.

The types of variables are double, long, string and date.


# Commands    
### Transaction Commands    

_**begin**_    
The 'begin' command defines the beginning of the transaction. Every transaction must start with 'begin'.

_**end**_    
The 'end' command defines the end of the transaction. Every transaction must end with 'end'.

### Accounting Commands    

_**credit(amount, accountNum)**_    
The 'credit' command credits the amount defined by amount from the account defined by account. The
account record should contain a flag that tells the application that it's a debit normal account in order to make a
credit will decrease the amount.

_**debit(amount, accountNum)**_   
The 'debit' command debits the amount defined by amount from the account defined by account. The
account record should contain a flag that tells the application that it's a debit normal account in order to make a
debit will increase the amount.


_**ledger('D' | 'C', amount, accountNum, ledgerDescription)**_    
Each entry needs to be posted to a journal. The 'ledger' command takes 4 arguments; 

1. 'C' or 'D' determines whether the ledger entry will be a debit or a credit. 
2. is the amount to be posted. 
3. is the account number. 
4. is the description that goes in the ledger record.

_**getBalance( accountNum)**_    
The 'getBalance' command gets the balance of the account, referred to by accountNum.    

_**getAmount**_    
The 'getAmount' command gets the total charges for all purchased items.    

_**getTax**_    
The 'getTax' command gets the total sales tax for all purchased items.    

_**getTotalItems**_    
The 'getTotalItems' command gets the total number of items purchased.    

_**getAddedCharges**_    
The 'getAddedCharges' gets any additional charges from the sale.    

_**getShipCharges**_    
The 'getShipCharges' command gets the shipping charges.   

_**setShipCharges**_    
The 'setShipCharges' command sets the shipping charges, if the programmer wants Fetal to calculate
shipping charges.    

_**setAddedCharges**_     
The 'setAddedCharges' command sets the added charges if the programmer wants Fetal to calculate the
added charges.    

****getDescription****    
The 'getDescription' command gets a baseline description that can be used when posting the financial
transactions.    

### Inventory Commands    

_**addStock(stockItem, quantity)**_    
The 'addStock' command adds the quantity of stock to inventory, referred to by stockItem.    

_**depleteStock(stockItem, quatity)**_    
The 'depleteStock' command depletes the quantity of stock to inventory, referred to by stockItem.    
**Note:** depleteStock does not directly take stock out of inventory but it takes stock out committed (see commit stock).


_**commitStock(stockItem, quantity)**_    
The 'commitStock' command takes puts stock in 'committed' status. When an item is purchased and
before it is shipped, it is set to committed. The after it's shipped, it's taken out of committed.     


### Receipt Commands
**Note:** Receipt commands will not work properly if a receipt is not loaded before the rule is loaded.

_**getItemPrice( String sku)**_    
The 'getItemPrice' command gets the price of the individual item, referenced by sku.    

_**getItemTax( String sku)**_    
The 'getItemTax' command gets the tax that is paid on the item, referenced by sku.    

_**getItemQty( String sku)**_    
The 'getItemQty' command gets the number of items ordered, referenced by sku.

_**getLowestItem**_    
The 'getLowestItem' command gets the least expensive item on the sales receipt.     

_**getHighestItem**_    
The 'getHighestItem' command gets the most expensive item on the sales receipt.    

_**commitReceipt**_    
The 'commitReceipt' command takes each item on the internal sales receipt and commits it.    

_**depleteRecipt**_    
The 'depleteRecipt' command depletes each item on the internal sales receipt.    

### Date Commands

_**today**_    
The 'today' returns today's date.     

_**getDays(date start, date end)**_    
The 'getDays' command returns the number of days between the starting date and the ending date.    

_**dayOfTheWeek(date day)**_    
The 'dayOfTheWeek' command returns a string that represents the day of the week (i.e. “Sun”, “Mon”, ”Tue” ,”Wed”, ”Thu”, ”Fri”, ”Sat”).    

### Currency Exchange Commands    

_**getRate(string targetCurrency)**_    
The 'getRate' command gets the exchange rate from the the base (or default) currency and the target currency. For example, if the base currency is 'USD' and the target currency is 'PHP' (a ratio of about 50 to 1) then calling this function would give you a rate of about 50. 

_**getBaseCurrency**_
The 'getBaseCurrency' command gets the base currency that was previously set for this application.

_**lastRefreshDate**_
The 'lastRefreshDate' commands gets the last date that the currency exchange file was refreshed.

### Debugging Commands

_**getVariableType(String var )**_    
The 'getVariableType' command returns the variable, referenced by var, in the form of a string.    

_**print(Object obj);**_    
The 'print' command outputs the object referenced by obj to standard out.     

_**If**_ _Statement_     
The If statement allows the Fetal script to make decisions. It takes the form of:    

    If (condition)    
        <fileName>    

The fileName is the file name of an overlay, who's commands are executed if the condition evaluates to
true. The condition can contain literals, variables or assignment commands.

Example:

    string skuNum = "00990095";    
    long minimum = 5;    
    if (getItemQty(skuNum) >= minimum)  
        <block.trans>    

This script gets the item quantity for SKU number "00990095". If more than 5 were purchased, it
executes overlay 'block.trans'.

The comparison operators are as follows:  
* == Equals  
* != Not Equal  
* `>` Greater than  
* `<` Less than  
* `>=` Greater than or equal to  
* `<=` Less than or equal to  

Conditions can be added together by using logical separators;
* || Or
* && And
* ^^ Exclusive or

The || means that if condition 'A' is true OR condition 'B', the statement evaluates to true.

The && means that condition 'A' AND condition 'B' must be true to evaluate to true.

The ^^ is a special case. It means that either condition 'A' OR 'B' can be true but not both, or the
condition evaluates to false.

Lets go back to our original example... but with an added twist.  
  
    string skuNum = "00990095";    
    long minimum = 5;    
    if (getItemQty(skuNum) >= minimum && getTotalItems >= 12)    
        <block.trans>    

Now the overlay will only be loaded if the person ordered 5 or more, and the total number of items was
12 or more.    
Lets try it with an OR:    

    string skuNum = "00990095";    
    long minimum = 5;    
    if (getItemQty(skuNum) >= minimum || getTotalItems >= 12)    
        <block.trans>    

Now the overlay is loaded if the person ordered 5 or more, OR if they purchased 12 or more items.
...and now with Exclusive OR:

    string skuNum = "00990095";    
    long minimum = 5;    
    if (getItemQty(skuNum) >= minimum ^^ getTotalItems >= 12)    
        <block.trans>    

Now the overlay is loaded if the person ordered 5 or more, OR if they purchased 12 or more items, but
not both.    

You can also use parentheses to encapsulate the conditions:    

    string skuNum = "00990095";    
    long minimum = 5;    
    if ((getItemQty(skuNum) >= minimum) && (getTotalItems >= 12) || (getHighestItem >= 100.0) )    
        <block.trans>    

In this case, the overlay is loaded if the person ordered 5 or more, and has 12 or more items, or they
have an item that costs $100 or more.    

Blocks do not start with begin and end but they are contained between '{' and '}'.    
    {
        double couponValue = getItemPrice(skuNum) * -1.0;
        double couponTax = getItemTax(skuNum) * -1.0;
    }

There's one more feature...    
We can add an 'else' clause. The 'else' clause will execute a block if the 'if' condition evaluates to false.    
So now we have:   
  
    if ((getItemQty(skuNum) >= minimum) && (getTotalItems >= 12) || (getHighestItem >= 100.0) )    
        <block.trans>    
    else
        <block2.trans>    

If the statement evaluates to true, 'block.trans' is loaded and executed. If the statement evaluates to
false, 'block2.trans' is loaded.    
As you can see, it can get quite complex.   

Variable Definitions
Fetal allows 6 types of variables: Long, Double, Percentage, String, Date,
Boolean. 
   
_**Long**_    
The long variable type is the simplest. It's a number with no decimal (example 5).    

_**Double**_    
A Double is s double precision decimal (example 5.00).    
 
_**String**_    
A string variable is always quoted (“”). Strings can be concatenated with others strings are even
numbers or functions.    

_**Date**_
The date variable is always in the form YYYY-MM-DD (for example, 2017-02-01).    

_**Boolean**_
The boolean variable can only be true or false.    

Sample script:    

    begin    
        string cash = "1000"; // Cash account    
        string sales = "1009"; // Sales account    
        string taxAcc = "1010"; // Sales Tax account    
        string shipAcc = "1013"; // Shipping account    
        double amt = getAmount; // Amount without tax    
        double ship = getShipCharges;    
        amt += getAddedCharges; // Get any additional charges    
        double tax = getTax; // Sales tax    
        double total = amt + tax + ship;    
        /****************************************************************    
        * These are the various descriptions for the ledger    
        *****************************************************************/    
        string desc = getDescription;    
        string cashDesc = desc + " total with tax";    
        string salesDesc = desc + " without tax";    
        string taxDesc = desc + " tax";    
        string shipDesc = desc + " shipping."    
        debit(total, cash); // Debit Cash    
        ledger(D, total, cash, cashDesc); // Ledger it    
        credit(amt, sales); // Credit sales the amount    
        ledger(C, amt, sales, salesDesc); // Ledger it    
        credit(tax, taxAcc); // Credit tax    
        ledger(C, tax, taxAcc, taxDesc); // Ledger it    
        credit(ship, shipAcc); // Add Shipping charges    
        ledger(C, ship, shipAcc, shipDesc);    
        commitReceipt; // Set all of the items on the receipt to commited    
    end    

