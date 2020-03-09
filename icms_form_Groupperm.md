##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_form_Groupperm
===============

Renders a form for setting module specific group permissions




* Class name: icms_form_Groupperm
* Namespace:
* Parent class: [icms_form_Base](icms_form_Base)





Properties
----------


### $_modid

    private int $_modid

Module ID



* Visibility: **private**


### $_itemTree

    private array $_itemTree

Tree structure of items



* Visibility: **private**


### $_permName

    private string $_permName

Name of permission



* Visibility: **private**


### $_permDesc

    private string $_permDesc

Description of permission



* Visibility: **private**


### $_action

    private string $_action

"action" attribute for the html form



* Visibility: **private**


### $_method

    private string $_method

"method" attribute for the form.



* Visibility: **private**


### $_name

    private string $_name

"name" attribute of the form - this is not strict HTML



* Visibility: **private**


### $_title

    private string $_title

title for the form



* Visibility: **private**


### $_elements

    protected \icms_form_Element[] $_elements = array()

Elements of form



* Visibility: **protected**


### $_extra

    private array $_extra = array()

extra information for the <form> tag



* Visibility: **private**


### $_required

    private array $_required = array()

required elements



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_Base::__construct(string title, string name, string action, string method, bool addtoken)

constructor



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* title **string** - &lt;p&gt;title of the form&lt;/p&gt;
* name **string** - &lt;p&gt;&quot;name&quot; attribute for the &lt;form&gt; tag&lt;/p&gt;
* action **string** - &lt;p&gt;&quot;action&quot; attribute for the &lt;form&gt; tag&lt;/p&gt;
* method **string** - &lt;p&gt;&quot;method&quot; attribute for the &lt;form&gt; tag&lt;/p&gt;
* addtoken **bool** - &lt;p&gt;whether to add a security token to the form&lt;/p&gt;



### addItem

    mixed icms_form_Groupperm::addItem(int itemId, string itemName, int itemParent)

Adds an item to which permission will be assigned



* Visibility: **public**


#### Arguments
* itemId **int**
* itemName **string**
* itemParent **int**



### _loadAllChildItemIds

    mixed icms_form_Groupperm::_loadAllChildItemIds(int itemId, array childIds)

Loads all child ids for an item to be used in javascript



* Visibility: **private**


#### Arguments
* itemId **int**
* childIds **array**



### render

    mixed icms_form_Base::render()

returns renderered form

This method is abstract. It must be overwritten in the child classes.

* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_form_Base](icms_form_Base)




### insertBreak

    mixed icms_form_Base::insertBreak(string extra)

insert a break in the form

This method is abstract. It must be overwritten in the child classes.

* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* extra **string** - &lt;p&gt;extra information for the break&lt;/p&gt;



### getTitle

    string icms_form_Base::getTitle(bool encode)

return the title of the form



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* encode **bool** - &lt;p&gt;Would you like to sanitize the text?&lt;/p&gt;



### getName

    string icms_form_Base::getName()

get the "name" attribute for the <form> tag

Deprecated, to be refactored

* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)




### getAction

    string icms_form_Base::getAction(bool encode)

get the "action" attribute for the <form> tag



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* encode **bool** - &lt;p&gt;Would you like to sanitize the text?&lt;/p&gt;



### getMethod

    string icms_form_Base::getMethod()

get the "method" attribute for the <form> tag



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)




### addElement

    mixed icms_form_Base::addElement(mixed formElement, bool required)

Add an element to the form



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* formElement **mixed**
* required **bool** - &lt;p&gt;is this a &quot;required&quot; element?&lt;/p&gt;



### getElements

    \icms_form_Element[] icms_form_Base::getElements(mixed recurse)

get an array of forms elements



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* recurse **mixed**



### getElementNames

    array icms_form_Base::getElementNames()

get an array of "name" attributes of form elements



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)




### getElementByName

    \icms_form_Element|bool icms_form_Base::getElementByName(string name)

get a reference form object by its "name"



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* name **string** - &lt;p&gt;&quot;name&quot; attribute assigned to a form element&lt;/p&gt;



### setElementValue

    mixed icms_form_Base::setElementValue(string name, string value)

Sets the "value" attribute of a form element



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* name **string** - &lt;p&gt;the &quot;name&quot; attribute of a form element&lt;/p&gt;
* value **string** - &lt;p&gt;the &quot;value&quot; attribute of a form element&lt;/p&gt;



### setElementValues

    mixed icms_form_Base::setElementValues(array values)

Sets the "value" attribute of form elements in a batch



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* values **array** - &lt;p&gt;array of name/value pairs to be assigned to form elements&lt;/p&gt;



### getElementValue

    string icms_form_Base::getElementValue(string name, bool encode)

Gets the "value" attribute of a form element



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* name **string** - &lt;p&gt;the &quot;name&quot; attribute of a form element&lt;/p&gt;
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### getElementValues

    array icms_form_Base::getElementValues(bool encode)

gets the "value" attribute of all form elements



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text?&lt;/p&gt;



### setExtra

    mixed icms_form_Base::setExtra(string extra)

set the extra attributes for the <form> tag



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* extra **string** - &lt;p&gt;extra attributes for the &lt;form&gt; tag&lt;/p&gt;



### getExtra

    string icms_form_Base::getExtra()

get the extra attributes for the <form> tag



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)




### setRequired

    mixed icms_form_Base::setRequired(mixed formElement)

make an element "required"



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* formElement **mixed**



### getRequired

    \icms_form_Element[] icms_form_Base::getRequired()

get an array of "required" form elements



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)




### display

    mixed icms_form_Base::display()

displays rendered form



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)




### renderValidationJS

    mixed icms_form_Base::renderValidationJS(bool withtags)

Renders the Javascript function needed for client-side for validation

Form elements that have been declared "required" and not set will prevent the form from being
submitted. Additionally, each element class may provide its own "renderValidationJS" method
that is supposed to return custom validation code for the element.

The element validation code can assume that the JS "myform" variable points to the form, and must
execute <i>return false</i> if validation fails.

A basic element validation method may contain something like this:
<code>
function renderValidationJS() {
  $name = $this->getName();
  return "if ( myform.{$name}.value != 'valid' ) { " .
    "myform.{$name}.focus(); window.alert( '$name is invalid' ); return false;" .
    " }";
}
</code>

* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* withtags **bool** - &lt;p&gt;Include the &lt; javascript &gt; tags in the returned string&lt;/p&gt;



### assign

    mixed icms_form_Base::assign(mixed tpl)

assign to smarty form template instead of displaying directly



* Visibility: **public**
* This method is defined by [icms_form_Base](icms_form_Base)


#### Arguments
* tpl **mixed**


