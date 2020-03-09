##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_Controller
===============

This class is responsible for providing operations to an object for managing the object&#039;s manipulation




* Class name: icms_ipf_Controller
* Namespace:





Properties
----------


### $handler

    public mixed $handler





* Visibility: **public**


Methods
-------


### __construct

    mixed icms_ipf_Controller::__construct(handler)





* Visibility: **public**


#### Arguments
* handler **mixed**



### postDataToObject

    mixed icms_ipf_Controller::postDataToObject(\obj icmsObj)





* Visibility: **public**


#### Arguments
* icmsObj **obj**



### doStoreFromDefaultForm

    mixed icms_ipf_Controller::doStoreFromDefaultForm(\obj icmsObj, int objectid, \str created_success_msg, \str modified_success_msg, bool redirect_page, bool debug)





* Visibility: **public**


#### Arguments
* icmsObj **obj** - &lt;p&gt;Object&lt;/p&gt;
* objectid **int**
* created_success_msg **str** - &lt;p&gt;Message to display on successful creation&lt;/p&gt;
* modified_success_msg **str** - &lt;p&gt;Message to display on successful modification&lt;/p&gt;
* redirect_page **bool** - &lt;p&gt;Whether to redirect afterwards, or not&lt;/p&gt;
* debug **bool** - &lt;p&gt;Whether to display debug information, or not&lt;/p&gt;



### storeFromDefaultForm

    bool icms_ipf_Controller::storeFromDefaultForm(string created_success_msg, string modified_success_msg, string redirect_page, mixed debug, mixed x_param)

Store the object in the database autmatically from a form sending POST data



* Visibility: **public**


#### Arguments
* created_success_msg **string** - &lt;p&gt;message to display if new object was created&lt;/p&gt;
* modified_success_msg **string** - &lt;p&gt;message to display if object was successfully edited&lt;/p&gt;
* redirect_page **string** - &lt;p&gt;redirect page, if not set, then we backup once&lt;/p&gt;
* debug **mixed**
* x_param **mixed**



### storeicms_ipf_ObjectD

    mixed icms_ipf_Controller::storeicms_ipf_ObjectD()

Stores an object and shows debug information



* Visibility: **public**




### storeicms_ipf_Object

    mixed icms_ipf_Controller::storeicms_ipf_Object(bool debug, bool xparam)





* Visibility: **public**


#### Arguments
* debug **bool**
* xparam **bool**



### handleObjectDeletion

    bool icms_ipf_Controller::handleObjectDeletion(mixed confirm_msg, mixed op, mixed userSide)

Handles deletion of an object which keyid is passed as a GET param



* Visibility: **public**


#### Arguments
* confirm_msg **mixed**
* op **mixed**
* userSide **mixed**



### handleObjectDeletionFromUserSide

    mixed icms_ipf_Controller::handleObjectDeletionFromUserSide(bool confirm_msg, string op)





* Visibility: **public**


#### Arguments
* confirm_msg **bool**
* op **string**



### getAdminViewItemLink

    string icms_ipf_Controller::getAdminViewItemLink(object icmsObj, bool onlyUrl, bool withimage)

Retrieve the object admin side link for a page



* Visibility: **public**


#### Arguments
* icmsObj **object** - &lt;p&gt;reference to the object from which we want the user side link&lt;/p&gt;
* onlyUrl **bool** - &lt;p&gt;whether or not to return a simple URL or a full &lt;a&gt; link&lt;/p&gt;
* withimage **bool** - &lt;p&gt;return a linked image instead of linked text&lt;/p&gt;



### getItemLink

    string icms_ipf_Controller::getItemLink(object icmsObj, bool onlyUrl)

Retrieve the object user side link



* Visibility: **public**


#### Arguments
* icmsObj **object** - &lt;p&gt;reference to the object from which we want the user side link&lt;/p&gt;
* onlyUrl **bool** - &lt;p&gt;wether or not to return a simple URL or a full &lt;a&gt; link&lt;/p&gt;



### getViewItemLink

    string icms_ipf_Controller::getViewItemLink(\icms_ipf_Object icmsObj, bool onlyUrl, bool withimage, bool userSide)

This method returns a view link of the Object



* Visibility: **public**


#### Arguments
* icmsObj **icms_ipf_Object**
* onlyUrl **bool**
* withimage **bool**
* userSide **bool**



### getEditLanguageLink

    mixed icms_ipf_Controller::getEditLanguageLink(object icmsObj, bool onlyUrl, bool withimage)





* Visibility: **public**


#### Arguments
* icmsObj **object**
* onlyUrl **bool**
* withimage **bool**



### getEditItemLink

    mixed icms_ipf_Controller::getEditItemLink(\obj icmsObj, bool onlyUrl, bool withimage, bool userSide)





* Visibility: **public**


#### Arguments
* icmsObj **obj**
* onlyUrl **bool**
* withimage **bool**
* userSide **bool**



### getDeleteItemLink

    mixed icms_ipf_Controller::getDeleteItemLink(\obj icmsObj, bool onlyUrl, bool withimage, bool userSide)





* Visibility: **public**


#### Arguments
* icmsObj **obj**
* onlyUrl **bool**
* withimage **bool**
* userSide **bool**



### getPrintAndMailLink

    mixed icms_ipf_Controller::getPrintAndMailLink(\obj icmsObj)





* Visibility: **public**


#### Arguments
* icmsObj **obj**



### getModuleItemString

    mixed icms_ipf_Controller::getModuleItemString()

Creates a string from the object's module name and item name



* Visibility: **public**



