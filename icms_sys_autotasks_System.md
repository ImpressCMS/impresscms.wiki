##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_sys_autotasks_System
===============

ImpressCMS AUTOTASKSs Library - Base class




* Class name: icms_sys_autotasks_System
* Namespace:
* This is an **abstract** class
* This class implements: [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)






Methods
-------


### getName

    string icms_sys_autotasks_ISystem::getName()

Gets current system name



* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)




### needExecution

    bool icms_sys_autotasks_ISystem::needExecution()

Returns if handler needs to be executed



* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)




### needExit

    bool icms_sys_autotasks_ISystem::needExit()

Returns if script must end when there is all tasks executed



* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)




### canRun

    bool icms_sys_autotasks_ISystem::canRun()

check if can run



* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)




### start

    bool icms_sys_autotasks_ISystem::start(int interval)

Set Checking Interval (if not enabled enables automated tasks system



* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)


#### Arguments
* interval **int** - &lt;p&gt;interval of checking for new tasks&lt;/p&gt;



### stop

    bool icms_sys_autotasks_ISystem::stop()

Stops automated tasks system



* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)




### isEnabled

    bool icms_sys_autotasks_ISystem::isEnabled()

checks if core is enabled



* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)




### needStart

    mixed icms_sys_autotasks_ISystem::needStart()

Checks if need set new timer when automated task object was executed

 @return bool

* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)



