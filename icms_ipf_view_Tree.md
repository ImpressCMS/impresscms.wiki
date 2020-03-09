##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_view_Tree
===============

icms_ipf_view_Tree base class

Base class representing a table for displaying icms_ipf_Object tree objects


* Class name: icms_ipf_view_Tree
* Namespace:
* Parent class: [icms_ipf_view_Table](icms_ipf_view_Table)





Properties
----------


### $_id

    protected mixed $_id





* Visibility: **protected**


### $_objectHandler

    protected mixed $_objectHandler





* Visibility: **protected**


### $_columns

    protected mixed $_columns





* Visibility: **protected**


### $_criteria

    protected mixed $_criteria





* Visibility: **protected**


### $_actions

    protected mixed $_actions





* Visibility: **protected**


### $_objects

    protected mixed $_objects = \false





* Visibility: **protected**


### $_aObjects

    protected mixed $_aObjects





* Visibility: **protected**


### $_custom_actions

    protected mixed $_custom_actions





* Visibility: **protected**


### $_sortsel

    protected mixed $_sortsel





* Visibility: **protected**


### $_ordersel

    protected mixed $_ordersel





* Visibility: **protected**


### $_limitsel

    protected mixed $_limitsel





* Visibility: **protected**


### $_filtersel

    protected mixed $_filtersel





* Visibility: **protected**


### $_filterseloptions

    protected mixed $_filterseloptions





* Visibility: **protected**


### $_filtersel2

    protected mixed $_filtersel2





* Visibility: **protected**


### $_filtersel2options

    protected mixed $_filtersel2options





* Visibility: **protected**


### $_filtersel2optionsDefault

    protected mixed $_filtersel2optionsDefault





* Visibility: **protected**


### $_tempObject

    protected mixed $_tempObject





* Visibility: **protected**


### $_tpl

    protected mixed $_tpl





* Visibility: **protected**


### $_introButtons

    protected mixed $_introButtons





* Visibility: **protected**


### $_quickSearch

    protected mixed $_quickSearch = \false





* Visibility: **protected**


### $_actionButtons

    protected mixed $_actionButtons = \false





* Visibility: **protected**


### $_head_css_class

    protected mixed $_head_css_class = bg3





* Visibility: **protected**


### $_hasActions

    protected mixed $_hasActions = \false





* Visibility: **protected**


### $_userSide

    protected mixed $_userSide = \false





* Visibility: **protected**


### $_printerFriendlyPage

    protected mixed $_printerFriendlyPage = \false





* Visibility: **protected**


### $_tableHeader

    protected mixed $_tableHeader = \false





* Visibility: **protected**


### $_tableFooter

    protected mixed $_tableFooter = \false





* Visibility: **protected**


### $_showActionsColumnTitle

    protected mixed $_showActionsColumnTitle = \true





* Visibility: **protected**


### $_isTree

    protected mixed $_isTree = \false





* Visibility: **protected**


### $_showFilterAndLimit

    protected mixed $_showFilterAndLimit = \true





* Visibility: **protected**


### $_enableColumnsSorting

    protected mixed $_enableColumnsSorting = \true





* Visibility: **protected**


### $_customTemplate

    protected mixed $_customTemplate = \false





* Visibility: **protected**


### $_withSelectedActions

    protected mixed $_withSelectedActions = array()





* Visibility: **protected**


Methods
-------


### __construct

    mixed icms_ipf_view_Table::__construct(\icms_ipf_Handler objectHandler, bool|\icms_db_criteria_Element criteria, string[] actions, bool userSide)

Constructor



* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* objectHandler **[icms_ipf_Handler](icms_ipf_Handler)** - &lt;p&gt;Handler&lt;/p&gt;
* criteria **bool|[bool](icms_db_criteria_Element)** - &lt;p&gt;Criteria&lt;/p&gt;
* actions **string[]** - &lt;p&gt;array representing the actions to offer&lt;/p&gt;
* userSide **bool** - &lt;p&gt;For user side?&lt;/p&gt;



### getChildrenOf

    array icms_ipf_view_Tree::getChildrenOf(mixed category_pid)

Get children objects given a specific category_pid



* Visibility: **public**


#### Arguments
* category_pid **mixed**



### createTableRow

    mixed icms_ipf_view_Tree::createTableRow(\icms_ipf_Object object, int level)

Create a row based on the item and children



* Visibility: **public**


#### Arguments
* object **icms_ipf_Object** - &lt;p&gt;@IPF object to use add to table row&lt;/p&gt;
* level **int** - &lt;p&gt;sub-level of the item&lt;/p&gt;



### createTableRows

    mixed icms_ipf_view_Table::createTableRows()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### fetchObjects

    mixed icms_ipf_view_Table::fetchObjects(\unknown_type debug)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* debug **unknown_type**



