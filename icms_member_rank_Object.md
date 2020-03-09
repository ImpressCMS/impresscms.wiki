##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_member_rank_Object
===============

Ranks to assign members




* Class name: icms_member_rank_Object
* Namespace:
* Parent class: icms_ipf_Object





Properties
----------


### $content

    public mixed $content = \false





* Visibility: **public**


### rank_id

    public int rank_id

Rank ID



* Visibility: **public**


### rank_title

    public string rank_title

Title



* Visibility: **public**


### rank_min

    public int rank_min

Min required items count



* Visibility: **public**


### rank_max

    public int rank_max

Max required items count



* Visibility: **public**


### rank_special

    public int rank_special

Is this rank special?



* Visibility: **public**


### rank_image

    public string rank_image

Image



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_member_rank_Object::__construct(object handler)

Create a new instance of the userrank object



* Visibility: **public**


#### Arguments
* handler **object**



### getVar

    mixed icms_member_rank_Object::getVar(mixed key, mixed format)

(non-PHPdoc)



* Visibility: **public**


#### Arguments
* key **mixed**
* format **mixed**



### getCloneLink

    \str icms_member_rank_Object::getCloneLink()

Create a link for cloning the object



* Visibility: **public**




### getRankPicture

    \str icms_member_rank_Object::getRankPicture()

Create a link to the image for the rank



* Visibility: **public**




### getRankTitle

    \str icms_member_rank_Object::getRankTitle()

Accessor for the rank_title property



* Visibility: **public**



