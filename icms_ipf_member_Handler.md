##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_member_Handler
===============

Member handler class.

This class provides simple interface (a facade class) for handling groups/users/
membership data.


* Class name: icms_ipf_member_Handler
* Namespace:
* Parent class: [icms_member_Handler](icms_member_Handler)





Properties
----------


### $_uHandler

    protected mixed $_uHandler

holds reference to user handler(DAO) class



* Visibility: **protected**


### $db

    protected mixed $db





* Visibility: **protected**


### $_gHandler

    private mixed $_gHandler





* Visibility: **private**


### $_mHandler

    private mixed $_mHandler

holds reference to membership handler(DAO) class



* Visibility: **private**


### $_members

    private mixed $_members = array()

holds temporary user objects



* Visibility: **private**


Methods
-------


### __construct

    mixed icms_member_Handler::__construct(mixed db)

constructor



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* db **mixed**



### genUserNames

    array icms_ipf_member_Handler::genUserNames(string email, int count)

Generates an array of usernames



* Visibility: **public**


#### Arguments
* email **string** - &lt;p&gt;email of user&lt;/p&gt;
* count **int** - &lt;p&gt;number of names to generate&lt;/p&gt;



### genRandNumber

    \return icms_ipf_member_Handler::genRandNumber(int digits)

Creates a random number with a specified number of $digits



* Visibility: **public**


#### Arguments
* digits **int** - &lt;p&gt;number of digits&lt;/p&gt;



### initRand

    void icms_ipf_member_Handler::initRand()

Gives the random number generator a seed to start from



* Visibility: **public**




### createGroup

    \icms_member_group_Object icms_member_Handler::createGroup(mixed isNew)

create a new group



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* isNew **mixed**



### createUser

    \icms_member_user_Object icms_member_Handler::createUser(mixed isNew)

create a new user



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* isNew **mixed**



### deleteGroup

    bool icms_member_Handler::deleteGroup(\icms_member_group_Object group)

delete a group



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* group **[icms_member_group_Object](icms_member_group_Object)** - &lt;p&gt;reference to the group to delete&lt;/p&gt;



### deleteUser

    bool icms_member_Handler::deleteUser(\icms_member_user_Object user)

delete a user



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* user **[icms_member_user_Object](icms_member_user_Object)** - &lt;p&gt;reference to the user to delete&lt;/p&gt;



### insertGroup

    bool icms_member_Handler::insertGroup(\icms_member_group_Object group)

insert a group into the database



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* group **[icms_member_group_Object](icms_member_group_Object)** - &lt;p&gt;reference to the group to insert&lt;/p&gt;



### getGroups

    \icms_member_group_Object[] icms_member_Handler::getGroups(\icms_db_criteria_Element criteria, bool id_as_key)

retrieve groups from the database



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria&lt;/p&gt;
* id_as_key **bool** - &lt;p&gt;use the group&#039;s ID as key for the array?&lt;/p&gt;



### getUsers

    \icms_member_user_Object[] icms_member_Handler::getUsers(\icms_db_criteria_Element criteria, bool id_as_key)

retrieve users from the database



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria&lt;/p&gt;
* id_as_key **bool** - &lt;p&gt;use the group&#039;s ID as key for the array?&lt;/p&gt;



### getGroupList

    array icms_member_Handler::getGroupList(\icms_db_criteria_Element criteria)

get a list of groupnames and their IDs



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria object&lt;/p&gt;



### getUserList

    array icms_member_Handler::getUserList(\icms_db_criteria_Element criteria)

get a list of usernames and their IDs



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria object&lt;/p&gt;



### addUserToGroup

    bool icms_member_Handler::addUserToGroup(int group_id, int user_id)

add a user to a group



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* group_id **int** - &lt;p&gt;ID of the group&lt;/p&gt;
* user_id **int** - &lt;p&gt;ID of the user&lt;/p&gt;



### removeUsersFromGroup

    bool icms_member_Handler::removeUsersFromGroup(int group_id, array user_ids)

remove a list of users from a group



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* group_id **int** - &lt;p&gt;ID of the group&lt;/p&gt;
* user_ids **array** - &lt;p&gt;array of user-IDs&lt;/p&gt;



### getUsersByGroup

    array|\icms_member_user_Object[] icms_member_Handler::getUsersByGroup(int group_id, bool asobject, int limit, int start)

