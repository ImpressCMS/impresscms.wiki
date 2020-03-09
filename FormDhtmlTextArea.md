##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
FormDhtmlTextArea
===============

Pseudo class




* Class name: FormDhtmlTextArea
* Namespace:
* Parent class: [icms_form_elements_Dhtmltextarea](icms_form_elements_Dhtmltextarea)





Properties
----------


### $htmlEditor

    public mixed $htmlEditor = array()

Extended HTML editor definition

Note: the PM window doesn't use icms_form_elements_Dhtmltextarea, so no need to report it doesn't work here

array('className', 'classPath'):  To create an instance of "className", declared in the file ICMS_ROOT_PATH . $classPath

Example:
$htmlEditor = array('XoopsFormTinyeditorTextArea', '/class/xoopseditor/tinyeditor/formtinyeditortextarea.php');

* Visibility: **public**


### $_hiddenText

    private string $_hiddenText

Hidden text



* Visibility: **private**


### $_cols

    protected int $_cols

number of columns



* Visibility: **protected**


### $_rows

    protected int $_rows

number of rows



* Visibility: **protected**


### $_value

    protected string $_value

initial content



* Visibility: **protected**


Methods
-------


### FormDhtmlTextArea

    mixed FormDhtmlTextArea::FormDhtmlTextArea(array configs, \binary checkCompatible)

Constructor



* Visibility: **public**


#### Arguments
* configs **array** - &lt;p&gt;Editor Options&lt;/p&gt;
* checkCompatible **binary** - &lt;p&gt;true - return false on failure&lt;/p&gt;



### __construct

    mixed icms_form_elements_Textarea::__construct(string caption, string name, string value, int rows, int cols)

Constuctor



* Visibility: **public**
* This method is defined by [icms_form_elements_Textarea](icms_form_elements_Textarea)


#### Arguments
* caption **string** - &lt;p&gt;caption&lt;/p&gt;
* name **string** - &lt;p&gt;name&lt;/p&gt;
* value **string** - &lt;p&gt;initial content&lt;/p&gt;
* rows **int** - &lt;p&gt;number of rows&lt;/p&gt;
* cols **int** - &lt;p&gt;number of columns&lt;/p&gt;



### render

    string icms_form_elements_Textarea::render()

prepare HTML for output



* Visibility: **public**
* This method is defined by [icms_form_elements_Textarea](icms_form_elements_Textarea)




### renderValidationJS

    mixed icms_form_elements_Dhtmltextarea::renderValidationJS()

Render Validation Javascript



* Visibility: **public**
* This method is defined by [icms_form_elements_Dhtmltextarea](icms_form_elements_Dhtmltextarea)




### _renderSmileys

    string icms_form_elements_Dhtmltextarea::_renderSmileys()

prepare HTML for output of the smiley list.



* Visibility: **private**
* This method is defined by [icms_form_elements_Dhtmltextarea](icms_form_elements_Dhtmltextarea)




### getRows

    int icms_form_elements_Textarea::getRows()

get number of rows



* Visibility: **public**
* This method is defined by [icms_form_elements_Textarea](icms_form_elements_Textarea)




### getCols

    int icms_form_elements_Textarea::getCols()

Get number of columns



* Visibility: **public**
* This method is defined by [icms_form_elements_Textarea](icms_form_elements_Textarea)




### getValue

    string icms_form_elements_Textarea::getValue(bool encode)

Get initial content



* Visibility: **public**
* This method is defined by [icms_form_elements_Textarea](icms_form_elements_Textarea)


#### Arguments
* encode **bool** - &lt;p&gt;To sanitize the text? Default value should be &quot;true&quot;; however we have to set &quot;false&quot; for backward compatibility&lt;/p&gt;



### setValue

    mixed icms_form_elements_Textarea::setValue(value)

Set initial content



* Visibility: **public**
* This method is defined by [icms_form_elements_Textarea](icms_form_elements_Textarea)


#### Arguments
* value **mixed** - &lt;p&gt;string&lt;/p&gt;


