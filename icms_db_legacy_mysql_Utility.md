##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_db_legacy_mysql_Utility
===============

Provide some utility methods for databases




* Class name: icms_db_legacy_mysql_Utility
* Namespace:
* This class implements: [icms_db_IUtility](icms_db_IUtility)






Methods
-------


### __construct

    mixed icms_db_IUtility::__construct()

Creates a new utility object



* Visibility: **public**
* This method is defined by [icms_db_IUtility](icms_db_IUtility)




### splitMySqlFile

    bool icms_db_legacy_mysql_Utility::splitMySqlFile(mixed ret, mixed sql)

Function from phpMyAdmin (http://phpwizard.net/projects/phpMyAdmin/)

Removes comment and splits large sql files into individual queries

Last revision: September 23, 2001 - gandon

* Visibility: **public**
* This method is **static**.


#### Arguments
* ret **mixed**
* sql **mixed**



### splitSqlFile

    bool icms_db_IUtility::splitSqlFile(mixed ret, mixed sql)

Removes comment and splits large sql files into individual queries



* Visibility: **public**
* This method is **static**.
* This method is defined by [icms_db_IUtility](icms_db_IUtility)


#### Arguments
* ret **mixed**
* sql **mixed**



### prefixQuery

    mixed icms_db_IUtility::prefixQuery(string query, string prefix)

add a prefix.'_' to all tablenames in a query



* Visibility: **public**
* This method is **static**.
* This method is defined by [icms_db_IUtility](icms_db_IUtility)


#### Arguments
* query **string** - &lt;p&gt;valid SQL query string&lt;/p&gt;
* prefix **string** - &lt;p&gt;prefix to add to all table names&lt;/p&gt;



### checkSQL

    bool icms_db_IUtility::checkSQL(string sql)

Determine if the SQL string is safe



* Visibility: **public**
* This method is **static**.
* This method is defined by [icms_db_IUtility](icms_db_IUtility)


#### Arguments
* sql **string**


