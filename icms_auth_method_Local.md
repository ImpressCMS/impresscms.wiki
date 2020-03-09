##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_auth_method_Local
===============

Authentication class for local database

Authentication classes, local authentication class file


* Class name: icms_auth_method_Local
* Namespace:
* Parent class: [icms_auth_Object](icms_auth_Object)





Properties
----------


### $_errors

    private mixed $_errors





* Visibility: **private**


Methods
-------


### __construct

    mixed icms_auth_Object::__construct()

Authentication Service constructor



* Visibility: **public**
* This method is defined by [icms_auth_Object](icms_auth_Object)




### authenticate

    bool icms_auth_Object::authenticate(mixed uname, mixed pwd)

authenticate



* Visibility: **public**
* This method is defined by [icms_auth_Object](icms_auth_Object)


#### Arguments
* uname **mixed**
* pwd **mixed**



### setErrors

    mixed icms_auth_Object::setErrors(mixed err_no, mixed err_str)

add an error



* Visibility: **public**
* This method is defined by [icms_auth_Object](icms_auth_Object)


#### Arguments
* err_no **mixed**
* err_str **mixed**



### getErrors

    array icms_auth_Object::getErrors()

return the errors for this object as an array



* Visibility: **public**
* This method is defined by [icms_auth_Object](icms_auth_Object)




### getHtmlErrors

    string icms_auth_Object::getHtmlErrors()

return the errors for this object as html



* Visibility: **public**
* This method is defined by [icms_auth_Object](icms_auth_Object)



