##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_auth_method_Ads
===============

Authentication class for Active Directory




* Class name: icms_auth_method_Ads
* Namespace:
* Parent class: [icms_auth_method_Ldap](icms_auth_method_Ldap)





Properties
----------


### $cp1252_map

    public mixed $cp1252_map = array(
     => €,
    /* EURO SIGN */
     => ‚,
    /* SINGLE LOW-9 QUOTATION MARK */
     => ƒ,
    /* LATIN SMALL LETTER F WITH HOOK */
     => „,
    /* DOUBLE LOW-9 QUOTATION MARK */
     => …,
    /* HORIZONTAL ELLIPSIS */
     => †,
    /* DAGGER */
     => ‡,
    /* DOUBLE DAGGER */
     => ˆ,
    /* MODIFIER LETTER CIRCUMFLEX ACCENT */
     => ‰,
    /* PER MILLE SIGN */
     => Š,
    /* LATIN CAPITAL LETTER S WITH CARON */
     => ‹,
    /* SINGLE LEFT-POINTING ANGLE QUOTATION */
     => Œ,
    /* LATIN CAPITAL LIGATURE OE */
     => Ž,
    /* LATIN CAPITAL LETTER Z WITH CARON */
     => ‘,
    /* LEFT SINGLE QUOTATION MARK */
     => ’,
    /* RIGHT SINGLE QUOTATION MARK */
     => “,
    /* LEFT DOUBLE QUOTATION MARK */
     => ”,
    /* RIGHT DOUBLE QUOTATION MARK */
     => •,
    /* BULLET */
     => –,
    /* EN DASH */
     => —,
    /* EM DASH */
     => ˜,
    /* SMALL TILDE */
     => ™,
    /* TRADE MARK SIGN */
     => š,
    /* LATIN SMALL LETTER S WITH CARON */
     => ›,
    /* SINGLE RIGHT-POINTING ANGLE QUOTATION*/
     => œ,
    /* LATIN SMALL LIGATURE OE */
     => ž,
    /* LATIN SMALL LETTER Z WITH CARON */
     => Ÿ,
)





* Visibility: **public**


### $ldap_server

    public mixed $ldap_server





* Visibility: **public**


### $ldap_port

    public mixed $ldap_port = 389





* Visibility: **public**


### $ldap_version

    public mixed $ldap_version = 3





* Visibility: **public**


### $ldap_base_dn

    public mixed $ldap_base_dn





* Visibility: **public**


### $ldap_loginname_asdn

    public mixed $ldap_loginname_asdn





* Visibility: **public**


### $ldap_loginldap_attr

    public mixed $ldap_loginldap_attr





* Visibility: **public**


### $ldap_mail_attr

    public mixed $ldap_mail_attr





* Visibility: **public**


### $ldap_name_attr

    public mixed $ldap_name_attr





* Visibility: **public**


### $ldap_surname_attr

    public mixed $ldap_surname_attr





* Visibility: **public**


### $ldap_givenname_attr

    public mixed $ldap_givenname_attr





* Visibility: **public**


### $ldap_manager_dn

    public mixed $ldap_manager_dn





* Visibility: **public**


### $ldap_manager_pass

    public mixed $ldap_manager_pass





* Visibility: **public**


### $_ds

    public mixed $_ds





* Visibility: **public**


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



### getUPN

    \userDN icms_auth_method_Ads::getUPN(string uname)

Return the UPN = userPrincipalName (Active Directory)
 userPrincipalName = guyt@CP.com    Often abbreviated to UPN, and
 looks like an email address.  Very useful for logging on especially in
 a large Forest.   Note UPN must be unique in the forest.



* Visibility: **public**


#### Arguments
* uname **string** - &lt;p&gt;Username&lt;/p&gt;



### cp1252_to_utf8

    mixed icms_auth_method_Ldap::cp1252_to_utf8(mixed str)





* Visibility: **public**
* This method is defined by [icms_auth_method_Ldap](icms_auth_method_Ldap)


#### Arguments
* str **mixed**



### getUserDN

    \userDN icms_auth_method_Ldap::getUserDN(string uname)

Compose the user DN with the configuration.



* Visibility: **public**
* This method is defined by [icms_auth_method_Ldap](icms_auth_method_Ldap)


#### Arguments
* uname **string** - &lt;p&gt;UserName&lt;/p&gt;



### getFilter

    \icms_member_user_Object icms_auth_method_Ldap::getFilter(string uname)

Load user from ImpressCMS Database



* Visibility: **public**
* This method is defined by [icms_auth_method_Ldap](icms_auth_method_Ldap)


#### Arguments
* uname **string** - &lt;p&gt;UserName&lt;/p&gt;



### getMember

    \icms_member_user_Object icms_auth_method_Ldap::getMember(string userdn, string uname, string pwd)

Loads user



* Visibility: **public**
* This method is defined by [icms_auth_method_Ldap](icms_auth_method_Ldap)


#### Arguments
* userdn **string**
* uname **string** - &lt;p&gt;Username&lt;/p&gt;
* pwd **string** - &lt;p&gt;Password&lt;/p&gt;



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



