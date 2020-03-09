##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_db_criteria_Element
===============

A criteria (grammar?) for a database query.

Abstract base class should never be instantiated directly.


* Class name: icms_db_criteria_Element
* Namespace:
* This is an **abstract** class





Properties
----------


### $order

    public string $order = ASC

Sort order



* Visibility: **public**


### $sort

    public string $sort





* Visibility: **public**


### $limit

    public int $limit

Number of records to retrieve



* Visibility: **public**


### $start

    public int $start

Offset of first record



* Visibility: **public**


### $groupby

    public string $groupby





* Visibility: **public**


Methods
-------


### __construct

    mixed icms_db_criteria_Element::__construct()

Constructor



* Visibility: **public**




### render

    mixed icms_db_criteria_Element::render()

Render the criteria element



* Visibility: **public**
* This method is **abstract**.




### setSort

    mixed icms_db_criteria_Element::setSort(string sort)





* Visibility: **public**


#### Arguments
* sort **string**



### getSort

    string icms_db_criteria_Element::getSort()





* Visibility: **public**




### setOrder

    mixed icms_db_criteria_Element::setOrder(string order)





* Visibility: **public**


#### Arguments
* order **string**



### getOrder

    string icms_db_criteria_Element::getOrder()





* Visibility: **public**




### setLimit

    mixed icms_db_criteria_Element::setLimit(int limit)





* Visibility: **public**


#### Arguments
* limit **int**



### getLimit

    int icms_db_criteria_Element::getLimit()





* Visibility: **public**




### setStart

    mixed icms_db_criteria_Element::setStart(int start)





* Visibility: **public**


#### Arguments
* start **int**



### getStart

    int icms_db_criteria_Element::getStart()





* Visibility: **public**




### setGroupby

    mixed icms_db_criteria_Element::setGroupby(string group)





* Visibility: **public**


#### Arguments
* group **string**



### getGroupby

    string icms_db_criteria_Element::getGroupby()





* Visibility: **public**



