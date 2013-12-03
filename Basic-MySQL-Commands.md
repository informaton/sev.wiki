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


Some of the material in this page comes from Robin Nixon, "Learning PHP, MySQL & JavaScript", O'Reilly, 2009.