## Debugging Commands   

### getVariableType(String var )   
The 'getVariableType' command returns the variable, referenced by var, in the form of a string.

### print(Object obj)   
The 'print' command outputs the object referenced by obj to standard out.

**If** _Statement_   
The If statement allows the Fetal script to make decisions. It takes the form of:   
If (_condition_) {   
	_code block_   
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
Conditions can be added together by using logical separators;
* || Or   
* && And   
* ^^ Exclusive or   

The || means that if condition 'A' is true OR condition 'B', the statement evaluates to true.   
The && means that condition 'A' AND condition 'B' must be true to evaluate to true.   
The ^^ is a special case. It means that either condition 'A' OR 'B' can be true but not both, or the condition evaluates to false.   