get a list of users belonging to a group



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* group_id **int** - &lt;p&gt;ID of the group&lt;/p&gt;
* asobject **bool** - &lt;p&gt;return the users as objects?&lt;/p&gt;
* limit **int** - &lt;p&gt;number of users to return&lt;/p&gt;
* start **int** - &lt;p&gt;index of the first user to return&lt;/p&gt;



### getUser

    \icms_member_user_Object icms_member_Handler::getUser(int id)

retrieve a user



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* id **int** - &lt;p&gt;ID for the user&lt;/p&gt;



### loginUser

    \icms_member_user_Object|bool icms_member_Handler::loginUser(string uname, string pwd)

log in a user



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* uname **string** - &lt;p&gt;username as entered in the login form&lt;/p&gt;
* pwd **string** - &lt;p&gt;password entered in the login form&lt;/p&gt;



### icms_getLoginFromUserEmail

    mixed icms_member_Handler::icms_getLoginFromUserEmail(mixed email)





* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* email **mixed**



### getUserCount

    int icms_member_Handler::getUserCount(\icms_db_criteria_Element criteria)

count users matching certain conditions



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria object&lt;/p&gt;



### getUserCountByGroup

    int icms_member_Handler::getUserCountByGroup(int group_id)

count users belonging to a group



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* group_id **int** - &lt;p&gt;ID of the group&lt;/p&gt;



### updateUserByField

    bool icms_member_Handler::updateUserByField(\icms_member_user_Object user, string fieldName, string fieldValue)

updates a single field in a users record



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* user **[icms_member_user_Object](icms_member_user_Object)** - &lt;p&gt;reference&lt;/p&gt;
* fieldName **string** - &lt;p&gt;name of the field to update&lt;/p&gt;
* fieldValue **string** - &lt;p&gt;updated value for the field&lt;/p&gt;



### insertUser

    bool icms_member_Handler::insertUser(\icms_member_user_Object user, mixed force)

insert a user into the database



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* user **[icms_member_user_Object](icms_member_user_Object)** - &lt;p&gt;User&lt;/p&gt;
* force **mixed**



### updateUsersByField

    bool icms_member_Handler::updateUsersByField(string fieldName, string fieldValue, \icms_db_criteria_Element criteria)

updates a single field in a users record



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* fieldName **string** - &lt;p&gt;name of the field to update&lt;/p&gt;
* fieldValue **string** - &lt;p&gt;updated value for the field&lt;/p&gt;
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria object&lt;/p&gt;



### activateUser

    bool icms_member_Handler::activateUser(\icms_member_user_Object user)

activate a user



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* user **[icms_member_user_Object](icms_member_user_Object)** - &lt;p&gt;User&lt;/p&gt;



### getUsersByGroupLink

    array|\icms_member_user_Object[] icms_member_Handler::getUsersByGroupLink(int groups, \icms_db_criteria_Element criteria, bool asobject, bool id_as_key)

Get a list of users belonging to certain groups and matching criteria
Temporary solution



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* groups **int** - &lt;p&gt;IDs of groups&lt;/p&gt;
* criteria **[icms_db_criteria_Element](icms_db_criteria_Element)** - &lt;p&gt;Criteria object&lt;/p&gt;
* asobject **bool** - &lt;p&gt;return the users as objects?&lt;/p&gt;
* id_as_key **bool** - &lt;p&gt;use the UID as key for the array if $asobject is TRUE&lt;/p&gt;



### getUserCountByGroupLink

    int icms_member_Handler::getUserCountByGroupLink(array groups, mixed criteria)

Get count of users belonging to certain groups and matching criteria
Temporary solution



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* groups **array** - &lt;p&gt;IDs of groups&lt;/p&gt;
* criteria **mixed**



### getUserBestGroup

    int icms_member_Handler::getUserBestGroup(int uid)

Gets the usergroup with the most rights for a specific userid



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* uid **int** - &lt;p&gt;the userid to get the usergroup for&lt;/p&gt;



### getGroupsByUser

    array|\icms_member_group_Object[] icms_member_Handler::getGroupsByUser(int user_id, bool asobject)

get a list of groups that a user is member of



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* user_id **int** - &lt;p&gt;ID of the user&lt;/p&gt;
* asobject **bool** - &lt;p&gt;return groups as icms_member_group_Object objects or arrays?&lt;/p&gt;



### getGroup

    \icms_member_group_Object|null icms_member_Handler::getGroup(int id)

retrieve a group



* Visibility: **public**
* This method is defined by [icms_member_Handler](icms_member_Handler)


#### Arguments
* id **int** - &lt;p&gt;ID for the group&lt;/p&gt;


