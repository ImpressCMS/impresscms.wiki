##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
mod_system_BlocksHandler
===============

System Block Configuration Object Handler Class

This class is an abstract class of handler classes that are responsible for providing
data access mechanisms to the data source of its corresponsing data objects


* Class name: mod_system_BlocksHandler
* Namespace:
* Parent class: [icms_view_block_Handler](icms_view_block_Handler)





Properties
----------


### $block_positions

    private mixed $block_positions





* Visibility: **private**


### $modules_name

    private mixed $modules_name





* Visibility: **private**


### $_loadedItems

    protected array $_loadedItems = array()

Loaded items cache



* Visibility: **protected**
* This property is **static**.


### $cached_fields

    protected mixed $cached_fields = array()





* Visibility: **protected**
* This property is **static**.


### $_itemname

    public string $_itemname

The name of the IPF object



* Visibility: **public**


### $table

    public string $table

Name of the table use to store objects linked with this handler

Note that the name of the table needs to be free of the database prefix.
For example "smartsection_categories"

* Visibility: **public**


### $keyName

    public string $keyName

Name of the table key that uniquely identify each object

For example : "categoryid"

* Visibility: **public**


### $className

    public string $className

Name of the class derived from object and which this handler is handling

Note that this string needs to be lowercase

For example : "smartsectioncategory"

* Visibility: **public**


### $identifierName

    public string $identifierName

Name of the field which properly identify the object

