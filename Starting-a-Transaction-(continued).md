### Set the description for the ledger   

This tells the ledger routine what to put in the ledger description. After all, what good is a ledger if the transactions don't have any description? You can tell that the money moved from one account to another but it's helpful to know why. This is done with the 'setDescription' method. Usually, it is customary to pass in a baseline description that is extended with each ledger entry. For example:   

Our baseline description is "Purchase of inventory (SKU #9999999)" but with our script we
have:

`begin   `
`string cash = "1000"; // Cash account`   
`string inventory = "1003"; //Inventory account`   
`decimal amt = register.getAmount(); // Amount of purchase`   
`decimal tax = register.getTax(); // Sales tax on inventory purchase`   
`string desc = getDescription; // Description of the ledger`   
``   
`decimal total = amt + tax; // Total amount sale + tax`   
``
`credit(total, cash);`   
`string cashDesc = desc + “ Credit the cash account”;`  
`ledger(C, total, cash, cashDesc); // Record in the ledger`   
`string invDesc = desc + “Debit inventory”;`   
`debit(total, inventory); // Debit the inventory account`   
`ledger(D, total, inventory, invDesc); //Record in the ledger`   
`end`    
