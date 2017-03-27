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

************Integration************

The Fetal libraries are designed to work with any database. The way this works is the 'Transaction'
class is defined as a abstract class. All of commands that require a database, will need to be written for
the database library of choice. Any function can be overridden if necessary. There are 3 functions for
loading transactions (also called rules). The first is the main function, the 2nd is for loading coupons (I
kept them separate so you can keep the transactions in one directory and the coupons in another), and
the 3rd is for loading blocks. Blocks are used by if statements, which will be discussed in detail later.

************Internal Receipt************

Just before loading the rule, the user is required to provide information about the sale. The first step is
to call 'loadSalesReceipt' and give it a key. The key is the retrieval key for the receipt and it can be in
the form of String, Integer or Long. Everything is calculated from the sales receipt. This allows the
library to be used for coupons also. This routine takes your sales receipt and keeps an internal copy.

************Java Integration Helper Methods************

There are a few helper methods that allow Fetal to be integrated to your application. These manipulate
the internal Fetal structures so that data can be effectively passed from your application into the Fetal
script.

Once you instantiate a transaction class, you can also pass data in using the addVariable command.
All of the methods are contained in an abstract class called Transaction. Extend this class to use the
Fetal script. The programmer will need to create any classes that use a database.
Flexible Transaction Language (Fetal)
There are 2 internal classes; SalesItem and SalesHeader. SalesHeader is created when the Transaction
class is instantiated and SalesItem is used to create line items and add them to a Map called 'items'.
SalesItem has 3 fields; price (double), tax (double) and qty (int).

addSalesItem(key, SalesItem)
The add sales item method will add a SalesItem object to the internal sales receipt and increment sum
the fields in the SalesHeader object.

loadSalesReceipt(key)
Load sales receipt populates Fetal's internal sales receipt. The key is used to retrieve the sales receipt
from the database and it can be either a string, an integer or a long. To use this class, obtain a list of
database records (List<?>), instantiate a SalesItem object, populate the SalesItem fields and call
'addSalesItem' using the SalesItem object and the key (usually the SKU). The key is used to load
specific items from the sales receipt.

setFilePath(String FilePath)
The 'setFilePath' method is used just before loading a rule or a coupon to tell Fetal where to get the
script file.

loadRule(String rule)
The 'loadRule' method loads the script commands that are stored in a file name called 'rule'. Generally,
this method is overridden but it does not need to be.

loadCoupon(String coupon)
The 'loadCoupon' method loads a coupon file that is called 'coupon'. As with the 'loadRule' method, the
'loadCoupon' method is generally overridden but does not need to be.

clearSalesItems()
The 'clearSalesItems' method cleans out Fetal's internal fields and starts the programmer off with a
clean slate. If this is not called, receipts from the previous call can “leak” into the current call.

clearVariables();
The 'clearVairables' method clears all of the internal variables. After calling this method, no named
variables will exist.

addVariable(String name, String type, Object value )
The 'addVariable' method allows variables to be added to the script externally. The arguments name, is
Flexible Transaction Language (Fetal) the name of the variable, type is the type of the variable and value is the assigned value.

The types of variables are double, long, string and date.
Flexible Transaction Language(Fetal)

