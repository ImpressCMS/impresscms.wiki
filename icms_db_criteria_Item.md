##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_db_criteria_Item
===============

A single criteria

Abstract base class should never be instantiated directly.


* Class name: icms_db_criteria_Item
* Namespace:
* Parent class: [icms_db_criteria_Element](icms_db_criteria_Element)





Properties
----------


### $prefix

    public string $prefix

Prefix for column



* Visibility: **public**


### $function

    public string $function

Function used for column



* Visibility: **public**


### $column

    public string $column

Column name



* Visibility: **public**


### $operator

    public string $operator

Operator used in comparision



* Visibility: **public**


### $value

    public mixed $value = \null

Value used in comparision



* Visibility: **public**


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
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)




### render

    mixed icms_db_criteria_Element::render()

Render the criteria element



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)




### renderLdap

    string icms_db_criteria_Item::renderLdap()

Generate an LDAP filter from criteria



* Visibility: **public**




### renderWhere

    string icms_db_criteria_Item::renderWhere()

Make a SQL "WHERE" clause



* Visibility: **public**




### setSort

    mixed icms_db_criteria_Element::setSort(string sort)





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)


#### Arguments
* sort **string**



### getSort

    string icms_db_criteria_Element::getSort()





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)




### setOrder

    mixed icms_db_criteria_Element::setOrder(string order)





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)


#### Arguments
* order **string**



### getOrder

    string icms_db_criteria_Element::getOrder()





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)




### setLimit

    mixed icms_db_criteria_Element::setLimit(int limit)





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)


#### Arguments
* limit **int**



### getLimit

    int icms_db_criteria_Element::getLimit()





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)




### setStart

    mixed icms_db_criteria_Element::setStart(int start)





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)


#### Arguments
* start **int**



### getStart

    int icms_db_criteria_Element::getStart()





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)




### setGroupby

    mixed icms_db_criteria_Element::setGroupby(string group)





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)


#### Arguments
* group **string**



### getGroupby

    string icms_db_criteria_Element::getGroupby()





* Visibility: **public**
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)



