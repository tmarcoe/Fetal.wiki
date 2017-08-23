## Starting a Transaction   
Before we start a transaction we must first create a class, which extends the FetalTransaction class and override any database function. For the sake of clarification, we will call our class 'TransactionService' but you can call the class any name you wish, as long as it extends the FetalTransaction class

The steps to start a transaction are as follows:   
1. Instantiate the TransactionService class (the class that extends FetalTransaction.class).   
2. Initialize the transaction and load properties file.   
3. Set the description for the ledger.   
4. Publish any variables you wish the transaction to operate on (this includes objects and DAO's).   
5. Load the transaction.   
6. Close the transaction.   

### Instantiate the transaction
This is done in the standard way – `new TransactionService();` 

### Initialize the transaction properties   
To initialize the transaction properties, you need to call 'initTransaction(propertiesUrl)', where 'propertiesUrl' is the URL that points to the fetal.properties file. This can be local to the application or in a URL on another computer, as long as it's accessible.
