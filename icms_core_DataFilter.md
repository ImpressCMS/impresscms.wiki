##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_core_DataFilter
===============

Class to filter Data




* Class name: icms_core_DataFilter
* Namespace:





Properties
----------


### $displaySmileys

    public mixed $displaySmileys = array()





* Visibility: **public**
* This property is **static**.


### $allSmileys

    public mixed $allSmileys = array()





* Visibility: **public**
* This property is **static**.


Methods
-------


### __construct

    mixed icms_core_DataFilter::__construct()





* Visibility: **public**




### filterDebugInfo

    mixed icms_core_DataFilter::filterDebugInfo(text, msg)





* Visibility: **public**
* This method is **static**.


#### Arguments
* text **mixed**
* msg **mixed**



### _filterImgUrl

    string icms_core_DataFilter::_filterImgUrl(array matches)

Filters out invalid strings included in URL, if any



* Visibility: **public**
* This method is **static**.


#### Arguments
* matches **array**



### checkUrlString

    bool icms_core_DataFilter::checkUrlString(string text)

Checks if invalid strings are included in URL



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### nl2Br

    string icms_core_DataFilter::nl2Br(string text)

Convert linebreaks to <br /> tags



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### htmlSpecialChars

    string icms_core_DataFilter::htmlSpecialChars(string text)

for displaying data in html textbox forms



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### undoHtmlSpecialChars

    string icms_core_DataFilter::undoHtmlSpecialChars(string text)

Reverses htmlSpecialChars



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### htmlEntities

    string|string[]|null icms_core_DataFilter::htmlEntities(string text)

Converts text string with HTML entities



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string** - &lt;p&gt;Text to add HTML entities&lt;/p&gt;



### addSlashes

    string icms_core_DataFilter::addSlashes(string text)

Note: magic_quotes_gpc and magic_quotes_runtime are deprecated as of PHP5.3.0



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### stripSlashesGPC

    string icms_core_DataFilter::stripSlashesGPC(string text)

Note: magic_quotes_gpc and magic_quotes_runtime are deprecated as of PHP5.3.0
	does that mean we can remove this function once 5.3 is minimum req?
if magic_quotes_gpc is on, strip back slashes



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### cleanArray

    array icms_core_DataFilter::cleanArray(mixed arr)

Filters Multidimensional Array Recursively removing keys with empty values



* Visibility: **public**
* This method is **static**.


#### Arguments
* arr **mixed**



### checkVar

    mixed icms_core_DataFilter::checkVar(data, type, options1, options2)





* Visibility: **public**
* This method is **static**.


#### Arguments
* data **mixed**
* type **mixed**
* options1 **mixed**
* options2 **mixed**



### checkVarArray

    array icms_core_DataFilter::checkVarArray(array input, array filters, bool strict)

Filter an array of variables, such as $_GET or $_POST, using a set of filters.

Any items in the input array not found in the filter array will be filtered as
a string.

* Visibility: **public**
* This method is **static**.


#### Arguments
* input **array** - &lt;p&gt;items to be filtered&lt;/p&gt;
* filters **array** - &lt;p&gt;the keys of this array should match the keys in
the input array and the values should be valid types
for the checkVar method&lt;/p&gt;
* strict **bool** - &lt;p&gt;when TRUE (default), items not in the filter array will be discarded
when FALSE, items not in the filter array will be filtered as strings and included&lt;/p&gt;



### filterTextareaInput

    string icms_core_DataFilter::filterTextareaInput(string text)

Filters textarea form data for INPUt to DB (text only!!)
For HTML please use icms_core_HTMLFilter::filterHTMLinput()



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### filterTextareaDisplay

    string icms_core_DataFilter::filterTextareaDisplay(string text, bool smiley, bool icode, bool image, bool br)

Filters textarea for DISPLAY purposes (text only!!)
For HTML please use icms_core_HTMLFilter::filterHTMLdisplay()



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**
* smiley **bool** - &lt;p&gt;allow smileys?&lt;/p&gt;
* icode **bool** - &lt;p&gt;allow icmscode?&lt;/p&gt;
* image **bool** - &lt;p&gt;allow inline images?&lt;/p&gt;
* br **bool** - &lt;p&gt;convert linebreaks?&lt;/p&gt;



### filterHTMLinput

    string icms_core_DataFilter::filterHTMLinput(string html, bool smiley, bool icode, bool image, mixed br)

Filters HTML form data for INPUT to DB



* Visibility: **public**
* This method is **static**.


#### Arguments
* html **string**
* smiley **bool** - &lt;p&gt;allow smileys?&lt;/p&gt;
* icode **bool** - &lt;p&gt;allow icmscode?&lt;/p&gt;
* image **bool** - &lt;p&gt;allow inline images?&lt;/p&gt;
* br **mixed**



### filterHTMLdisplay

    string icms_core_DataFilter::filterHTMLdisplay(string html, bool icode, mixed br)

Filters HTML form data for Display Only
we don't really require the icmscode stuff, but we need to for content already in the DB before
we start filtering on INPUT instead of OUTPUT!!



* Visibility: **public**
* This method is **static**.


#### Arguments
* html **string**
* icode **bool** - &lt;p&gt;allow icmscode?&lt;/p&gt;
* br **mixed**



### codeDecode

    string icms_core_DataFilter::codeDecode(string text, bool allowimage)

