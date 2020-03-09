##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_data_comment_Object
===============

A Comment




* Class name: icms_data_comment_Object
* Namespace:
* Parent class: icms_ipf_Object





Properties
----------


### com_id

    public int com_id

Comment ID



* Visibility: **public**


### com_pid

    public int com_pid

Comment parent ID



* Visibility: **public**


### com_modid

    public int com_modid

Module ID



* Visibility: **public**


### com_icon

    public string com_icon

Icon



* Visibility: **public**


### com_title

    public string com_title

Title



* Visibility: **public**


### com_text

    public string com_text

Text (contents)



* Visibility: **public**


### com_created

    public int com_created

When was created?



* Visibility: **public**


### com_modified

    public int com_modified

When was modified?



* Visibility: **public**


### com_uid

    public int com_uid

Owner of comment



* Visibility: **public**


### com_ip

    public string com_ip

IP of this comment author



* Visibility: **public**


### com_sig

    public int com_sig

Display dignature



* Visibility: **public**


### com_itemid

    public int com_itemid

Linked item ID



* Visibility: **public**


### com_rootid

    public int com_rootid

Comment thread root ID



* Visibility: **public**


### com_status

    public int com_status

Status



* Visibility: **public**


### com_exparams

    public string com_exparams

Extended params



* Visibility: **public**


### dohtml

    public int dohtml

Use HTML ?



* Visibility: **public**


### dosmiley

    public int dosmiley

Use smiles?



* Visibility: **public**


### doxcode

    public int doxcode

Use xcodes?



* Visibility: **public**


### doimage

    public int doimage

Show images?



* Visibility: **public**


### dobr

    public int dobr

Do line breaks?



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_data_comment_Object::__construct(mixed handler, mixed data)

Constructor



* Visibility: **public**


#### Arguments
* handler **mixed**
* data **mixed**



### isRoot

    bool icms_data_comment_Object::isRoot()

Is this comment on the root level?



* Visibility: **public**



