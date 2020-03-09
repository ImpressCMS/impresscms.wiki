##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
mod_system_Rating
===============

Rating object




* Class name: mod_system_Rating
* Namespace:
* Parent class: icms_ipf_Object





Properties
----------


### $_modulePlugin

    public mixed $_modulePlugin = \false





* Visibility: **public**


### ratingid

    public int ratingid

Rating ID



* Visibility: **public**


### dirname

    public string dirname

Module dirname



* Visibility: **public**


### item

    public string item

Item type



* Visibility: **public**


### itemid

    public int itemid

Item ID



* Visibility: **public**


### uid

    public int uid

User ID



* Visibility: **public**


### date

    public int date

Date



* Visibility: **public**


### rate

    public int rate

Rate



* Visibility: **public**


### name

    public string name

Name



* Visibility: **public**


Methods
-------


### __construct

    mixed mod_system_Rating::__construct(object handler)

Constructor for the ratings object



* Visibility: **public**


#### Arguments
* handler **object**



### getVar

    mixed mod_system_Rating::getVar(string key, string format)

Custom accessors for properties



* Visibility: **public**


#### Arguments
* key **string**
* format **string**



### name

    string mod_system_Rating::name()

Retrieve the username associated with a rating



* Visibility: **public**




### dirname

    string mod_system_Rating::dirname()

Accessor for the dirname property



* Visibility: **public**




### getItemList

    mixed mod_system_Rating::getItemList()

Enter description here .

..

* Visibility: **public**




### getItemValue

    string mod_system_Rating::getItemValue()

Retrieve the value of the rating as a link



* Visibility: **public**




### getRateValue

    int mod_system_Rating::getRateValue()

Accessor for the rate property



* Visibility: **public**




### getUnameValue

    string mod_system_Rating::getUnameValue()

Create a link to the user profile associated with the rating



* Visibility: **public**




### getModulePlugin

    mixed mod_system_Rating::getModulePlugin()

Enter description here .

..

* Visibility: **public**



