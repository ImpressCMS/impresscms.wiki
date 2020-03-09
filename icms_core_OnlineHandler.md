##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_core_OnlineHandler
===============

A handler for &quot;Who is Online?&quot; information




* Class name: icms_core_OnlineHandler
* Namespace:





Properties
----------


### $db

    private object $db

Database connection



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_core_OnlineHandler::__construct(mixed db)

Constructor



* Visibility: **public**


#### Arguments
* db **mixed**



### write

    bool icms_core_OnlineHandler::write(int uid, string uname, mixed time, string module, string ip)

Inserts online information into the database



* Visibility: **public**


#### Arguments
* uid **int** - &lt;p&gt;UID of the active user&lt;/p&gt;
* uname **string** - &lt;p&gt;Username&lt;/p&gt;
* time **mixed**
* module **string** - &lt;p&gt;Current module&lt;/p&gt;
* ip **string** - &lt;p&gt;User&#039;s IP adress&lt;/p&gt;



### destroy

    bool icms_core_OnlineHandler::destroy(int uid)

Delete online information for a user



* Visibility: **public**


#### Arguments
* uid **int** - &lt;p&gt;UID&lt;/p&gt;



### gc

    mixed icms_core_OnlineHandler::gc(int expire)

Garbage Collection

Delete all online information that has not been updated for a certain time

* Visibility: **public**


#### Arguments
* expire **int** - &lt;p&gt;Expiration time in seconds&lt;/p&gt;



### getAll

    \icms_db_criteria_Element[]|bool icms_core_OnlineHandler::getAll(\icms_db_criteria_Element|null criteria)

Get an array of online information



* Visibility: **public**


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)|null** - &lt;p&gt;Criteria&lt;/p&gt;



### getCount

    bool icms_core_OnlineHandler::getCount(\icms_db_criteria_Element criteria)

Count the number of online users



* Visibility: **public**


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria&lt;/p&gt;


