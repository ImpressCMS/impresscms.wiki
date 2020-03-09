##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_form_elements_select_Image
===============

Create a form element to select an image




* Class name: icms_form_elements_select_Image
* Namespace:
* Parent class: [icms_form_elements_Select](icms_form_elements_Select)





Properties
----------


### $_optgroups

    private array $_optgroups = array()

OptGroup



* Visibility: **private**


### $_optgroupsID

    private mixed $_optgroupsID = array()





* Visibility: **private**


### $_options

    private array $_options = array()

Options



* Visibility: **private**


### $_multiple

    private bool $_multiple = \false

Allow multiple selections?



* Visibility: **private**


### $_size

    private int $_size

Number of rows. "1" makes a dropdown list.



* Visibility: **private**


### $_value

    private array $_value = array()

Pre-selcted values



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_elements_Select::__construct(string caption, string name, mixed value, int size, bool multiple)

Constructor



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)


#### Arguments
* caption **string** - &lt;p&gt;Caption&lt;/p&gt;
* name **string** - &lt;p&gt;&quot;name&quot; attribute&lt;/p&gt;
* value **mixed** - &lt;p&gt;Pre-selected value (or array of them).&lt;/p&gt;
* size **int** - &lt;p&gt;Number or rows. &quot;1&quot; makes a drop-down-list&lt;/p&gt;
* multiple **bool** - &lt;p&gt;Allow multiple selections?&lt;/p&gt;



### addOptGroup

    mixed icms_form_elements_select_Image::addOptGroup(string value, string name)

Adiciona um Optgroup



* Visibility: **public**


#### Arguments
* value **string** - &lt;p&gt;opções do Grupo&lt;/p&gt;
* name **string** - &lt;p&gt;Nome do Grupo de opções&lt;/p&gt;



### addOptGroupArray

    mixed icms_form_elements_select_Image::addOptGroupArray(array options)

Adiciona m�ltiplos Optgroups



* Visibility: **public**


#### Arguments
* options **array** - &lt;p&gt;Array com nome-&gt;opções&lt;/p&gt;



### getImageList

    string icms_form_elements_select_Image::getImageList(mixed cat)

Gets the image list



* Visibility: **public**


#### Arguments
* cat **mixed** - &lt;p&gt;category number or array of categories&lt;/p&gt;



### getOptGroups

    array icms_form_elements_select_Image::getOptGroups()

Get Optgroups



* Visibility: **public**




### getOptGroupsID

    array icms_form_elements_select_Image::getOptGroupsID()

Get OptgroupIDs



* Visibility: **public**




### render

    string icms_form_elements_Select::render()

Prepare HTML for output



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)




### isMultiple

    bool icms_form_elements_Select::isMultiple()

Are multiple selections allowed?



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)




### getSize

    int icms_form_elements_Select::getSize()

Get the size



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)




### getValue

    array icms_form_elements_Select::getValue(bool encode)

Get an array of pre-selected values



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### setValue

    mixed icms_form_elements_Select::setValue(value)

Set pre-selected values



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)


#### Arguments
* value **mixed** - &lt;p&gt;mixed&lt;/p&gt;



### addOption

    mixed icms_form_elements_Select::addOption(string value, string name)

Add an option



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)


#### Arguments
* value **string** - &lt;p&gt;&quot;value&quot; attribute&lt;/p&gt;
* name **string** - &lt;p&gt;&quot;name&quot; attribute&lt;/p&gt;



### addOptionArray

    mixed icms_form_elements_Select::addOptionArray(array options)

Add multiple options



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)


#### Arguments
* options **array** - &lt;p&gt;Associative array of value-&gt;name pairs&lt;/p&gt;



### getOptions

    array icms_form_elements_Select::getOptions(int encode)

Get an array with all the options

Note: both name and value should be sanitized. However for backward compatibility, only value is sanitized for now.

* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)


#### Arguments
* encode **int** - &lt;p&gt;To sanitizer the text? potential values: 0 - skip; 1 - only for value; 2 - for both value and name&lt;/p&gt;


