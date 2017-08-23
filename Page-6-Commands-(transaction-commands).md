# Commands   
## Transaction Commands   
### begin   
The 'begin' command defines the beginning of the transaction. Every transaction must start with 'begin'.   

### end
This command commits the transaction. If end is not called, no updates will remain in the database.   

## Accounting Commands   
### credit(amount, accountNum)
The 'credit' command credits the amount defined by amount from the account defined by account. The account record should contain a flag that tells the application that it's a debit normal account in order to make a credit will decrease the amount. 
  
### debit(amount, accountNum)
The 'debit' command debits the amount defined by amount from the account defined by account. The account record should contain a flag that tells the application that it's a debit normal account in order to make a debit will increase the amount.   

### ledger('D' | 'C', amount, accountNum, ledgerDescription)
Each entry needs to be posted to a journal. The 'ledger' command takes 4 arguments;   
1.'C' or 'D' determines whether the ledger entry will be a debit or a credit.   
2.is the amount to be posted.   
3.is the account number.   
4.is the description that goes in the ledger record. (see getDescription)   

### getBalance( accountNum)   
The 'getBalance' command gets the balance of the account, referred to by accountNum.   

### getDescription   
The 'getDescription' command gets a baseline description that can be used when posting the financial transactions.   