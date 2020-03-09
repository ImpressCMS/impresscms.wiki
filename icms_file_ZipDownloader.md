##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_file_ZipDownloader
===============

Handles compression of files in zip format and sending to the browser for download




* Class name: icms_file_ZipDownloader
* Namespace:
* Parent class: [icms_file_DownloadHandler](icms_file_DownloadHandler)





Properties
----------


### $mimetype

    protected mixed $mimetype





* Visibility: **protected**


### $ext

    protected mixed $ext





* Visibility: **protected**


### $archiver

    protected mixed $archiver





* Visibility: **protected**


Methods
-------


### __construct

    mixed icms_file_DownloadHandler::__construct()

Constructor



* Visibility: **public**
* This method is defined by [icms_file_DownloadHandler](icms_file_DownloadHandler)




### addFile

    mixed icms_file_DownloadHandler::addFile(string filepath, string newfilename)





* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_file_DownloadHandler](icms_file_DownloadHandler)


#### Arguments
* filepath **string**
* newfilename **string**



### addBinaryFile

    mixed icms_file_DownloadHandler::addBinaryFile(string filepath, string newfilename)

addBinaryFile()



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_file_DownloadHandler](icms_file_DownloadHandler)


#### Arguments
* filepath **string**
* newfilename **string**



### addFileData

    mixed icms_file_DownloadHandler::addFileData(mixed data, string filename, int time)

addFileData()



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_file_DownloadHandler](icms_file_DownloadHandler)


#### Arguments
* data **mixed**
* filename **string**
* time **int**



### addBinaryFileData

    mixed icms_file_DownloadHandler::addBinaryFileData(mixed data, string filename, int time)

addBinaryFileData()



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_file_DownloadHandler](icms_file_DownloadHandler)


#### Arguments
* data **mixed**
* filename **string**
* time **int**



### download

    mixed icms_file_DownloadHandler::download(string name, bool gzip)

download()



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [icms_file_DownloadHandler](icms_file_DownloadHandler)


#### Arguments
* name **string**
* gzip **bool**



### _header

    mixed icms_file_DownloadHandler::_header(string filename)

Send the HTTP header



* Visibility: **protected**
* This method is defined by [icms_file_DownloadHandler](icms_file_DownloadHandler)


#### Arguments
* filename **string**


