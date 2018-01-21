## Overview
Fetal allows the programmer to encapsulate the accounting transactions and allow them to change without effecting the core application. Currently, it is only written in Java but there are plans to expand it to other languages.   

## Setup
The Fetal libraries are designed to work with any database. The way this works is the 'FetalTransaction' class is an abstract class. Any database function (9 functions in all) will need to be overridden. Any function can be overridden if necessary. There are only a few commands but it can import more commands if need be. Most of the time, the commands will be debit, credit and ledger. Since the script is loaded at the time of execution (lazy load) it can be hot swapped with the next transaction executing the new script.

If your project is a maven project, you will need to install the fetal library in your local repository.  
`mvn install:install-file -Dfile=<path to fetal library> -DgroupId=com.ftl archiveId=fetal  -Dversion=<fetal version> -Dpackaging=jar`   

After the library is installed in your repository, you will need add the dependencies:   
`  	<dependency>`   
`   		<groupId>com.ftl</groupId>`   
`  		<artifactId>fetal</artifactId> `  
`  		<version>3.3.0</version>`   
`  	</dependency>`   
`  	<dependency>`   
`  		<groupId>org.mod4j.org.apache.commons</groupId>`   
`  		<artifactId>lang</artifactId>`   
`  		<version>2.1.0</version>`   
`  	</dependency>`   
`  	<dependency>`   
`  		<groupId>org.antlr</groupId>`   
`  		<artifactId>antlr4</artifactId>`   
`  		<version>4.5.2-1</version>`   
`  	</dependency>`  

 The next step is to create a class that extends the FetalTransaction class. For example;   
'public class TransactionService extends FetalTransaction'   

You will need to override any functions that access your database. This way, you can add any database that you wish. The library was developed using Spring and Hibernate. With Spring, the service class was extended, which called database functions in the dao classes (Spring doesn't like to have the dao extended because of it's proxy class).