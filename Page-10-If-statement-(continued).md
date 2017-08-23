Now the overlay is loaded if the person ordered 5 or more, OR if they purchased 12 or more items.   
...and now with Exclusive OR:   
`string skuNum = "00990095";`   
`number minimum = +5;`   
`if (receipt.getItemQty(skuNum) >= minimum ^^ receipt.getTotalItems >= 12)`   
`<block.trans>`   
Now the overlay is loaded if the person ordered 5 or more, OR if they purchased 12 or more items, but not both.   

You can also use parentheses to encapsulate the conditions:   
`string skuNum = "00990095";`   
`number minimum = +5;`   
`if ((receipt.getItemQty(skuNum) >= minimum) && (receipt.getTotalItems >= 12) ||`   
`(receipt.getHighestItem >= 100.0) )`   
`<block.trans>`   

In this case, the overlay is loaded if the person ordered 5 or more, and has 12 or more items, or they have an item that costs $100 or more.   
Blocks do not start with 'begin' and 'end' but they are contained between '{' and '}'.   
`{`   
`decimal couponValue = receipt.getItemPrice(skuNum) * -1.0;`   
`decimal receipt.couponTax = receipt.getItemTax(skuNum) * -1.0;`   
`}`   
