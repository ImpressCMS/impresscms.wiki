##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_core_StopSpammer
===============

icms_core_StopSpammer object

This class is responsible for cross referencing register information with StopForumSpam.com API


* Class name: icms_core_StopSpammer
* Namespace:





Properties
----------


### $api_url

    private mixed $api_url





* Visibility: **private**


Methods
-------


### __construct

    mixed icms_core_StopSpammer::__construct()

Constructor



* Visibility: **public**




### checkForField

    bool icms_core_StopSpammer::checkForField(string field, string value)

Check the StopForumSpam API for a specific field (username, email or IP)



* Visibility: **public**


#### Arguments
* field **string** - &lt;p&gt;field to check&lt;/p&gt;
* value **string** - &lt;p&gt;value to validate&lt;/p&gt;



### badUsername

    bool icms_core_StopSpammer::badUsername(string username)

Check the StopForumSpam API for specified username



* Visibility: **public**


#### Arguments
* username **string** - &lt;p&gt;username to check&lt;/p&gt;



### badEmail

    bool icms_core_StopSpammer::badEmail(string email)

Check the StopForumSpam API for specified email



* Visibility: **public**


#### Arguments
* email **string** - &lt;p&gt;email to check&lt;/p&gt;



### badIP

    bool icms_core_StopSpammer::badIP(string ip)

Check the StopForumSpam API for specified IP



* Visibility: **public**


#### Arguments
* ip **string** - &lt;p&gt;ip to check&lt;/p&gt;


