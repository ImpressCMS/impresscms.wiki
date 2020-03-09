##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_form_elements_Captcha
===============

CAPTCHA form element

Usage

For form creation:
Add form element where proper: $form->addElement(new icms_form_elements_Captcha($caption, $name, $skipmember, ...);

For verification:
$icmsCaptcha = icms_form_elements_captcha_Object::instance();
if (!$icmsCaptcha->verify()) {
  echo $icmsCaptcha->getMessage();
  ...
}


* Class name: icms_form_elements_Captcha
* Namespace:
* Parent class: icms_form_Element





Properties
----------


### $_captchaHandler

    private mixed $_captchaHandler





* Visibility: **private**


Methods
-------


### __construct

    mixed icms_form_elements_Captcha::__construct(string caption, string name, bool skipmember, int numchar, int minfontsize, int maxfontsize, int backgroundtype, int backgroundnum)





* Visibility: **public**


#### Arguments
* caption **string** - &lt;p&gt;Caption of the form element, default value is defined in captcha/language/&lt;/p&gt;
* name **string** - &lt;p&gt;Name for the input box&lt;/p&gt;
* skipmember **bool** - &lt;p&gt;Skip CAPTCHA check for members&lt;/p&gt;
* numchar **int** - &lt;p&gt;Number of characters in image mode, and input box size for text mode&lt;/p&gt;
* minfontsize **int** - &lt;p&gt;Minimum font-size of characters in image mode&lt;/p&gt;
* maxfontsize **int** - &lt;p&gt;Maximum font-size of characters in image mode&lt;/p&gt;
* backgroundtype **int** - &lt;p&gt;Background type in image mode: 0 - bar; 1 - circle; 2 - line; 3 - rectangle; 4 - ellipse; 5 - polygon; 100 - generated from files&lt;/p&gt;
* backgroundnum **int** - &lt;p&gt;Number of background images in image mode&lt;/p&gt;



### setConfig

    \icms_form_elements_captcha_Object icms_form_elements_Captcha::setConfig(string name, string val)

Sets the Config



* Visibility: **public**


#### Arguments
* name **string** - &lt;p&gt;Config Name&lt;/p&gt;
* val **string** - &lt;p&gt;Config Value&lt;/p&gt;



### render

    mixed icms_form_elements_Captcha::render()





* Visibility: **public**



