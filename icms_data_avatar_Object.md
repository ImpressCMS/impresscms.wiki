##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_data_avatar_Object
===============

Avatar class




* Class name: icms_data_avatar_Object
* Namespace:
* Parent class: icms_ipf_Object





Properties
----------


### $_userCount

    private int $_userCount





* Visibility: **private**


### avatar_id

    public int avatar_id

Avatar ID



* Visibility: **public**


### avatar_file

    public string avatar_file

File used for avatar



* Visibility: **public**


### avatar_name

    public string avatar_name

Name



* Visibility: **public**


### avatar_mimetype

    public string avatar_mimetype

Mimetype of avatar file



* Visibility: **public**


### avatar_created

    public int avatar_created

When avatar was created?



* Visibility: **public**


### avatar_display

    public int avatar_display

Do we need to show avatar?



* Visibility: **public**


### avatar_weight

    public int avatar_weight

Weight (used for sorting avatars for user)



* Visibility: **public**


### avatar_type

    public string avatar_type

Type



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_data_avatar_Object::__construct(mixed handler, mixed data)

Constructor for avatar class, initializing all the properties of the class object



* Visibility: **public**


#### Arguments
* handler **mixed**
* data **mixed**



### setUserCount

    mixed icms_data_avatar_Object::setUserCount(int value)

Sets the value for the number of users



* Visibility: **public**


#### Arguments
* value **int**



### getUserCount

    int icms_data_avatar_Object::getUserCount()

Gets the value for the number of users



* Visibility: **public**



