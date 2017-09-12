Lets go back to our original example... but with an added twist.

`string skuNum = "00990095";`   
`number minimum = +5;`   
`if (receipt.getItemQty(skuNum) >= minimum && receipt.getTotalItems >= 12)`   
`{`   
	`..your code statements here.`   
`}`   

Now the code block will be executed if the person ordered 5 or more, and the total number of items was 12 or more.

Lets try it with an OR:   
 
`string skuNum = "00990095";`
`number minimum = +5;`
`if (receipt.getItemQty(skuNum) >= minimum || receipt.getTotalItems >= 12)`
`{`   
	`..your code statements here.`
`}`  
 
Now the code block is executed if the person ordered 5 or more, OR if they purchased 12 or more items.   

...and now with Exclusive OR:   

`string skuNum = "00990095";`   
`number minimum = +5;`   
`if (receipt.getItemQty(skuNum) >= minimum ^^ receipt.getTotalItems >= 12)` 
`{`    
	`..your code statements here.`   
`}`   

Now the code block is executed if the person ordered 5 or more, OR if they purchased 12 or more items, but not both.   

