##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
ImpressCMS\Core\Providers\DatabaseServiceProvider
===============

Database service provider




* Class name: DatabaseServiceProvider
* Namespace: ImpressCMS\Core\Providers
* Parent class: League\Container\ServiceProvider\AbstractServiceProvider





Properties
----------


### $provides

    protected mixed $provides = [db, xoopsDB, db-connection-1]





* Visibility: **protected**


Methods
-------


### register

    mixed ImpressCMS\Core\Providers\DatabaseServiceProvider::register()





* Visibility: **public**




### createDatabaseConnection

    \Aura\Sql\ExtendedPdoInterface ImpressCMS\Core\Providers\DatabaseServiceProvider::createDatabaseConnection(string type, string host, string user, string pass, persistentConnection, string|null name, string|null charset, string prefix, int port)

Create database connection



* Visibility: **protected**


#### Arguments
* type **string** - &lt;p&gt;Database type&lt;/p&gt;
* host **string** - &lt;p&gt;Hostname&lt;/p&gt;
* user **string** - &lt;p&gt;Username&lt;/p&gt;
* pass **string** - &lt;p&gt;Password&lt;/p&gt;
* persistentConnection **mixed** - &lt;p&gt;Use persistent connection?&lt;/p&gt;
* name **string|null** - &lt;p&gt;Database name&lt;/p&gt;
* charset **string|null** - &lt;p&gt;Charset used for connection&lt;/p&gt;
* prefix **string** - &lt;p&gt;Database tables prefix&lt;/p&gt;
* port **int** - &lt;p&gt;Port&lt;/p&gt;


