##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_form_elements_File
===============

Form control creating an advanced file upload element




* Class name: icms_ipf_form_elements_File
* Namespace:
* Parent class: [icms_form_elements_File](icms_form_elements_File)





Properties
----------


### $_object

    private mixed $_object





* Visibility: **private**


### $_key

    private mixed $_key





* Visibility: **private**


### $_maxFileSize

    private int $_maxFileSize

Maximum size for an uploaded file



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_elements_File::__construct(string caption, string name, int maxfilesize)

Constructor



* Visibility: **public**
* This method is defined by [icms_form_elements_File](icms_form_elements_File)


#### Arguments
* caption **string** - &lt;p&gt;Caption&lt;/p&gt;
* name **string** - &lt;p&gt;&quot;name&quot; attribute&lt;/p&gt;
* maxfilesize **int** - &lt;p&gt;Maximum size for an uploaded file&lt;/p&gt;



### render

    string icms_form_elements_File::render()

prepare HTML for output



* Visibility: **public**
* This method is defined by [icms_form_elements_File](icms_form_elements_File)




### getMaxFileSize

    int icms_form_elements_File::getMaxFileSize()

Get the maximum filesize



* Visibility: **public**
* This method is defined by [icms_form_elements_File](icms_form_elements_File)



