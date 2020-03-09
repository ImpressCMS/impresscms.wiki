##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_export_Handler
===============

Class to easily export data from IcmsPersistables




* Class name: icms_ipf_export_Handler
* Namespace:





Properties
----------


### $handler

    public \icms_ipf_Handler $handler

Handler that can provide data



* Visibility: **public**


### $criteria

    public \icms_db_criteria_Element $criteria

criteria how to filter exported data



* Visibility: **public**


### $fields

    public array $fields = \false

Fields to be exported. If FALSE then all fields will be exported



* Visibility: **public**


### $format

    public string $format = csv

Format of the ouputed export. Currently only supports CSV



* Visibility: **public**


### $filename

    public string $filename

Name of the file to be created



* Visibility: **public**


### $filepath

    public string $filepath

Path where the file will be saved



* Visibility: **public**


### $options

    public array $options = array()

Options of the format to be exported in



* Visibility: **public**


### $outputMethods

    public bool $outputMethods = \false

Output methods used for formating exported data



* Visibility: **public**


### $notDisplayFields

    public array $notDisplayFields = array()

Fields data should not be included in generated result



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_ipf_export_Handler::__construct(\icms_ipf_Handler objectHandler, \icms_db_criteria_Element criteria, array|bool fields, string filename, string filepath, string format, array options)

Constructor



* Visibility: **public**


#### Arguments
* objectHandler **[icms_ipf_Handler](icms_ipf_Handler)** - &lt;p&gt;IcmsPersistableHandler handling the data we want to export&lt;/p&gt;
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Containing the criteria of the query fetching the objects to be exported&lt;/p&gt;
* fields **array|bool** - &lt;p&gt;Fields to be exported. If FALSE then all fields will be exported&lt;/p&gt;
* filename **string** - &lt;p&gt;Name of the file to be created&lt;/p&gt;
* filepath **string** - &lt;p&gt;Path where the file will be saved&lt;/p&gt;
* format **string** - &lt;p&gt;Format of the ouputed export. Currently only supports CSV&lt;/p&gt;
* options **array** - &lt;p&gt;Options of the format to be exported in&lt;/p&gt;



### render

    mixed icms_ipf_export_Handler::render(mixed filename)

Renders the export



* Visibility: **public**


#### Arguments
* filename **mixed**



### setOuptutMethods

    mixed icms_ipf_export_Handler::setOuptutMethods(array outputMethods)

Set an array contaning the alternate methods to use instead of the default getVar()



* Visibility: **public**


#### Arguments
* outputMethods **array** - &lt;p&gt;array example : &#039;uid&#039; =&gt; &#039;getUserName&#039;...&lt;/p&gt;



### setNotDisplayFields

    mixed icms_ipf_export_Handler::setNotDisplayFields(mixed fields)





* Visibility: **public**


#### Arguments
* fields **mixed**


