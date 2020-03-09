##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_About
===============

icms_ipf_About

Simple class that lets you build an about page


* Class name: icms_ipf_About
* Namespace:





Properties
----------


### $_lang_aboutTitle

    public string $_lang_aboutTitle

Title



* Visibility: **public**


### $_lang_author_info

    public string $_lang_author_info

Author info



* Visibility: **public**


### $_lang_developer_lead

    public string $_lang_developer_lead

Lead developer



* Visibility: **public**


### $_lang_developer_contributor

    public string $_lang_developer_contributor

Contributor(s)



* Visibility: **public**


### $_lang_developer_website

    public string $_lang_developer_website

Developer's website



* Visibility: **public**


### $_lang_developer_email

    public string $_lang_developer_email

Developer's email



* Visibility: **public**


### $_lang_developer_credits

    public string $_lang_developer_credits





* Visibility: **public**


### $_lang_module_info

    public string $_lang_module_info

Module info



* Visibility: **public**


### $_lang_module_status

    public string $_lang_module_status

Module status (alfa, beta...)



* Visibility: **public**


### $_lang_module_release_date

    public string $_lang_module_release_date

Release date



* Visibility: **public**


### $_lang_module_demo

    public string $_lang_module_demo

Demn



* Visibility: **public**


### $_lang_module_support

    public string $_lang_module_support

Support address



* Visibility: **public**


### $_lang_module_bug

    public string $_lang_module_bug

Bug text



* Visibility: **public**


### $_lang_module_submit_bug

    public string $_lang_module_submit_bug

Bug address



* Visibility: **public**


### $_lang_module_feature

    public string $_lang_module_feature

Feature(s)



* Visibility: **public**


### $_lang_module_submit_feature

    public string $_lang_module_submit_feature

Submit feature link



* Visibility: **public**


### $_lang_module_disclaimer

    public string $_lang_module_disclaimer

Disclaimer



* Visibility: **public**


### $_lang_author_word

    public string $_lang_author_word

Author word



* Visibility: **public**


### $_lang_version_history

    public string $_lang_version_history

Version history



* Visibility: **public**


### $_lang_by

    public string $_lang_by

Credits



* Visibility: **public**


### $_tpl

    public \icms_view_Tpl $_tpl

Template



* Visibility: **public**


Methods
-------


### __construct

    \icms_ipf_About icms_ipf_About::__construct(string aboutTitle)

Constructor

Initiate the object, based on $icmsModule

* Visibility: **public**


#### Arguments
* aboutTitle **string** - &lt;p&gt;text used in the extreme right caption of the menu&lt;/p&gt;



### sanitize

    string icms_ipf_About::sanitize(string value)

Sanitize a value



* Visibility: **public**


#### Arguments
* value **string** - &lt;p&gt;to be sanitized&lt;/p&gt;



### render

    mixed icms_ipf_About::render()

Render the whole About page of a module



* Visibility: **public**



