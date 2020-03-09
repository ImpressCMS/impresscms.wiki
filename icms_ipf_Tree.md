##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_Tree
===============

A tree structures with objects as nodes




* Class name: icms_ipf_Tree
* Namespace:





Properties
----------


### $_parentId

    private string $_parentId

Field name of parent object ID



* Visibility: **private**


### $_myId

    public string $_myId

Field name of object ID



* Visibility: **public**


### $_rootId

    private string $_rootId = \null

Field name of root object ID



* Visibility: **private**


### $_tree

    public array $_tree = array()

Array of Tree



* Visibility: **public**


### $_objects

    private \icms_core_Object[] $_objects = array()

Array of objects



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_ipf_Tree::__construct(\icms_core_Object objectArr, string myId, string parentId, string rootId)

Constructor



* Visibility: **public**


#### Arguments
* objectArr **[icms_core_Object](icms_core_Object)** - &lt;p&gt;Array of objects&lt;/p&gt;
* myId **string** - &lt;p&gt;field name of object ID&lt;/p&gt;
* parentId **string** - &lt;p&gt;field name of parent object ID&lt;/p&gt;
* rootId **string** - &lt;p&gt;field name of root object ID&lt;/p&gt;



### _initialize

    mixed icms_ipf_Tree::_initialize()

Initialize the object



* Visibility: **private**




### getTree

    array icms_ipf_Tree::getTree()

Get the tree



* Visibility: **public**




### getByKey

    object icms_ipf_Tree::getByKey(string key)

returns an object from the tree specified by its id



* Visibility: **public**


#### Arguments
* key **string** - &lt;p&gt;ID of the object to retrieve&lt;/p&gt;



### getFirstChild

    array icms_ipf_Tree::getFirstChild(string key)

returns an array of all the first child object of an object specified by its id



* Visibility: **public**


#### Arguments
* key **string** - &lt;p&gt;ID of the parent object&lt;/p&gt;



### getAllChild

    array icms_ipf_Tree::getAllChild(string key, array ret)

returns an array of all child objects of an object specified by its id



* Visibility: **public**


#### Arguments
* key **string** - &lt;p&gt;ID of the parent&lt;/p&gt;
* ret **array** - &lt;p&gt;(Empty when called from client) Array of children from previous recursions.&lt;/p&gt;



### getAllParent

    array icms_ipf_Tree::getAllParent(string key, array ret, int uplevel)

returns an array of all parent objects.

the key of returned array represents how many levels up from the specified object

* Visibility: **public**


#### Arguments
* key **string** - &lt;p&gt;ID of the child object&lt;/p&gt;
* ret **array** - &lt;p&gt;(empty when called from outside) Result from previous recursions&lt;/p&gt;
* uplevel **int** - &lt;p&gt;(empty when called from outside) level of recursion&lt;/p&gt;



### _makeSelBoxOptions

    mixed icms_ipf_Tree::_makeSelBoxOptions(string fieldName, string selected, int key, string ret, string prefix_orig, string prefix_curr)

Make options for a select box from



* Visibility: **private**


#### Arguments
* fieldName **string** - &lt;p&gt;Name of the member variable from the
node objects that should be used as the title for the options.&lt;/p&gt;
* selected **string** - &lt;p&gt;Value to display as selected&lt;/p&gt;
* key **int** - &lt;p&gt;ID of the object to display as the root of select options&lt;/p&gt;
* ret **string** - &lt;p&gt;(reference to a string when called from outside) Result from previous recursions&lt;/p&gt;
* prefix_orig **string** - &lt;p&gt;String to indent items at deeper levels&lt;/p&gt;
* prefix_curr **string** - &lt;p&gt;String to indent the current item&lt;/p&gt;



### makeSelBox

    string icms_ipf_Tree::makeSelBox(string name, string fieldName, string prefix, string selected, bool addEmptyOption, int key)

Make a select box with options from the tree



* Visibility: **public**


#### Arguments
* name **string** - &lt;p&gt;Name of the select box&lt;/p&gt;
* fieldName **string** - &lt;p&gt;Name of the member variable from the
node objects that should be used as the title for the options.&lt;/p&gt;
* prefix **string** - &lt;p&gt;String to indent deeper levels&lt;/p&gt;
* selected **string** - &lt;p&gt;Value to display as selected&lt;/p&gt;
* addEmptyOption **bool** - &lt;p&gt;Set TRUE to add an empty option with value &quot;0&quot; at the top of the hierarchy&lt;/p&gt;
* key **int** - &lt;p&gt;ID of the object to display as the root of select options&lt;/p&gt;


