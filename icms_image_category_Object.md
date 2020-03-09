##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_image_category_Object
===============

An image category

These categories are managed through a icms_image_category_Handler object


* Class name: icms_image_category_Object
* Namespace:
* Parent class: icms_ipf_Object





Properties
----------


### $_imageCount

    private int $_imageCount

Image count



* Visibility: **private**


### imgcat_id

    public int imgcat_id

Image category ID



* Visibility: **public**


### imgcat_pid

    public int imgcat_pid

Image category parent ID



* Visibility: **public**


### imgcat_name

    public string imgcat_name

Name



* Visibility: **public**


### imgcat_foldername

    public string imgcat_foldername

Foldername



* Visibility: **public**


### imgcat_display

    public int imgcat_display

Shold be this category displayed?



* Visibility: **public**


### imgcat_weight

    public int imgcat_weight

Weight used for sorting categories



* Visibility: **public**


### imgcat_maxsize

    public int imgcat_maxsize

Max image size in this category



* Visibility: **public**


### imgcat_maxwidth

    public int imgcat_maxwidth

Max image width in this category



* Visibility: **public**


### imgcat_maxheight

    public int imgcat_maxheight

Max image height in this category



* Visibility: **public**


### imgcat_type

    public string imgcat_type

Type



* Visibility: **public**


### imgcat_storetype

    public string imgcat_storetype

Storing type



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_image_category_Object::__construct(mixed handler, mixed data)

Constructor



* Visibility: **public**


#### Arguments
* handler **mixed**
* data **mixed**



### setImageCount

    mixed icms_image_category_Object::setImageCount(int value)

Set count of images in a category



* Visibility: **public**


#### Arguments
* value **int** - &lt;p&gt;Value&lt;/p&gt;



### getImageCount

    int icms_image_category_Object::getImageCount()

Gets count of images in a category



* Visibility: **public**



