##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_form_elements_Button
===============

A button




* Class name: icms_form_elements_Button
* Namespace:
* Parent class: icms_form_Element





Properties
----------


### $_value

    private string $_value

Value



* Visibility: **private**


### $_type

    private string $_type

Type of the button. This could be either "button", "submit", or "reset"



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_elements_Button::__construct(string caption, string name, string value, string type)

Constructor



* Visibility: **public**


#### Arguments
* caption **string** - &lt;p&gt;Caption&lt;/p&gt;
* name **string**
* value **string**
* type **string** - &lt;p&gt;Type of the button.
This could be either &quot;button&quot;, &quot;submit&quot;, or &quot;reset&quot;&lt;/p&gt;



### getValue

    string icms_form_elements_Button::getValue(bool encode)

Get the initial value



* Visibility: **public**


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### setValue

    string icms_form_elements_Button::setValue(mixed value)

Set the initial value



* Visibility: **public**


#### Arguments
* value **mixed**



### getType

    string icms_form_elements_Button::getType()

Get the type



* Visibility: **public**




### render

    string icms_form_elements_Button::render()

prepare HTML for output



* Visibility: **public**