Here is a sample integration to load a Fetal rule:
`@Override`
`public void loadSalesReceipt(String key) {`
`InvoiceHeader invoiceHeader = getInvoiceHeader(Integer.valueOf(key));`
`List<InvoiceItem> invItems = getInvoice(invoiceHeader);`
`clearSalesItems();`
`for (InvoiceItem invItem: invItems) {`
`SalesItem item = new SalesItem();`
`item.setPrice((Float)invItem.getPrice());`
`item.setTax((Float)invItem.getTax());`
`item.setQty(invItem.getAmount());`
`addSalesItem(invItem.getSkuNum(), item);`
`}`
`setAddedCharges(invoiceHeader.getAddedCharges());`
`setShipCharges(invoiceHeader.getShippingCost());`
`setTotal(getAmount());`
`setTotalTax(getTax());`
`}`
These do not need to be overridden but they are if the programmer wants to do something custom.
@Override
public void loadRule(String rule) throws IOException, RecognitionException,
RuntimeException {
URL url = new URL(getTransactionPath() + rule);
BufferedReader read = new BufferedReader(new InputStreamReader(
url.openStream()));
ANTLRInputStream in = new ANTLRInputStream(read);
FetalLexer lexer = new FetalLexer(in);
CommonTokenStream tokens = new CommonTokenStream(lexer);
FetalParser parser = new FetalParser(tokens);
parser.removeErrorListeners(); // remove ConsoleErrorListener
parser.addErrorListener(new FetalExceptions()); // add ours
parser.setErrorHandler(new BailErrorStrategy());
TransactionContext context = parser.transaction(this);
}
Flexible Transaction Language
(Fetal)
@Override
public void loadCoupon(String cpn) throws IOException {
URL url = new URL(getCouponPath() + cpn);
BufferedReader read = new BufferedReader(new InputStreamReader(
url.openStream()));
ANTLRInputStream in = new ANTLRInputStream(read);
FetalLexer lexer = new FetalLexer(in);
CommonTokenStream tokens = new CommonTokenStream(lexer);
FetalParser parser = new FetalParser(tokens);
parser.removeErrorListeners(); // remove ConsoleErrorListener
parser.addErrorListener(new FetalExceptions()); // add ours
parser.setErrorHandler(new BailErrorStrategy());
TransactionContext context = parser.transaction(this);
}
Flexible Transaction Language
(Fetal)
Commands
Transaction Commands
begin
The 'begin' command defines the begging of the transaction. Every transaction must start with 'begin'.
end
The 'end' command defines the end of the transaction. Every transaction must end with 'end'.
Accounting Commands
credit(amount, accountNum)
The 'credit' command credits the amount defined by amount from the account defined by account. The
account record should contain a flag that tells the application that it's a debit account and therefore a
credit will decrease the amount.
ledger('D' | 'C', amount, accountNum, ledgerDescription)
Each entry needs to be posted to a journal. The 'ledger' command takes 4 arguments; 1.) 'C' or 'D'
determines whether the ledger entry will be a debit or a credit. 2.) is the amount to be posted. 3.) is the
account number. 4.) is the description that goes in the ledger record.
getBalance( accountNum)
The 'getBalance' command gets the balance of the account, referred to by accountNum.
getAmount
The 'getAmount' command gets the total charges for all purchased items.
getTax
The 'getTax' command gets the total sales tax for all purchased items.
getTotalItems
The 'getTotalItems' command gets the total number of items purchased.
Flexible Transaction Language
(Fetal)
getAddedCharges
The 'getAddedCharges' gets any additional charges from the sale.
getShipCharges
The 'getShipCharges' command gets the shipping charges.
setShipCharges
The 'setShipCharges' command sets the shipping charges, if the programmer wants Fetal to calculate
shipping charges.
setAddedCharges
The 'setAddedCharges' command sets the added charges if the programmer wants Fetal to calculate the
added charges.
getDescription
The 'getDescription' command gets a baseline description that can be used when posting the financial
transactions.
Inventory Commands
addStock(stockItem, quatity)
The 'addStock' command adds the quantity of stock to inventory, referred to by stockItem.
depleteStock(stockItem, quatity)
The 'depleteStock' command depletes the quantity of stock to inventory, referred to by stockItem.
Note: depleteStock does not directly take stock out of inventory but it takes stock out committed (see commit stock).
commitStock(stockItem, quantity)
The 'commitStock' command takes puts stock in 'committed' status. When an item is purchased and
before it is shipped, it is set to committed. The after it's shipped, it's taken out of committed.
Flexible Transaction Language
(Fetal)
Receipt Commands
getItemPrice( String sku)
The 'getItemPrice' command gets the price of the individual item, referenced by sku.
getItemTax( String sku)
The 'getItemTax' command gets the tax that is paid on the item, referenced by sku.
getItemQty( String sku)
The 'getItemQty' command gets the number of items ordered, referenced by sku.
getLowestItem
The 'getLowestItem' command gets the least expensive item on the sales receipt.
getHighestItem
The 'getHighestItem' command gets the most expensive item on the sales receipt.
commitReceipt
The 'commitReceipt' command takes each item on the internal sales receipt and commits it.
depleteRecipt
The 'depleteRecipt' command depletes each item on the internal sales receipt.
Date Commands
today
The 'today' returns today's date.
getDays(date start, date end)
The 'getDays' command returns the number of days between the starting date and the ending date.
dayOfTheWeek(date day)
Returns a string that represents the day of the week (i.e. “Sun”,
“Mon”,”Tue”,”Wed”,”Thu”,”Fri”,”Sat”).
Flexible Transaction Language
(Fetal)
Debugging Commands
getVariableType(String var )
The 'getVariableType' command returns the variable, referenced by var, in the form of a string.
print(Object obj);
The 'print' command outputs the object referenced by obj to standard out. Debugging Commands
Miscellaneous
If Statement
The If statement allows the Fetal script to make decisions. It takes the form of:
If ( condition)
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
== Equals
!= Not Equal
> Greater than
< Less than
>= Greater than or equal to
<= Less than or equal to
Flexible Transaction Language
(Fetal)
Conditions can be added together by using logical separators.
|| Or
&& And
^^ Exclusive or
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
Flexible Transaction Language
(Fetal)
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
Flexible Transaction Language
(Fetal)
Variable Definitions
Fetal allows 6 types of variables (only 5 are in use currently): Long, Double, Percentage, String, Date,
Boolean. (Boolean is targeted for future expansion).
Long
The long variable type is the simplest. It's a number with no decimal (example 5).
Double
The double variable type has a decimal and at least one decimal place afterwards. (example 5.0).
Percentage
A percentage variable is simply a double (and defined as a double) but when the literal has a '%', the
number is automatically divided by 100. (for example 20% is converted to .2).
String
A string variable is always quoted (“”). Strings can be concatenated with others strings are even
numbers or functions.
Date
The date variable is always in the form YYYY-MM-DD (for example, 2017-02-01).
Boolean
The boolean variable can only be true of false.
Flexible Transaction Language
(Fetal)
Sample script:
/********************************************************
* Internet sales
********************************************************/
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