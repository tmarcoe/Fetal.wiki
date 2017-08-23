## Overview   
Fetal allows the programmer to encapsulate the accounting transactions and allow them to change without effecting the core application. Currently, it is only written in Java but there are plans to expand it to other languages.   

## Setup   
The Fetal libraries are designed to work with any database. The way this works is the 'FetalTransaction' class is an abstract class. Any database function (9 functions in all) will need to be overridden. Any function can be overridden if necessary. There are only a few commands but it can import more commands if need be. Most of the time, the commands will
be debit, credit and ledger. Since the script is loaded at the time of execution (lazy load) it can be hot swapped with the next transaction executing the new script.   

## Properties File   
The properties file and location are passed in when the developer initializes a transaction. By convention, the properties file is fetal.properties but the name and URL can be anything. Here are the property names and meanings.
_(fetal.properties)_
transactionUrl – URL to transactions   
couponUrl - URL to coupon transactions   
blockUrl - URL to decision blocks   
mapPath - URL to map file   
mapPathOut - Path to map file   
quarantinePath - path to quarantine directory   
transPath - Path to transactions   
couponPatth – Path to coupon transactions   
blockPath – Path to decision blocks   
