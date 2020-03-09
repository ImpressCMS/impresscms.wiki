##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_ipf_Highlighter
===============

This class highlight the chosen keywords in the current output buffer




* Class name: icms_ipf_Highlighter
* Namespace:





Properties
----------


### $preg_keywords

    private string $preg_keywords

PREG keywords



* Visibility: **private**


### $keywords

    private string $keywords

Keywords



* Visibility: **private**


### $singlewords

    private bool $singlewords = \false

Single words?



* Visibility: **private**


### $replace_callback

    private null $replace_callback = \null

Replace callback



* Visibility: **private**


### $content

    public string $content

Content



* Visibility: **public**


Methods
-------


### __construct

    mixed icms_ipf_Highlighter::__construct(string keywords, bool singlewords, callable replace_callback)

Main constructor

This is the main constructor of keyhighlighter class. <br />
It's the only public method of the class.

* Visibility: **public**


#### Arguments
* keywords **string** - &lt;p&gt;the keywords you want to highlight&lt;/p&gt;
* singlewords **bool** - &lt;p&gt;specify if it has to highlight also the single words.&lt;/p&gt;
* replace_callback **callable** - &lt;p&gt;a custom callback for keyword highlight.
&lt;code&gt;
&lt;?php
require &#039;keyhighlighter.class.php&#039; ;&lt;/p&gt;
&lt;p&gt;function my_highlighter ($matches) {
return &#039;&lt;span style=&quot;font-weight: bolder; color: #FF0000;&quot;&gt;&#039; . $matches[0] . &#039;&lt;/span&gt;&#039;;
}&lt;/p&gt;
&lt;p&gt;new keyhighlighter (&#039;W3C&#039;, false, &#039;my_highlighter&#039;);
readfile (&#039;&lt;a href=&quot;http://www.w3c.org/&quot;&gt;http://www.w3c.org/&lt;/a&gt;&#039;);&lt;/p&gt;
&lt;p&gt;&lt;/code&gt;&lt;/p&gt;



### replace

    mixed icms_ipf_Highlighter::replace(mixed replace_matches)





* Visibility: **private**


#### Arguments
* replace_matches **mixed**



### highlight

    mixed icms_ipf_Highlighter::highlight(mixed buffer)





* Visibility: **private**


#### Arguments
* buffer **mixed**


