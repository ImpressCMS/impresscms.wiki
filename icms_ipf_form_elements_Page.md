##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_form_elements_Page
===============

Form control creating a page element for an object derived from icms_ipf_Object




* Class name: icms_ipf_form_elements_Page
* Namespace:
* Parent class: [icms_form_elements_Tray](icms_form_elements_Tray)





Properties
----------


### $_elements

    private array $_elements = array()

array of form element objects



* Visibility: **private**


### $_required

    private array $_required = array()

required elements



* Visibility: **private**


### $_delimeter

    private string $_delimeter

HTML to separate the elements



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_elements_Tray::__construct(string caption, string delimeter, string name)

constructor



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)


#### Arguments
* caption **string** - &lt;p&gt;Caption for the group.&lt;/p&gt;
* delimeter **string** - &lt;p&gt;HTML to separate the elements&lt;/p&gt;
* name **string** - &lt;p&gt;Name of tray&lt;/p&gt;



### getPageSelOptions

    string icms_ipf_form_elements_Page::getPageSelOptions(mixed value)

build options string



* Visibility: **private**


#### Arguments
* value **mixed** - &lt;p&gt;module-page combination&lt;/p&gt;



### isContainer

    bool icms_form_elements_Tray::isContainer()

Is this element a container of other elements?



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)




### isRequired

    bool icms_form_elements_Tray::isRequired()

Find out if there are required elements.



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)




### addElement

    mixed icms_form_elements_Tray::addElement(\icms_form_Element formElement, bool required)

Add an element to the group



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)


#### Arguments
* formElement **icms_form_Element** - &lt;p&gt;Form element to add&lt;/p&gt;
* required **bool** - &lt;p&gt;Is required?&lt;/p&gt;



### getRequired

    \icms_form_Element[] icms_form_elements_Tray::getRequired()

get an array of "required" form elements



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)




### getElements

    \icms_form_Element[] icms_form_elements_Tray::getElements(bool recurse)

Get an array of the elements in this group



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)


#### Arguments
* recurse **bool** - &lt;p&gt;get elements recursively?&lt;/p&gt;



### getDelimeter

    string icms_form_elements_Tray::getDelimeter(bool encode)

Get the delimiter of this group



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### render

    string icms_form_elements_Tray::render()

prepare HTML to output this group



* Visibility: **public**
* This method is defined by [icms_form_elements_Tray](icms_form_elements_Tray)



