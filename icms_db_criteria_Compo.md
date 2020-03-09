##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_db_criteria_Compo
===============

Collection of multiple criteria elements

Abstract base class should never be instantiated directly.


* Class name: icms_db_criteria_Compo
* Namespace:
* Parent class: [icms_db_criteria_Element](icms_db_criteria_Element)





Properties
----------


### $criteriaElements

    public \icms_db_criteria_Element[] $criteriaElements = array()

The elements of the collection



* Visibility: **public**


### $conditions

    public array $conditions = array()

Conditions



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




### add

    object icms_db_criteria_Compo::add(object criteriaElement, string condition)

Add an element



* Visibility: **public**


#### Arguments
* criteriaElement **object**
* condition **string**



### render

    mixed icms_db_criteria_Element::render()

Render the criteria element



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_db_criteria_Element](icms_db_criteria_Element)




### renderWhere

    string icms_db_criteria_Compo::renderWhere()

Make the criteria into a SQL "WHERE" clause



* Visibility: **public**




### renderLdap

    string icms_db_criteria_Compo::renderLdap()

Generate an LDAP filter from criteria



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



