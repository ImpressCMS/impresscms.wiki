##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_db_IUtility
===============

Utility interface for all DB drivers




* Interface name: icms_db_IUtility
* Namespace:
* This is an **interface**






Methods
-------


### __construct

    mixed icms_db_IUtility::__construct()

Creates a new utility object



* Visibility: **public**




### splitSqlFile

    bool icms_db_IUtility::splitSqlFile(mixed ret, mixed sql)

Removes comment and splits large sql files into individual queries



* Visibility: **public**
* This method is **static**.


#### Arguments
* ret **mixed**
* sql **mixed**



### prefixQuery

    mixed icms_db_IUtility::prefixQuery(string query, string prefix)

add a prefix.'_' to all tablenames in a query



* Visibility: **public**
* This method is **static**.


#### Arguments
* query **string** - &lt;p&gt;valid SQL query string&lt;/p&gt;
* prefix **string** - &lt;p&gt;prefix to add to all table names&lt;/p&gt;



### checkSQL

    bool icms_db_IUtility::checkSQL(string sql)

Determine if the SQL string is safe



* Visibility: **public**
* This method is **static**.


#### Arguments
* sql **string**