For example : "name" (this will be the category's name)

* Visibility: **public**


### $summaryName

    public string $summaryName

Name of the field which will be use as a summary for the object

For example : "summary"

* Visibility: **public**


### $_page

    public string $_page

Page name use to basically manage and display the object

This page needs to be the same in user side and admin side

For example category.php - we will deduct smartsection/category.php as well as smartsection/admin/category.php

* Visibility: **public**


### $_modulePath

    public string $_modulePath

Full path of the module using this object

<code>ICMS_URL . "/modules/smartsection/"</code>

* Visibility: **public**


### $_moduleUrl

    public string $_moduleUrl

Module URL



* Visibility: **public**


### $_moduleName

    public string $_moduleName

The name of the module for the object



* Visibility: **public**


### $uploadEnabled

    public bool $uploadEnabled = \false

Is upload enabled?



* Visibility: **public**


### $_uploadUrl

    public string $_uploadUrl

Upload URL



* Visibility: **public**


### $_uploadPath

    public string $_uploadPath

Upload Path



* Visibility: **public**


### $_allowedMimeTypes

    public array $_allowedMimeTypes = []

Allowed mimetypes



* Visibility: **public**


### $_maxFileSize

    public int $_maxFileSize = 1000000

Max allowed file size for upload



* Visibility: **public**


### $_maxWidth

    public int $_maxWidth = 500

Max allowed width for file upload



* Visibility: **public**


### $_maxHeight

    public int $_maxHeight = 500

Max file height for upload



* Visibility: **public**


### $highlightFields

    public array $highlightFields = array()

What fields to highlight?



* Visibility: **public**


### $visibleColumns

    public array $visibleColumns = array()

What columns should be viisble.

Empty array means all.

* Visibility: **public**


### $eventArray

    public array $eventArray = array()

Array containing the events name and functions



* Visibility: **public**


### $permissionsArray

    public array $permissionsArray = array()

Array containing the permissions that this handler will manage on the objects



* Visibility: **public**


### $generalSQL

    public string $generalSQL

Some SQL that will be used as base for all operations for this handler



* Visibility: **public**


### $_eventHooks

    public array $_eventHooks = array()

Events hooks



* Visibility: **public**


### $_disabledEvents

    public array $_disabledEvents = array()

Disabled events



* Visibility: **public**


### $debugMode

    public bool $debugMode = \false

Is debug mode?



* Visibility: **public**


### $db

    public \icms_db_legacy_Database $db

holds referenced



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_core_ObjectHandler::__construct(\icms_db_legacy_Database db)

called from child classes only



* Visibility: **public**
* This method is defined by [icms_core_ObjectHandler](icms_core_ObjectHandler)


#### Arguments
* db **icms_db_legacy_Database** - &lt;p&gt;reference to db&lt;/p&gt;



### getVisibleStatusArray

    mixed mod_system_BlocksHandler::getVisibleStatusArray()





* Visibility: **public**




### getBlockPositionArray

    mixed mod_system_BlocksHandler::getBlockPositionArray()





* Visibility: **public**




### getContentTypeArray

    mixed mod_system_BlocksHandler::getContentTypeArray()





* Visibility: **public**




### getBlockCacheTimeArray

    mixed mod_system_BlocksHandler::getBlockCacheTimeArray()





* Visibility: **public**




### getModulesArray

    mixed mod_system_BlocksHandler::getModulesArray(mixed full)





* Visibility: **public**


#### Arguments
* full **mixed**



### getModuleName

    mixed mod_system_BlocksHandler::getModuleName(mixed mid)





* Visibility: **public**


#### Arguments
* mid **mixed**



### getModuleDirname

    mixed mod_system_BlocksHandler::getModuleDirname(mixed mid)





* Visibility: **public**


#### Arguments
* mid **mixed**



### upWeight

    mixed mod_system_BlocksHandler::upWeight(mixed bid)





* Visibility: **public**


#### Arguments
* bid **mixed**



### downWeight

    mixed mod_system_BlocksHandler::downWeight(mixed bid)





* Visibility: **public**


#### Arguments
* bid **mixed**



### changeVisible

    mixed mod_system_BlocksHandler::changeVisible(mixed bid)





* Visibility: **public**


#### Arguments
* bid **mixed**



### beforeSave

    bool mod_system_BlocksHandler::beforeSave(object obj)

BeforeSave event

Event automatically triggered by IcmsPersistable Framework before the object is inserted or updated
We also need to do the transformation in case of an insert to handle cloned blocks with options

* Visibility: **public**


#### Arguments
* obj **object** - &lt;p&gt;Systemblocks object&lt;/p&gt;



### getBlockPositions

    array icms_view_block_Handler::getBlockPositions(bool full)

getBlockPositions



* Visibility: **public**
* This method is defined by [icms_view_block_Handler](icms_view_block_Handler)


#### Arguments
* full **bool**



### getByModule

    array icms_view_block_Handler::getByModule(\unknown_type mid, bool asObject)

getByModule



* Visibility: **public**
* This method is defined by [icms_view_block_Handler](icms_view_block_Handler)


#### Arguments
* mid **unknown_type**
* asObject **bool**



### getAllBlocks

    array icms_view_block_Handler::getAllBlocks(string rettype, string side, bool visible, string orderby, bool isactive)

getAllBlocks



* Visibility: **public**
* This method is defined by [icms_view_block_Handler](icms_view_block_Handler)


#### Arguments
* rettype **string**
* side **string**
* visible **bool**
* orderby **string**
* isactive **bool**



### get

    mixed icms_core_ObjectHandler::get(int int_id)

gets a value object



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_core_ObjectHandler](icms_core_ObjectHandler)


#### Arguments
* int_id **int**



### getAllByGroupModule

    \unknown icms_view_block_Handler::getAllByGroupModule(\unknown_type groupid, \unknown_type module_id, \unknown_type toponlyblock, \unknown_type visible, \unknown_type orderby, \unknown_type isactive)

getAllByGroupModule gets all blocks visible on a page, based on group permissions



* Visibility: **public**
* This method is defined by [icms_view_block_Handler](icms_view_block_Handler)


#### Arguments
* groupid **unknown_type**
* module_id **unknown_type**
* toponlyblock **unknown_type**
* visible **unknown_type**
* orderby **unknown_type**
* isactive **unknown_type**



### getMultiple

    mixed icms_view_block_Handler::getMultiple(array blockids)

