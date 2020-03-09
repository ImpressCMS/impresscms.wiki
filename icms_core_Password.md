##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_core_Password
===============

Class to encrypt User Passwords.




* Class name: icms_core_Password
* Namespace:





Properties
----------


### $pass

    private mixed $pass





* Visibility: **private**


### $salt

    private mixed $salt





* Visibility: **private**


### $mainSalt

    private mixed $mainSalt





* Visibility: **private**


### $uname

    private mixed $uname





* Visibility: **private**


Methods
-------


### __construct

    mixed icms_core_Password::__construct()

Constructor for the Password class



* Visibility: **public**




### getInstance

    object icms_core_Password::getInstance()

Access the only instance of this class



* Visibility: **public**
* This method is **static**.




### createCryptoKey

    string icms_core_Password::createCryptoKey(string slength)

This Function creates a unique Crypto Generated Key for use with password encryptions
This functions falls back to standard function createSalt() if PHP < 5.3



* Visibility: **public**


#### Arguments
* slength **string** - &lt;p&gt;The length of the key to produce&lt;/p&gt;



### createSalt

    string icms_core_Password::createSalt(string slength)

This Function creates a unique random Salt Key for use with password encryptions
It can also be used to generate a random AlphaNumeric key sequence of any given length.



* Visibility: **public**
* This method is **static**.


#### Arguments
* slength **string** - &lt;p&gt;The length of the key to produce&lt;/p&gt;



### passExpired

    bool icms_core_Password::passExpired(string uname)

This Public Function checks whether a users password has been expired



* Visibility: **public**


#### Arguments
* uname **string** - &lt;p&gt;The username of the account to be checked&lt;/p&gt;



### _passExpired

    bool icms_core_Password::_passExpired(string uname)

This Private Function checks whether a users password has been expired



* Visibility: **private**


#### Arguments
* uname **string** - &lt;p&gt;The username of the account to be checked&lt;/p&gt;



### getUserSalt

    string icms_core_Password::getUserSalt(string uname)

This Public Function returns the User Salt key belonging to username.



* Visibility: **public**


#### Arguments
* uname **string** - &lt;p&gt;Username to find User Salt key for.&lt;/p&gt;



### _getUserSalt

    string icms_core_Password::_getUserSalt(string uname)

This Private Function returns the User Salt key belonging to username.



* Visibility: **private**


#### Arguments
* uname **string** - &lt;p&gt;Username to find User Salt key for.&lt;/p&gt;



### getUserEncType

    string icms_core_Password::getUserEncType(string uname)

This Public Function returns the User Encryption Type belonging to username.



* Visibility: **public**


#### Arguments
* uname **string** - &lt;p&gt;Username to find Encryption Type for.&lt;/p&gt;



### _getUserEncType

    string icms_core_Password::_getUserEncType(string uname)

This Private Function returns the User Encryption Type belonging to username.



* Visibility: **private**


#### Arguments
* uname **string** - &lt;p&gt;Username to find Enc_type for.&lt;/p&gt;



### encryptPass

    \Hash icms_core_Password::encryptPass(string pass)

This Public Function is used to Encrypt User Passwords



* Visibility: **public**


#### Arguments
* pass **string** - &lt;p&gt;plaintext password to be encrypted&lt;/p&gt;



### _encryptPassword

    \Hash icms_core_Password::_encryptPassword(string pass, string salt, int enc_type, int iterations)

This Private Function is used to Encrypt User Passwords



* Visibility: **private**


#### Arguments
* pass **string** - &lt;p&gt;plaintext password to be encrypted&lt;/p&gt;
* salt **string** - &lt;p&gt;unique user salt key used in encryption process&lt;/p&gt;
* enc_type **int** - &lt;p&gt;encryption type to use.&lt;/p&gt;
* iterations **int** - &lt;p&gt;Number of times to rehash(stretch).&lt;/p&gt;



### _rehash

    \Hash icms_core_Password::_rehash(string hash, int iterations, int enc_type)

This Private Function rehashes (stretches) the Password Hash



* Visibility: **private**


#### Arguments
* hash **string** - &lt;p&gt;hash to be re-hashed (stretched)&lt;/p&gt;
* iterations **int** - &lt;p&gt;Number of times to re-hash&lt;/p&gt;
* enc_type **int** - &lt;p&gt;encryption type to use&lt;/p&gt;



### verifyPass

    mixed icms_core_Password::verifyPass(string pass, string uname)

This Public Function verifies if the users password is correct.



* Visibility: **public**


#### Arguments
* pass **string** - &lt;p&gt;Password to verify.&lt;/p&gt;
* uname **string** - &lt;p&gt;Username to verify.&lt;/p&gt;



### _verifyPassword

    mixed icms_core_Password::_verifyPassword(string pass, string uname)

This Private Function verifies if the password is correct



* Visibility: **private**


#### Arguments
* pass **string** - &lt;p&gt;Password to be verified&lt;/p&gt;
* uname **string** - &lt;p&gt;Username of password to be verified&lt;/p&gt;



### _getUserHash

    string icms_core_Password::_getUserHash(string uname)

This Private Function returns the User Password Hash belonging to username.



* Visibility: **private**


#### Arguments
* uname **string** - &lt;p&gt;Username to find hash for.&lt;/p&gt;



### _encryptPass

    \Hash icms_core_Password::_encryptPass(string pass, string salt, int enc_type)

This Private Function is used to Encrypt User Passwords



* Visibility: **private**


#### Arguments
* pass **string** - &lt;p&gt;plaintext password to be encrypted&lt;/p&gt;
* salt **string** - &lt;p&gt;unique user salt key used in encryption process&lt;/p&gt;
* enc_type **int** - &lt;p&gt;encryption type to use (this is required &amp; only used when passwords are expired)&lt;/p&gt;


