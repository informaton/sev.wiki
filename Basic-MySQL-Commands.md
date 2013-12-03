This page assumes you know how to access MySQL in your preferred operating system. In MATLAB, MySQL is accessed through the mym.m function, so all the commands described below will be in the form 
> mym('COMMAND')

Otherwise, all commands are identical no matter which OS you use.
# Summary of Database Terms

The main terms you need to acquaint yourself with for now are:

**Database**
* The overall container for a collection of MySQL data

**Table**
* A subcontainer within a database that stores the actual data

**Row**
* A single record within a table, which may contain several fields

**Column** 
* The name of a field within a row.

Common commands

Before we start, note that typically, MySQL commands end with a semicolon. In the mYm MATLAB interface, you don't have to do this, but you can issue multiple commands separated with semicolons to execute them as a batch.

SQL commands and keywords are not case-sensitive, therefore CREATE, create, and cReAtE all mean the same thing. The recommended style is to use UPPERCASE.

Table names are case-sensitive on Linux and Mac OS X, but not so for Windows. Therefore, it is recommended to use lowercase for tables.

## Creating a database

Let's create a database called _books_.
>CREATE DATABASE books;

Note that if you are working inside the WSC_DB database in the SEV or in any situation where you are a single user with access to a single database that was created for you, you cannot create a database or users. In that case, skip to the section "Creating a table."

After creating the database, we want to work with it:

>USE books;

We should see the message "Database changed".

## Creating users

Creating a user gives the database administrator power to restrict permissions on what can be done to which database. It is done by issuing the GRANT command, which takes the following form:

>GRANT PRIVILEGES ON database.object TO 'username@hostname' IDENTIFIED BY 'password';

Examples:

>mym(['GRANT ALL ON ',dbStruct.name,'.* TO ''',dbStruct.user,'''@''localhost'' IDENTIFIED BY ''',dbStruct.password,'''']);

>GRANT ALL ON books.* TO bookworm@localhost IDENTIFIED BY bookpass;

So what this does is create a user "bookworm" who can access the _books_ database and all its objects using the password _bookpass_. If we wanted to restrict bookworm's access to just one object in books, then we would put books.object instead of an asterisk. We can also omit "localhost" because it is the default hostname.

Note that you can only grant privileges that you yourself have, and you must also have the privilege to issue GRANT commands.

## Creating a table

Now let us create a table. First USE the database you want to use.

>USE books;

Then issue a command like this:
> mym('CREATE TABLE classics(author VARCHAR(128), title VARCHAR(128), type VARCHAR(16), year CHAR(4)) ENGINE MyISAM');

>mym(['CREATE TABLE IF NOT EXISTS ',TableName,'('...  
                'PatStudyKey SMALLINT UNSIGNED NOT NULL',...  
                ', DetectorID TINYINT (3) UNSIGNED NOT NULL'...  
                ', Start_sample INTEGER UNSIGNED NOT NULL',...  
                ', Stop_sample INTEGER UNSIGNED NOT NULL',...  
                ', Duration_seconds REAL UNSIGNED NOT NULL',...  
                ', Epoch SMALLINT UNSIGNED NOT NULL',...  
                ', Stage ENUM(''0'',''1'',''2'',''3'',''4'',''5'',''6'',''7'')',...  
                ', Cycle TINYINT UNSIGNED DEFAULT 1',...  
                ', Params BLOB DEFAULT NULL',...  
                ', KEY (DetectorID)',...  
                ', PRIMARY KEY (PatStudyKey,DetectorID,Start_sample))']);  


Some of the material in this page comes from Robin Nixon, "Learning PHP, MySQL & JavaScript", O'Reilly, 2009.