Get block data for multiple block ids



* Visibility: **private**
* This method is defined by [icms_view_block_Handler](icms_view_block_Handler)


#### Arguments
* blockids **array**



### getNonGroupedBlocks

    \unknown icms_view_block_Handler::getNonGroupedBlocks(\unknown_type module_id, \unknown_type toponlyblock, \unknown_type visible, \unknown_type orderby, \unknown_type isactive)

getNonGroupedBlocks



* Visibility: **public**
* This method is defined by [icms_view_block_Handler](icms_view_block_Handler)


#### Arguments
* module_id **unknown_type**
* toponlyblock **unknown_type**
* visible **unknown_type**
* orderby **unknown_type**
* isactive **unknown_type**



### insert

    mixed icms_core_ObjectHandler::insert(object object)

insert/update object



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_core_ObjectHandler](icms_core_ObjectHandler)


#### Arguments
* object **object**



### getCountSimilarBlocks

    mixed icms_view_block_Handler::getCountSimilarBlocks(mixed moduleId, mixed funcNum, mixed showFunc)





* Visibility: **public**
* This method is defined by [icms_view_block_Handler](icms_view_block_Handler)


#### Arguments
* moduleId **mixed**
* funcNum **mixed**
* showFunc **mixed**



### addEventHook

    mixed icms_ipf_Handler::addEventHook(\str event, \str method)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* event **str**
* method **str**



### addPermission

    mixed icms_ipf_Handler::addPermission(string perm_name, string caption, string description)

Add a permission that this handler will manage for its objects

Example : $this->addPermission('view', _AM_SSHOP_CAT_PERM_READ, _AM_SSHOP_CAT_PERM_READ_DSC);

* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* perm_name **string** - &lt;p&gt;name of the permission&lt;/p&gt;
* caption **string** - &lt;p&gt;caption of the control that will be displayed in the form&lt;/p&gt;
* description **string** - &lt;p&gt;description of the control that will be displayed in the form&lt;/p&gt;



### setGrantedObjectsCriteria

    mixed icms_ipf_Handler::setGrantedObjectsCriteria(\obj criteria, \str perm_name)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* criteria **obj**
* perm_name **str**



### getCalculatedInfo

    array icms_ipf_Handler::getCalculatedInfo(array field_func, \icms_db_criteria_Element criteria, bool debug)

Runs precalculated info



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* field_func **array**
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)**
* debug **bool**



### getObjectsD

    array icms_ipf_Handler::getObjectsD(\icms_db_criteria_Element criteria, bool id_as_key, bool as_object, mixed sql)

retrieve objects with debug mode - so will show the query



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria conditions to be met&lt;/p&gt;
* id_as_key **bool** - &lt;p&gt;use the ID as key for the array?&lt;/p&gt;
* as_object **bool** - &lt;p&gt;return an array of objects?&lt;/p&gt;
* sql **mixed**



### getObjects

    array icms_ipf_Handler::getObjects(\icms_db_criteria_Element criteria, bool id_as_key, bool as_object, mixed sql, mixed debug)

retrieve objects from the database



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria conditions to be met&lt;/p&gt;
* id_as_key **bool** - &lt;p&gt;use the ID as key for the array?&lt;/p&gt;
* as_object **bool** - &lt;p&gt;return an array of objects?&lt;/p&gt;
* sql **mixed**
* debug **mixed**



### getFields

    string icms_ipf_Handler::getFields(bool getcurrent, bool forSQL)

Gets all fields for SQL



* Visibility: **protected**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* getcurrent **bool** - &lt;p&gt;Get current fields&lt;/p&gt;
* forSQL **bool** - &lt;p&gt;Returns fields result as for SQL&lt;/p&gt;



### convertResultSet

    array icms_ipf_Handler::convertResultSet(object result, bool id_as_key, bool as_object)

