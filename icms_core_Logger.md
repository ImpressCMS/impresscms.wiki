##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_core_Logger
===============

Proxy logger class to add some compatibility stuff with older ICMS versions




* Class name: icms_core_Logger
* Namespace:
* Parent class: Monolog\Logger





Properties
----------


### $timers

    public array $timers = []

Started timers list



* Visibility: **public**


Methods
-------


### instance

    static icms_core_Logger::instance()

Get a instance for default logger



* Visibility: **public**
* This method is **static**.




### enableRendering

    mixed icms_core_Logger::enableRendering()

Enable logger output



* Visibility: **public**




### disableRendering

    mixed icms_core_Logger::disableRendering()

Disable logger output rendering.



* Visibility: **public**




### getDebugHandlersFromConfig

    \ProcessableHandlerInterface[] icms_core_Logger::getDebugHandlersFromConfig()

Gets handlers from env variable DEBUG_TOOL



* Visibility: **protected**




### log

    mixed icms_core_Logger::log(mixed level, mixed message, array context)





* Visibility: **public**


#### Arguments
* level **mixed**
* message **mixed**
* context **array**



### disableLogger

    mixed icms_core_Logger::disableLogger()

Disabling logger



* Visibility: **public**




### startTime

    mixed icms_core_Logger::startTime(string name)

Start a timer



* Visibility: **public**


#### Arguments
* name **string** - &lt;p&gt;name of the timers&lt;/p&gt;



### stopTime

    mixed icms_core_Logger::stopTime(string name)

Stop a timer and prints to log



* Visibility: **public**


#### Arguments
* name **string** - &lt;p&gt;name of the timers&lt;/p&gt;



### addQuery

    mixed icms_core_Logger::addQuery(string sql, string error, int errno)

Log a database query



* Visibility: **public**


#### Arguments
* sql **string** - &lt;p&gt;SQL string&lt;/p&gt;
* error **string** - &lt;p&gt;error message (if any)&lt;/p&gt;
* errno **int** - &lt;p&gt;error number (if any)&lt;/p&gt;



### addBlock

    mixed icms_core_Logger::addBlock(string name, bool cached, int cachetime)

Log display of a block



* Visibility: **public**


#### Arguments
* name **string** - &lt;p&gt;name of the block&lt;/p&gt;
* cached **bool** - &lt;p&gt;was the block cached?&lt;/p&gt;
* cachetime **int** - &lt;p&gt;cachetime of the block&lt;/p&gt;



### addExtra

    mixed icms_core_Logger::addExtra(string name, int msg)

Log extra info



* Visibility: **public**


#### Arguments
* name **string** - &lt;p&gt;name&lt;/p&gt;
* msg **int** - &lt;p&gt;message&lt;/p&gt;



### addDeprecated

    mixed icms_core_Logger::addDeprecated(string msg)

Marks as deprecated



* Visibility: **public**


#### Arguments
* msg **string** - &lt;p&gt;Message/reason for deprecating&lt;/p&gt;



### handleError

    mixed icms_core_Logger::handleError(int errorNumber, string message, string file, string line)

Error handling



* Visibility: **public**


#### Arguments
* errorNumber **int**
* message **string**
* file **string**
* line **string**



### sanitizePath

    string icms_core_Logger::sanitizePath(string path)

Sanitize path / url to file in erorr report



* Visibility: **protected**


#### Arguments
* path **string** - &lt;p&gt;path to sanitize&lt;/p&gt;



### render

    string icms_core_Logger::render(string output)

Output buffering callback inserting logger dump in page output



* Visibility: **public**


#### Arguments
* output **string**



### dump

    string icms_core_Logger::dump(string mode)

Prints the logger output data



* Visibility: **public**


#### Arguments
* mode **string**



### dumpTime

    float icms_core_Logger::dumpTime(string name)

Gets the execution time of specific timer



* Visibility: **public**


#### Arguments
* name **string** - &lt;p&gt;name of the counter&lt;/p&gt;