Replace icmsCodes with their equivalent HTML formatting



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**
* allowimage **bool** - &lt;p&gt;Allow images in the text?
On FALSE, uses links to images.&lt;/p&gt;



### makeClickable

    string icms_core_DataFilter::makeClickable(string text)

Make links in the text clickable



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### smiley

    mixed icms_core_DataFilter::smiley(message)





* Visibility: **public**
* This method is **static**.


#### Arguments
* message **mixed**



### getSmileys

    mixed icms_core_DataFilter::getSmileys(mixed all)





* Visibility: **public**
* This method is **static**.


#### Arguments
* all **mixed**



### censorString

    string icms_core_DataFilter::censorString(string text)

Replaces banned words in a string with their replacements



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string**



### codePreConv

    mixed icms_core_DataFilter::codePreConv(mixed text, mixed imcode)





* Visibility: **public**
* This method is **static**.


#### Arguments
* text **mixed**
* imcode **mixed**



### codeConv

    string icms_core_DataFilter::codeConv(string text, int imcode, int image)

Converts text to imcode



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string** - &lt;p&gt;Text to convert&lt;/p&gt;
* imcode **int** - &lt;p&gt;Is the code Xcode?&lt;/p&gt;
* image **int** - &lt;p&gt;configuration for the purifier&lt;/p&gt;



### codeSanitizer

    string icms_core_DataFilter::codeSanitizer(string str, string image)

Sanitizes decoded string



* Visibility: **public**
* This method is **static**.


#### Arguments
* str **string** - &lt;p&gt;String to sanitize&lt;/p&gt;
* image **string** - &lt;p&gt;Is the string an image&lt;/p&gt;



### codeDecode_extended

    string icms_core_DataFilter::codeDecode_extended(string text, int allowimage)

This function gets allowed plugins from DB and loads them in the sanitizer



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string** - &lt;p&gt;Plugin name&lt;/p&gt;
* allowimage **int** - &lt;p&gt;Allow image?&lt;/p&gt;



### loadExtension

    bool icms_core_DataFilter::loadExtension(string name)

loads the textsanitizer plugins



* Visibility: **public**
* This method is **static**.


#### Arguments
* name **string** - &lt;p&gt;Name of the extension to load&lt;/p&gt;



### executeExtension

    string icms_core_DataFilter::executeExtension(string name, string text)

Executes file with a certain extension using call_user_func_array



* Visibility: **public**
* This method is **static**.


#### Arguments
* name **string** - &lt;p&gt;Name of the file to load&lt;/p&gt;
* text **string** - &lt;p&gt;Text to show if the function doesn&#039;t exist&lt;/p&gt;



### textsanitizer_syntaxhighlight

    string icms_core_DataFilter::textsanitizer_syntaxhighlight(string text)

Syntaxhighlight the code



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string** - &lt;p&gt;purifies (lightly) and then syntax highlights the text&lt;/p&gt;



### textsanitizer_php_highlight

    string icms_core_DataFilter::textsanitizer_php_highlight(string text)

Syntaxhighlight the code using PHP highlight



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string** - &lt;p&gt;Text to highlight&lt;/p&gt;



### textsanitizer_geshi_highlight

    string icms_core_DataFilter::textsanitizer_geshi_highlight(string text)

Syntaxhighlight the code using Geshi highlight



* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string** - &lt;p&gt;The text to highlight&lt;/p&gt;



### icms_trim

    string icms_core_DataFilter::icms_trim(string text)

Trims certain text

Replaces include/functions.php :: xoops_trim()

* Visibility: **public**
* This method is **static**.


#### Arguments
* text **string** - &lt;p&gt;The Text to trim&lt;/p&gt;



### utf8_strrev

    string icms_core_DataFilter::utf8_strrev(string str, string reverse)

Function to reverse given text with utf-8 character sets

credit for this function should goto lwc courtesy of php.net.

* Visibility: **public**
* This method is **static**.


#### Arguments
* str **string** - &lt;p&gt;The text to be reversed.&lt;/p&gt;
* reverse **string** - &lt;p&gt;TRUE will reverse everything including numbers, FALSE will reverse text only but numbers will be left intact.
example: when TRUE: impresscms 2008 &gt; 8002 smcsserpmi, FALSE: impresscms 2008 &gt; 2008 smcsserpmi&lt;/p&gt;



### icms_substr

    string icms_core_DataFilter::icms_substr(string str, int start, int length, string trimmarker)

Returns the portion of string specified by the start and length parameters.

If $trimmarker is supplied, it is appended to the return string.
This function works fine with multi-byte characters if mb_* functions exist on the server.

Replaces legacy include/functions.php :: xoops_substr()

* Visibility: **public**
* This method is **static**.


#### Arguments
* str **string**
* start **int**
* length **int**
* trimmarker **string**



### priv_checkVar

    mixed icms_core_DataFilter::priv_checkVar(mixed data, mixed type, mixed options1, mixed options2)

Private Function checks & Validates Data



* Visibility: **private**
* This method is **static**.


#### Arguments
* data **mixed**
* type **mixed**
* options1 **mixed**
* options2 **mixed**



### priv_smiley

    string icms_core_DataFilter::priv_smiley(string message)

Replace emoticons in the message with smiley images



* Visibility: **private**
* This method is **static**.


#### Arguments
* message **string**



### priv_getSmileys

    array icms_core_DataFilter::priv_getSmileys(bool all)

Get the smileys



* Visibility: **private**
* This method is **static**.


#### Arguments
* all **bool**