### __get

    mixed icms_ipf_view_Table::__get(string name)

Magic getter to make some variables for class read-only from outside



* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* name **string** - &lt;p&gt;Variable name&lt;/p&gt;



### addActionButton

    mixed icms_ipf_view_Table::addActionButton(op, caption, text)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* op **mixed**
* caption **mixed**
* text **mixed**



### addColumn

    mixed icms_ipf_view_Table::addColumn(columnObj)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* columnObj **mixed**



### addIntroButton

    mixed icms_ipf_view_Table::addIntroButton(name, location, value)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* name **mixed**
* location **mixed**
* value **mixed**



### addPrinterFriendlyLink

    mixed icms_ipf_view_Table::addPrinterFriendlyLink()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### addQuickSearch

    mixed icms_ipf_view_Table::addQuickSearch(fields, caption)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* fields **mixed**
* caption **mixed**



### addHeader

    mixed icms_ipf_view_Table::addHeader(\unknown_type content)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* content **unknown_type**



### addFooter

    mixed icms_ipf_view_Table::addFooter(content)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* content **mixed**



### addDefaultIntroButton

    mixed icms_ipf_view_Table::addDefaultIntroButton(caption)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* caption **mixed**



### addCustomAction

    mixed icms_ipf_view_Table::addCustomAction(method)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* method **mixed**



### setDefaultSort

    mixed icms_ipf_view_Table::setDefaultSort(default_sort)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* default_sort **mixed**



### getDefaultSort

    mixed icms_ipf_view_Table::getDefaultSort()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### setDefaultOrder

    mixed icms_ipf_view_Table::setDefaultOrder(\unknown_type default_order)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* default_order **unknown_type**



### getDefaultOrder

    mixed icms_ipf_view_Table::getDefaultOrder()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### addWithSelectedActions

    mixed icms_ipf_view_Table::addWithSelectedActions(actions)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* actions **mixed**



### addFilter

    mixed icms_ipf_view_Table::addFilter(string key, string method, mixed default)

Adding a filter in the table



* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* key **string** - &lt;p&gt;key to the field that will be used for sorting&lt;/p&gt;
* method **string** - &lt;p&gt;method of the handler that will be called to populate the options when this filter is selected&lt;/p&gt;
* default **mixed**



### setDefaultFilter

    mixed icms_ipf_view_Table::setDefaultFilter(default_filter)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* default_filter **mixed**



### isForUserSide

    mixed icms_ipf_view_Table::isForUserSide()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### setCustomTemplate

    mixed icms_ipf_view_Table::setCustomTemplate(template)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* template **mixed**



### setSortOrder

    mixed icms_ipf_view_Table::setSortOrder()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### setTableId

    mixed icms_ipf_view_Table::setTableId(id)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* id **mixed**



### setObjects

    mixed icms_ipf_view_Table::setObjects(objects)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* objects **mixed**



### getDefaultFilter

    mixed icms_ipf_view_Table::getDefaultFilter()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### getFiltersArray

    mixed icms_ipf_view_Table::getFiltersArray()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### setDefaultFilter2

    mixed icms_ipf_view_Table::setDefaultFilter2(\unknown_type default_filter2)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* default_filter2 **unknown_type**



### getDefaultFilter2

    mixed icms_ipf_view_Table::getDefaultFilter2()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### getFilters2Array

    mixed icms_ipf_view_Table::getFilters2Array()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### renderOptionSelection

    mixed icms_ipf_view_Table::renderOptionSelection(limitsArray, params_of_the_options_sel)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* limitsArray **mixed**
* params_of_the_options_sel **mixed**



### getLimitsArray

    mixed icms_ipf_view_Table::getLimitsArray()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### getObjects

    mixed icms_ipf_view_Table::getObjects()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### hideActionColumnTitle

    mixed icms_ipf_view_Table::hideActionColumnTitle()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### hideFilterAndLimit

    mixed icms_ipf_view_Table::hideFilterAndLimit()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### getOrdersArray

    mixed icms_ipf_view_Table::getOrdersArray()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### renderD

    mixed icms_ipf_view_Table::renderD()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### renderForPrint

    mixed icms_ipf_view_Table::renderForPrint()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### render

    mixed icms_ipf_view_Table::render(fetchOnly, debug)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* fetchOnly **mixed**
* debug **mixed**



### disableColumnsSorting

    mixed icms_ipf_view_Table::disableColumnsSorting()





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)




### fetch

    mixed icms_ipf_view_Table::fetch(debug)





* Visibility: **public**
* This method is defined by [icms_ipf_view_Table](icms_ipf_view_Table)


#### Arguments
* debug **mixed**


