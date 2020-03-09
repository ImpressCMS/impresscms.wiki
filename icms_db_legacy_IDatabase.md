##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_db_legacy_IDatabase
===============

Standard interface for database classes




* Interface name: icms_db_legacy_IDatabase
* Namespace:
* This is an **interface**






Methods
-------


### setLogger

    mixed icms_db_legacy_IDatabase::setLogger(\icms_core_Logger logger)

assign a logger to the database



* Visibility: **public**


#### Arguments
* logger **[icms_core_Logger](icms_core_Logger)** - &lt;p&gt;reference to a logger object&lt;/p&gt;



### setPrefix

    mixed icms_db_legacy_IDatabase::setPrefix(string value)

set the prefix for tables in the database



* Visibility: **public**


#### Arguments
* value **string** - &lt;p&gt;table prefix&lt;/p&gt;



### prefix

    string icms_db_legacy_IDatabase::prefix(string tablename)

attach the prefix.'_' to a given tablename.

if tablename is empty, only prefix will be returned

* Visibility: **public**


#### Arguments
* tablename **string** - &lt;p&gt;tablename&lt;/p&gt;



### genId

    int icms_db_legacy_IDatabase::genId(string sequence)

generate an ID for a new row

This is for compatibility only. Will always return 0, because MySQL supports
autoincrement for primary keys.

* Visibility: **public**


#### Arguments
* sequence **string** - &lt;p&gt;name of the sequence from which to get the next ID&lt;/p&gt;



### fetchRow

    array icms_db_legacy_IDatabase::fetchRow(resource result)

Get a result row as an enumerated array



* Visibility: **public**


#### Arguments
* result **resource**



### fetchArray

    array icms_db_legacy_IDatabase::fetchArray(mixed result)

Fetch a result row as an associative array



* Visibility: **public**


#### Arguments
* result **mixed**



### fetchBoth

    array icms_db_legacy_IDatabase::fetchBoth(mixed result)

Fetch a result row as an associative array and numerical array



* Visibility: **public**


#### Arguments
* result **mixed**



### getInsertId

    int icms_db_legacy_IDatabase::getInsertId()

Get the ID generated from the previous INSERT operation



* Visibility: **public**




### getRowsNum

    int icms_db_legacy_IDatabase::getRowsNum(mixed result)

Get number of rows in result



* Visibility: **public**


#### Arguments
* result **mixed**



### getAffectedRows

    int icms_db_legacy_IDatabase::getAffectedRows()

Get number of affected rows



* Visibility: **public**




### close

    mixed icms_db_legacy_IDatabase::close()

Closes MySQL connection



* Visibility: **public**




### freeRecordSet

    bool icms_db_legacy_IDatabase::freeRecordSet(mixed result)

will free all memory associated with the result identifier result.



* Visibility: **public**


#### Arguments
* result **mixed**



### error

    string icms_db_legacy_IDatabase::error()

Returns the text of the error message from previous MySQL operation



* Visibility: **public**




### errno

    int icms_db_legacy_IDatabase::errno()

Returns the numerical value of the error message from previous MySQL operation



* Visibility: **public**




### quoteString

    string icms_db_legacy_IDatabase::quoteString(string str)

Returns escaped string text with single quotes around it to be safely stored in database



* Visibility: **public**


#### Arguments
* str **string** - &lt;p&gt;unescaped string text&lt;/p&gt;



### quote

    string icms_db_legacy_IDatabase::quote(mixed string)

Quotes a string for use in a query using mysql_real_escape_string.



* Visibility: **public**


#### Arguments
* string **mixed**



### queryF

    resource icms_db_legacy_IDatabase::queryF(string sql, int limit, int start)

perform a query on the database



* Visibility: **public**


#### Arguments
* sql **string** - &lt;p&gt;a valid MySQL query&lt;/p&gt;
* limit **int** - &lt;p&gt;number of records to return&lt;/p&gt;
* start **int** - &lt;p&gt;offset of first record to return&lt;/p&gt;



### getFieldName

    string icms_db_legacy_IDatabase::getFieldName(resource result, mixed offset)

Get field name



* Visibility: **public**


#### Arguments
* result **resource** - &lt;p&gt;query result&lt;/p&gt;
* offset **mixed**



### getFieldType

    string icms_db_legacy_IDatabase::getFieldType(resource result, int offset)

Get field type



* Visibility: **public**


#### Arguments
* result **resource** - &lt;p&gt;query result&lt;/p&gt;
* offset **int** - &lt;p&gt;numerical field index&lt;/p&gt;



### getFieldsNum

    int icms_db_legacy_IDatabase::getFieldsNum(resource result)

Get number of fields in result



* Visibility: **public**


#### Arguments
* result **resource** - &lt;p&gt;query result&lt;/p&gt;


