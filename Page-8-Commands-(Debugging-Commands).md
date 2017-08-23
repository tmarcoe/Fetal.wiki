## Debugging Commands   

### getVariableType(String var )   
The 'getVariableType' command returns the variable, referenced by var, in the form of a string.

### print(Object obj)   
The 'print' command outputs the object referenced by obj to standard out.

### If _Statement_
The If statement allows the Fetal script to make decisions. It takes the form of:
If (condition)
    <fileName>
The _fileName_ is the file name of an overlay, who's commands are executed if the condition
evaluates to true. The condition can contain literals, variables or assignment commands.
Example:
`string skuNum = "00990095";`   
`number minimum = +5;`   
`if (receipt.getItemQty(skuNum) >= minimum)`   
    `<block.trans>`   
This script gets the item quantity for SKU number "00990095". If more than 5 were purchased, it executes overlay 'block.trans'.   

The comparison operators are as follows:   
       == Equals   
       != Not Equal   
       >  Greater than   
       <  Less than   
       >= Greater than or equal to   
       <= Less than or equal to   