Convert a database resultset to a returnable array



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* result **object** - &lt;p&gt;database resultset&lt;/p&gt;
* id_as_key **bool** - &lt;ul&gt;
&lt;li&gt;should NOT be used with joint keys&lt;/li&gt;
&lt;/ul&gt;
* as_object **bool**



### convertResultSet_RAWWithKey

    mixed icms_ipf_Handler::convertResultSet_RAWWithKey(mixed result, mixed key)





* Visibility: **protected**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* result **mixed**
* key **mixed**



### convertResultSet_RAW

    mixed icms_ipf_Handler::convertResultSet_RAW(mixed result)





* Visibility: **protected**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* result **mixed**



### convertResultSet_ObjectWithKey

    mixed icms_ipf_Handler::convertResultSet_ObjectWithKey(mixed result, mixed key, mixed as_object)





* Visibility: **protected**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* result **mixed**
* key **mixed**
* as_object **mixed**



### getSkipKeys

    array icms_ipf_Handler::getSkipKeys()

Get array with keys for skipping



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)




### getImageUrl

    mixed icms_ipf_Handler::getImageUrl()





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)




### getImagePath

    mixed icms_ipf_Handler::getImagePath()





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)




### convertResultSet_Object

    mixed icms_ipf_Handler::convertResultSet_Object(mixed result, mixed as_object)





* Visibility: **protected**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* result **mixed**
* as_object **mixed**



### getD

    \icms_ipf_Object|bool icms_ipf_Handler::getD(string|float|int id, bool as_object)

retrieve object



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* id **string|float|int** - &lt;p&gt;ID of the object - or array of ids for joint keys. Joint keys MUST be given in the same order as in the constructor&lt;/p&gt;
* as_object **bool** - &lt;p&gt;whether to return an object or an array&lt;/p&gt;



### create

    mixed icms_core_ObjectHandler::create()

creates a new object



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_core_ObjectHandler](icms_core_ObjectHandler)




### getListD

    array icms_ipf_Handler::getListD(object criteria, int limit, int start)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* criteria **object**
* limit **int**
* start **int**



### getList

    array icms_ipf_Handler::getList(\icms_db_criteria_Element criteria, int limit, int start, mixed debug)

Retrieve a list of objects as arrays - DON'T USE WITH JOINT KEYS



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria conditions to be met&lt;/p&gt;
* limit **int** - &lt;p&gt;Max number of objects to fetch&lt;/p&gt;
* start **int** - &lt;p&gt;Which record to start at&lt;/p&gt;
* debug **mixed**



### getCustomList

    array icms_ipf_Handler::getCustomList(string keyName, string keyValue, \icms_db_criteria_Element criteria, int limit, int start, bool debug)

Retrieve a list of objects as arrays - DON'T USE WITH JOINT KEYS



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* keyName **string** - &lt;p&gt;Key name&lt;/p&gt;
* keyValue **string** - &lt;p&gt;Key value&lt;/p&gt;
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria conditions to be met&lt;/p&gt;
* limit **int** - &lt;p&gt;Max number of objects to fetch&lt;/p&gt;
* start **int** - &lt;p&gt;Which record to start at&lt;/p&gt;
* debug **bool** - &lt;p&gt;Debug mode?&lt;/p&gt;



### getIdentifierName

    mixed icms_ipf_Handler::getIdentifierName(bool withprefix)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* withprefix **bool**



### insertD

    mixed icms_ipf_Handler::insertD(\obj obj, bool force, bool checkObject, bool debug)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* obj **obj**
* force **bool**
* checkObject **bool**
* debug **bool**



### save

    bool icms_ipf_Handler::save(mixed obj_instances, bool force)

Saves one or many items



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* obj_instances **mixed**
* force **bool** - &lt;p&gt;Force saving?&lt;/p&gt;



### executeEvent

    mixed icms_ipf_Handler::executeEvent(string event, mixed executeEventObj)

Execute the function associated with an event
This method will check if the function is available



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* event **string** - &lt;p&gt;name of the event&lt;/p&gt;
* executeEventObj **mixed**



