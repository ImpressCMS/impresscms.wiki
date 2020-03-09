##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
ImpressCMS\Modules\System\Controller\info
===============

Gives some information for end user




* Class name: info
* Namespace: ImpressCMS\Modules\System\Controller
* Parent class: [icms_controller_Object](icms_controller_Object)



Constants
----------


### PARAMS_FORMAT

    const PARAMS_FORMAT = /{@param}/{@value}







Methods
-------


### getVersion

    \icms_response_Text ImpressCMS\Modules\System\Controller\info::getVersion()

Returns version of ImpressCMS



* Visibility: **public**




### getEcho

    \icms_response_Text ImpressCMS\Modules\System\Controller\info::getEcho(string msg)

Echo same message



* Visibility: **public**


#### Arguments
* msg **string**



### getServerTime

    \icms_response_Events ImpressCMS\Modules\System\Controller\info::getServerTime()

Returns live server time stream



* Visibility: **public**



