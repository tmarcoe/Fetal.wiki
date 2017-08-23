Conditions can be added together by using logical separators;   
* || Or   
* && And   
* ^^ Exclusive or   
The || means that if condition 'A' is true OR condition 'B', the statement evaluates to true.   
The && means that condition 'A' AND condition 'B' must be true to evaluate to true.   
The ^^ is a special case. It means that either condition 'A' OR 'B' can be true but not both, or the condition evaluates to false.   
Lets go back to our original example... but with an added twist.   
`string skuNum = "00990095";`   
`number minimum = +5;`   
`if (receipt.getItemQty(skuNum) >= minimum && receipt.getTotalItems >= 12)`   
`<block.trans>`   
Now the overlay will only be loaded if the person ordered 5 or more, and the total number of items was 12 or more.   
Lets try it with an OR:   
`string skuNum = "00990095";`   
`number minimum = +5;`   
`if (receipt.getItemQty(skuNum) >= minimum || receipt.getTotalItems >= 12)`   
`<block.trans>`   