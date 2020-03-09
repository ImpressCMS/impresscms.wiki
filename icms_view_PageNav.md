##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_view_PageNav
===============

Class to facilitate navigation in a multi page document/list




* Class name: icms_view_PageNav
* Namespace:





Properties
----------


### $total

    public mixed $total





* Visibility: **public**


### $perpage

    public mixed $perpage





* Visibility: **public**


### $current

    public mixed $current





* Visibility: **public**


### $url

    public mixed $url





* Visibility: **public**


Methods
-------


### __construct

    mixed icms_view_PageNav::__construct(int total_items, int items_perpage, int current_start, string start_name, string extra_arg)

Constructor



* Visibility: **public**


#### Arguments
* total_items **int** - &lt;p&gt;Total number of items&lt;/p&gt;
* items_perpage **int** - &lt;p&gt;Number of items per page&lt;/p&gt;
* current_start **int** - &lt;p&gt;First item on the current page&lt;/p&gt;
* start_name **string** - &lt;p&gt;Name for &quot;start&quot; or &quot;offset&quot;&lt;/p&gt;
* extra_arg **string** - &lt;p&gt;Additional arguments to pass in the URL&lt;/p&gt;



### renderNav

    string icms_view_PageNav::renderNav(int offset)

Create text navigation



* Visibility: **public**


#### Arguments
* offset **int**



### renderSelect

    string icms_view_PageNav::renderSelect(bool showbutton)

Create a navigational dropdown list



* Visibility: **public**


#### Arguments
* showbutton **bool** - &lt;p&gt;Show the &quot;Go&quot; button?&lt;/p&gt;



### renderImageNav

    string icms_view_PageNav::renderImageNav(int offset)

Create navigation with images



* Visibility: **public**


#### Arguments
* offset **int**


