##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_form_elements_Autocomplete
===============

To make the Autocomplete field work, the include file needs to look like the following
(in this example the Autocomplete field would use the conf_name field of the config table as a
lookup):

icms::$logger->disableLogger();
$sql = "SELECT * FROM " . icms::$xoopsDB->prefix("config") . " WHERE conf_name LIKE '%" . $_GET['term'] . "%'";
$result = icms::$xoopsDB->query($sql);
while ($myrow = icms::$xoopsDB->fetchArray($result)) $ret[] = array("item" => $myrow["conf_name"]);
echo $_GET["callback"] . "(" . json_encode($ret) . ")";

Important:
 - use control parameter "file" to specify the include file for the autocomplete
 - the include file must be specified without ICMS_URL or ICMS_ROOT_PATH
 - if the include file does not exist, the form field is displayed as a text field
 - use control parameter "minlength" to specify the minimum amount of characters before the
   autocomplete function starts to work (default: 3)
 - use control parameter "delay" to specify the delay before the autocomplete function starts
   to work. Use with caution since it can result in high server load! (default: 500)


* Class name: icms_ipf_form_elements_Autocomplete
* Namespace:
* Parent class: [icms_form_elements_Text](icms_form_elements_Text)





Properties
----------


### $_file

    private mixed $_file





* Visibility: **private**


### $_size

    private int $_size

Size



* Visibility: **private**


### $_maxlength

    private int $_maxlength

Maximum length of the text



* Visibility: **private**


### $_value

    private string $_value

Initial text



* Visibility: **private**


### $autocomplete

    public bool $autocomplete = \false

Turns off the browser autocomplete function.



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_form_elements_Text::__construct(string caption, string name, int size, int maxlength, string value, mixed autocomplete)

Constructor



* Visibility: **public**
* This method is defined by [icms_form_elements_Text](icms_form_elements_Text)


#### Arguments
* caption **string** - &lt;p&gt;Caption&lt;/p&gt;
* name **string** - &lt;p&gt;&quot;name&quot; attribute&lt;/p&gt;
* size **int** - &lt;p&gt;Size&lt;/p&gt;
* maxlength **int** - &lt;p&gt;Maximum length of text&lt;/p&gt;
* value **string** - &lt;p&gt;Initial text&lt;/p&gt;
* autocomplete **mixed**



### render

    string icms_form_elements_Text::render()

Prepare HTML for output



* Visibility: **public**
* This method is defined by [icms_form_elements_Text](icms_form_elements_Text)




### getSize

    int icms_form_elements_Text::getSize()

Get size



* Visibility: **public**
* This method is defined by [icms_form_elements_Text](icms_form_elements_Text)




### getMaxlength

    int icms_form_elements_Text::getMaxlength()

Get maximum text length



* Visibility: **public**
* This method is defined by [icms_form_elements_Text](icms_form_elements_Text)




### getValue

    string icms_form_elements_Text::getValue(bool encode)

Get initial content



* Visibility: **public**
* This method is defined by [icms_form_elements_Text](icms_form_elements_Text)


#### Arguments
* encode **bool** - &lt;p&gt;To sanitizer the text? Default value should be &quot;true&quot;; however we have to set &quot;false&quot; for backward compat&lt;/p&gt;



### setValue

    mixed icms_form_elements_Text::setValue(value)

Set initial text value



* Visibility: **public**
* This method is defined by [icms_form_elements_Text](icms_form_elements_Text)


#### Arguments
* value **mixed** - &lt;p&gt;string&lt;/p&gt;


