You can also use parentheses to encapsulate the conditions:   
`string skuNum = "00990095";`   
`number minimum = +5;`   
`if ((receipt.getItemQty(skuNum) >= minimum) && (receipt.getTotalItems >= 12) || (receipt.getHighestItem >= 100.0) )`   
`{`   
`	...your code statements here.`   
`}`   

There's one more feature...   
We can add an 'else' clause. The 'else' clause will execute an alternative block if the 'if' condition evaluates to false.   
So now we have:   
`if ((receipt.getItemQty(skuNum) >= minimum) && (receipt.getTotalItems >= 12) || (receipt.getHighestItem >= 100.0) )`   
`{`   
`	...your code statements here.`   
`}else{`   
`	...your alternate code statements here.`   
`}`   
