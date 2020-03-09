##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_form_elements_Checkbox
===============

One or more Checkbox(es)




* Class name: icms_form_elements_Checkbox
* Namespace:
* Parent class: icms_form_Element





Properties
----------


### $_options

    private array $_options = array()

Available options



* Visibility: **private**


### $_value

    private array $_value = array()

pre-selected values in array



* Visibility: **private**


### $_delimeter

    private string $_delimeter

HTML to separate the elements



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_elements_Checkbox::__construct(string caption, string name, mixed value, mixed delimeter)

Constructor



* Visibility: **public**


#### Arguments
* caption **string**
* name **string**
* value **mixed** - &lt;p&gt;Either one value as a string or an array of them.&lt;/p&gt;
* delimeter **mixed**



### getValue

    array icms_form_elements_Checkbox::getValue(bool encode)

Get the "value"



* Visibility: **public**


#### Arguments
* encode **bool** - &lt;p&gt;Would you like to sanitize the text?&lt;/p&gt;



### setValue

    mixed icms_form_elements_Checkbox::setValue(mixed value)

Set the "value"



* Visibility: **public**


#### Arguments
* value **mixed**



### addOption

    mixed icms_form_elements_Checkbox::addOption(string value, string name)

Add an option



* Visibility: **public**


#### Arguments
* value **string**
* name **string**



### addOptionArray

    mixed icms_form_elements_Checkbox::addOptionArray(array options)

Add multiple Options at once



* Visibility: **public**


#### Arguments
* options **array** - &lt;p&gt;Associative array of value-&gt;name pairs&lt;/p&gt;



### getOptions

    array icms_form_elements_Checkbox::getOptions(int encode)

Get an array with all the options



* Visibility: **public**


#### Arguments
* encode **int** - &lt;p&gt;To sanitize the text? potential values: 0 - skip; 1 - only for value; 2 - for both value and name&lt;/p&gt;



### getDelimeter

    string icms_form_elements_Checkbox::getDelimeter(bool encode)

Get the delimiter of this group



* Visibility: **public**


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### render

    string icms_form_elements_Checkbox::render()

prepare HTML for output



* Visibility: **public**



