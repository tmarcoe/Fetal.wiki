### Publish any variables you want the transaction to operate on   
Any transaction needs data coming in to operate on. To get data into the transaction, use the 'publish' command. The format is as follows:   
'publish(name, type, value)'   
Where name is the a string that passes the variable name, type is an enum VariableType and
has the following values:   
* VariableType.DECIMAL – for floating point numbers (internally it's a double).   
* VariableType.NUMBER – for integers (internally it's a long).   
* VariableType.BOOLEAN – for Boolean variables.   
* VariableType.STRING – for character strings.   
* VariableType.DATE – for date objects.   
* VariableType.OBJECT – this is used to import objects into the transaction.   
* VariableType.DAO – this is used to get DAO's (data access objects) into the transaction.   
The 'value' is the value of the variable.   
### Load the transaction
This is done with the command 'loadRule(ruleName)' where 'ruleName' is the file name that contains the transaction script.   
### Close the transaction
This is done at the very last. It clears out the variables and the alias map to ready the transaction object for the next transaction. This is necessary when the Fetal engine stays alive, like in the case of Spring framework, where the TransactionService is autowired.   