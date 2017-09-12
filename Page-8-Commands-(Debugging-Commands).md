## Debugging Commands   

### getVariableType(String var )   
The 'getVariableType' command returns the variable, referenced by var, in the form of a string.

### print(Object obj)   
The 'print' command outputs the object referenced by obj to standard out.

If Statement
The If statement allows the Fetal script to make decisions. It takes the form of: 
If (condition) {
	code block
} 
When the condition evaluates to true, the code block is executed.
Example: 
`string skuNum = "00990095";`   
`number minimum = +5;`   
`if (receipt.getItemQty(skuNum) >= minimum)`   
`{`   
	`...your code statements here.`   
`}`   
The comparison operators are as follows:      
* == Equals   
* != Not Equal   
* &gt;  Greater than   
* &lt;  Less than   
* &gt;= Greater than or equal to   
* &lt;= Less than or equal to   
