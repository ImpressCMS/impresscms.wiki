##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_Metagen
===============

Generates META tags




* Class name: icms_ipf_Metagen
* Namespace:





Properties
----------


### $_myts

    public \icms_core_Textsanitizer $_myts

Instance of icms_core_Textsanitizer



* Visibility: **public**


### $_title

    public string $_title

Title



* Visibility: **public**


### $_original_title

    public string $_original_title

Original title



* Visibility: **public**


### $_keywords

    public string $_keywords

Keywords



* Visibility: **public**


### $_meta_description

    public string $_meta_description

Meta description



* Visibility: **public**


### $_categoryPath

    public string $_categoryPath

Category path



* Visibility: **public**


### $_description

    public string $_description

Description



* Visibility: **public**


### $_minChar

    public int $_minChar = 4

Min chars



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_ipf_Metagen::__construct(string title, string keywords, string description, string categoryPath)

Constructor for icms_ipf_Metagen



* Visibility: **public**


#### Arguments
* title **string** - &lt;p&gt;Page title&lt;/p&gt;
* keywords **string** - &lt;p&gt;List of meta keywords&lt;/p&gt;
* description **string** - &lt;p&gt;Meta description&lt;/p&gt;
* categoryPath **string** - &lt;p&gt;Category path&lt;/p&gt;



### emptyString

    bool icms_ipf_Metagen::emptyString(mixed var)

Return true if the string is length > 0



* Visibility: **public**


#### Arguments
* var **mixed**



### generateSeoTitle

    string icms_ipf_Metagen::generateSeoTitle(mixed title, mixed withExt)

Create a title for the short_url field of an article



* Visibility: **public**


#### Arguments
* title **mixed**
* withExt **mixed**



### html2text

    string icms_ipf_Metagen::html2text(document)





* Visibility: **public**


#### Arguments
* document **mixed**



### setTitle

    mixed icms_ipf_Metagen::setTitle(string title)

Sets the title property



* Visibility: **public**


#### Arguments
* title **string**



### setKeywords

    mixed icms_ipf_Metagen::setKeywords(string keywords)

Sets the keyword property



* Visibility: **public**


#### Arguments
* keywords **string**



### setCategoryPath

    mixed icms_ipf_Metagen::setCategoryPath(string categoryPath)

Sets the categoryPath property



* Visibility: **public**


#### Arguments
* categoryPath **string**



### setDescription

    mixed icms_ipf_Metagen::setDescription(string description)

Sets the description property



* Visibility: **public**


#### Arguments
* description **string**



### createTitleTag

    mixed icms_ipf_Metagen::createTitleTag()

An empty function



* Visibility: **public**




### purifyText

    string icms_ipf_Metagen::purifyText(string text, bool keyword)

Cleans the provided text, a wrapper for icms_purifyText



* Visibility: **public**


#### Arguments
* text **string** - &lt;p&gt;Text to be cleaned&lt;/p&gt;
* keyword **bool** - &lt;p&gt;Whether the provided string is a keyword, or not&lt;/p&gt;



### createMetaDescription

    string icms_ipf_Metagen::createMetaDescription(int maxWords)

Creates a meta description



* Visibility: **public**


#### Arguments
* maxWords **int** - &lt;p&gt;Maximum number of words for the description&lt;/p&gt;



### findMetaKeywords

    array icms_ipf_Metagen::findMetaKeywords(\steing text, int minChar)

Generates a list of keywords from the provided text



* Visibility: **public**


#### Arguments
* text **steing** - &lt;p&gt;Text to parse&lt;/p&gt;
* minChar **int** - &lt;p&gt;Minimum word length for the keywords&lt;/p&gt;



### createMetaKeywords

    string icms_ipf_Metagen::createMetaKeywords()

Creates a string of keywords



* Visibility: **public**




### autoBuildMeta_keywords

    mixed icms_ipf_Metagen::autoBuildMeta_keywords()

An empty function



* Visibility: **public**




### buildAutoMetaTags

    mixed icms_ipf_Metagen::buildAutoMetaTags()

Generates keywords, description and title, setting the associated properties



* Visibility: **public**




### createMetaTags

    mixed icms_ipf_Metagen::createMetaTags()

Assigns the meta tags to the template



* Visibility: **public**



