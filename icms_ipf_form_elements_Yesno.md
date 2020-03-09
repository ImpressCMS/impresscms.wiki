##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_form_elements_Yesno
===============

Form control creating a yesno radio button for an object derived from icms_ipf_Object

A pair of radio buttons labeled _YES and _NO with values 1 and 0


* Class name: icms_ipf_form_elements_Yesno
* Namespace:
* Parent class: [icms_form_elements_Radioyn](icms_form_elements_Radioyn)





Properties
----------


### $_options

    private array $_options = array()

Array of Options



* Visibility: **private**


### $_value

    private string $_value = \null

Pre-selected value



* Visibility: **private**


### $_delimeter

    private string $_delimeter

HTML to separate the elements



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_elements_Radio::__construct(string caption, string name, string value, mixed delimeter)

Constructor



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)


#### Arguments
* caption **string** - &lt;p&gt;Caption&lt;/p&gt;
* name **string** - &lt;p&gt;&quot;name&quot; attribute&lt;/p&gt;
* value **string** - &lt;p&gt;Pre-selected value&lt;/p&gt;
* delimeter **mixed**



### getValue

    string icms_form_elements_Radio::getValue(bool encode)

Get the "value" attribute



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### setValue

    mixed icms_form_elements_Radio::setValue(value)

Set the pre-selected value



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)


#### Arguments
* value **mixed** - &lt;p&gt;string&lt;/p&gt;



### addOption

    mixed icms_form_elements_Radio::addOption(string value, string name)

Add an option



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)


#### Arguments
* value **string** - &lt;p&gt;&quot;value&quot; attribute - This gets submitted as form-data.&lt;/p&gt;
* name **string** - &lt;p&gt;&quot;name&quot; attribute - This is displayed. If empty, we use the &quot;value&quot; instead.&lt;/p&gt;



### addOptionArray

    mixed icms_form_elements_Radio::addOptionArray(array options)

Adds multiple options



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)


#### Arguments
* options **array** - &lt;p&gt;Associative array of value-&gt;name pairs.&lt;/p&gt;



### getOptions

    array icms_form_elements_Radio::getOptions(int encode)

Get an array with all the options



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)


#### Arguments
* encode **int** - &lt;p&gt;To sanitizer the text? potential values: 0 - skip; 1 - only for value; 2 - for both value and name&lt;/p&gt;



### getDelimeter

    string icms_form_elements_Radio::getDelimeter(bool encode)

Get the delimiter of this group



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### render

    string icms_form_elements_Radio::render()

Prepare HTML for output



* Visibility: **public**
* This method is defined by [icms_form_elements_Radio](icms_form_elements_Radio)



