##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
IcmsSourceEditorCodeMirror
===============

Pseudo class




* Class name: IcmsSourceEditorCodeMirror
* Namespace:
* Parent class: [icms_form_elements_Textarea](icms_form_elements_Textarea)





Properties
----------


### $rootpath

    public mixed $rootpath





* Visibility: **public**


### $_width

    private mixed $_width = 100%





* Visibility: **private**


### $_height

    private mixed $_height = 400px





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



### isCompatible

    mixed IcmsSourceEditorCodeMirror::isCompatible()

Check if compatible



* Visibility: **public**




### render

    string icms_form_elements_Textarea::render()

prepare HTML for output



* Visibility: **public**
* This method is defined by [icms_form_elements_Textarea](icms_form_elements_Textarea)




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


