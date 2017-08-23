There's one more feature...   
We can add an 'else' clause. The 'else' clause will execute a block if the 'if' condition evaluates to false.   
So now we have:   
`if ((receipt.getItemQty(skuNum) >= minimum) && (receipt.getTotalItems >= 12) || (receipt.getHighestItem >= 100.0) )`   
`<block.trans>`   
`else`   
`<block2.trans>`   

If the statement evaluates to true, 'block.trans' is loaded and executed. If the statement evaluates to false, 'block2.trans' is loaded. As you can see, it can get quite complex.   

## Variable Definitions   
Fetal allows 7 types of variables: Number, Decimal, String, Date, Boolean, Object and DAO.   

### Number 'number'   
The number variable type is the simplest. It's a number with no decimal (example 5). However, if you are using a number literal, you must include the sign, either '+' or '-'.

### Decimal 'decimal'   
A Decimal is s double precision decimal (example 5.00). The literal must include the decimal.   

### String 'string'   
A string variable is always quoted (“”). Strings can be concatenated with others strings are even numbers or functions.   

### Date 'date'   
The date variable is always in the form YYYY-MM-DD (for example, 2017-02-01).   

### Boolean    
The Boolean variable can only be true of false.   

### Object 'object'    
An object is used to add functionality when it is needed. For example, when we need to process a sales receipt, we can add an object with extra methods.   

### DAO 'dao'    
A DAO is used for the import of database records into the transaction.   

If a Decimal literal is follow by a '%' that literal is automatically divided by 100.  