### generateInsertSQL

    string icms_ipf_Handler::generateInsertSQL(mixed data)

Generate insert SQL by data



* Visibility: **protected**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* data **mixed**



### generateUpdateSQL

    string|null icms_ipf_Handler::generateUpdateSQL(mixed data)

Generates update SQL



* Visibility: **protected**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* data **mixed**



### getObjectsAsArray

    mixed icms_ipf_Handler::getObjectsAsArray(\arr arrayObjects)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* arrayObjects **arr**



### doFastChange

    array icms_ipf_Handler::doFastChange(mixed id, string field, \numeric value, string math_func, bool force, bool debug)

Execute fast change with data



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* id **mixed**
* field **string**
* value **numeric**
* math_func **string**
* force **bool**
* debug **bool**



### query

    array icms_ipf_Handler::query(string sql, \icms_db_criteria_Element criteria, bool force, bool debug)

query the database with the constructed $criteria object



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* sql **string** - &lt;p&gt;The SQL Query&lt;/p&gt;
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria conditions to be met&lt;/p&gt;
* force **bool** - &lt;p&gt;Force the query?&lt;/p&gt;
* debug **bool** - &lt;p&gt;Turn Debug on?&lt;/p&gt;



### getCount

    int icms_ipf_Handler::getCount(\icms_db_criteria_Element criteria)

count objects matching a condition



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria to match&lt;/p&gt;



### disableEvent

    mixed icms_ipf_Handler::disableEvent(\arr|\str event)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* event **arr|str**



### getIdsFromObjectsAsArray

    mixed icms_ipf_Handler::getIdsFromObjectsAsArray(array objectsAsArray)

Build an array containing all the ids of an array of objects as array



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* objectsAsArray **array** - &lt;p&gt;array of icms_ipf_Object&lt;/p&gt;



### updateAll

    bool icms_ipf_Handler::updateAll(string fieldname, string fieldvalue, \icms_db_criteria_Element criteria, mixed force)

Change a value for objects with a certain criteria



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* fieldname **string** - &lt;p&gt;Name of the field&lt;/p&gt;
* fieldvalue **string** - &lt;p&gt;Value to write&lt;/p&gt;
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria&lt;/p&gt;
* force **mixed**



### deleteAll

    bool icms_ipf_Handler::deleteAll(\icms_db_criteria_Element criteria, bool quick)

delete all objects meeting the conditions



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria with conditions to meet&lt;/p&gt;
* quick **bool** - &lt;p&gt;Do not load object on deletion?&lt;/p&gt;



### delete

    mixed icms_core_ObjectHandler::delete(object object)

delete object from database



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_core_ObjectHandler](icms_core_ObjectHandler)


#### Arguments
* object **object**



### deleteGrantedPermissions

    bool icms_ipf_Handler::deleteGrantedPermissions(object obj)

delete granted permssions for an object



* Visibility: **private**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* obj **object** - &lt;p&gt;optional&lt;/p&gt;



### getPermissions

    mixed icms_ipf_Handler::getPermissions()

Accessor for the permissions array property



* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)




### getModuleInfo

    mixed icms_ipf_Handler::getModuleInfo()





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)




### getModuleConfig

    mixed icms_ipf_Handler::getModuleConfig()





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)




### getModuleItemString

    mixed icms_ipf_Handler::getModuleItemString()





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)




### updateCounter

    mixed icms_ipf_Handler::updateCounter(object)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* object **mixed**



### enableUpload

    mixed icms_ipf_Handler::enableUpload(\unknown_type allowedMimeTypes, \unknown_type maxFileSize, \unknown_type maxWidth, \unknown_type maxHeight)





* Visibility: **public**
* This method is defined by [icms_ipf_Handler](icms_ipf_Handler)


#### Arguments
* allowedMimeTypes **unknown_type**
* maxFileSize **unknown_type**
* maxWidth **unknown_type**
* maxHeight **unknown_type**


