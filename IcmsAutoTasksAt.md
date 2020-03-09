##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
IcmsAutoTasksAt
===============

ImpressCMS AUTOTASKSs Library - AT Support




* Class name: IcmsAutoTasksAt
* Namespace:
* Parent class: [icms_sys_autotasks_System](icms_sys_autotasks_System)







Methods
-------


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




### getCommandLine

    mixed IcmsAutoTasksAt::getCommandLine()





* Visibility: **public**




### getProcessId

    mixed IcmsAutoTasksAt::getProcessId()





* Visibility: **public**




### needStart

    mixed icms_sys_autotasks_ISystem::needStart()

Checks if need set new timer when automated task object was executed

 @return bool

* Visibility: **public**
* This method is defined by [icms_sys_autotasks_ISystem](icms_sys_autotasks_ISystem)




### getConfigArray

    mixed IcmsAutoTasksAt::getConfigArray()





* Visibility: **public**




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



