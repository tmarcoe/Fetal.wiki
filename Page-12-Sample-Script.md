Sample script:   

`// Internet sales`   
`begin`   
`mapFile: "accounts.xml";`   
`string cash = "Cash Account"; // Cash account`   
`string sales = "Sales Account"; // Sales account`   
`string taxAcc = "Tax Account"; // Sales Tax account`   
`string shipAcc = "Shipping Charges"; // Shipping Account`   
`decimal amt = register.getAmount(); // Amount without tax`   
`amt += register.getAddedCharges();`   
`decimal tax = register.getTax(); // Sales tax`   
`decimal shipping = register.getShipCharges();`   
`decimal total = amt + tax; // Amount + tax`   
`total += shipping; //add shipping`   
`string desc = getDescription;`   
`string cashDesc = desc + " total with tax";`   
`string salesDesc = desc + " without tax";`   
`string taxDesc = desc + " tax";`   
`string shipDesc = desc + " Shipping";`   
`debit(total, cash); // Debit Cash`   
`ledger(D, total, cash, cashDesc); // Ledger it`   
`credit(amt, sales); // Credit sales the amount`   
`ledger(C, amt, sales, salesDesc); // Ledger it`   
`credit(tax, taxAcc); // Credit tax`   
`ledger(C, tax, taxAcc, taxDesc); // Ledger it`   
`credit(shipping,shipAcc);`    
`ledger(C, shipping, shipAcc, shipDesc);`   
`end`   