##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_form_elements_Parentcategory
===============

Form control creating a parent category selectbox for an object derived from icms_ipf_Object




* Class name: icms_ipf_form_elements_Parentcategory
* Namespace:
* Parent class: [icms_form_elements_Select](icms_form_elements_Select)





Properties
----------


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



### getOptionArray

    array icms_ipf_form_elements_Parentcategory::getOptionArray(\icms_ipf_Tree tree, string fieldName, int key, array ret, string prefix_curr)

Get options for a category select with hierarchy (recursive)



* Visibility: **private**


#### Arguments
* tree **[icms_ipf_Tree](icms_ipf_Tree)** - &lt;p&gt;Tree instance&lt;/p&gt;
* fieldName **string** - &lt;p&gt;The fieldname to get the option array for&lt;/p&gt;
* key **int** - &lt;p&gt;the key to get the optionarray for&lt;/p&gt;
* ret **array** - &lt;p&gt;passed return array&lt;/p&gt;
* prefix_curr **string** - &lt;p&gt;the prefix&lt;/p&gt;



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



### render

    string icms_form_elements_Select::render()

Prepare HTML for output



* Visibility: **public**
* This method is defined by [icms_form_elements_Select](icms_form_elements_Select)



