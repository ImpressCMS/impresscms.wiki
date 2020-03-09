##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
icms_core_Filesystem
===============

A static class for file system functions

Using a static class instead of a include file with global functions, along with
autoloading of classes, reduces the memory usage and only includes files when needed.


* Class name: icms_core_Filesystem
* Namespace:







Methods
-------


### chmod

    bool icms_core_Filesystem::chmod(string target, int mode)

Change the permission of a file or folder
Replaces icms_chmod()



* Visibility: **public**
* This method is **static**.


#### Arguments
* target **string** - &lt;p&gt;target file or folder&lt;/p&gt;
* mode **int** - &lt;p&gt;permission&lt;/p&gt;



### mkdir

    bool icms_core_Filesystem::mkdir(string target, int mode, string base, array metachars)

Safely create a folder and any folders in between
Replaces icms_mkdir()



* Visibility: **public**
* This method is **static**.


#### Arguments
* target **string** - &lt;p&gt;path to the folder to be created&lt;/p&gt;
* mode **int** - &lt;p&gt;permissions to set on the folder. This is affected by umask in effect&lt;/p&gt;
* base **string** - &lt;p&gt;root location for the folder, ICMS_ROOT_PATH, for example&lt;/p&gt;
* metachars **array** - &lt;p&gt;Characters to exclude from a valid path name&lt;/p&gt;



### cleanFolders

    mixed icms_core_Filesystem::cleanFolders(string dir, bool remove_admin_cache)

Removes the content of a folder.

Replaces icms_clean_folders()

* Visibility: **public**
* This method is **static**.


#### Arguments
* dir **string** - &lt;p&gt;The folder path to cleaned. Must be an array like: array(&#039;cache&#039; =&gt; ICMS_CACHE_PATH . &quot;/&quot;);&lt;/p&gt;
* remove_admin_cache **bool** - &lt;p&gt;True to remove admin cache, if required.&lt;/p&gt;



### cleanWriteFolders

    mixed icms_core_Filesystem::cleanWriteFolders()

Clean up all writable folders
Replaces icms_cleaning_write_folders()



* Visibility: **public**
* This method is **static**.




### copyRecursive

    bool icms_core_Filesystem::copyRecursive(string source, string dest)

Copy a file, or a folder and its contents
Replaces icms_copyr()



* Visibility: **public**
* This method is **static**.


#### Arguments
* source **string** - &lt;p&gt;The source&lt;/p&gt;
* dest **string** - &lt;p&gt;The destination&lt;/p&gt;



### deleteFile

    bool icms_core_Filesystem::deleteFile(string dirname)

Deletes a file
Replaces icms_deleteFile()



* Visibility: **public**
* This method is **static**.


#### Arguments
* dirname **string** - &lt;p&gt;path of the file&lt;/p&gt;



### copyStream

    bool icms_core_Filesystem::copyStream(string src, string dest)

Copy a file, or a folder and its contents from a website to your host
Replaces icms_stream_copy()



* Visibility: **public**
* This method is **static**.


#### Arguments
* src **string** - &lt;p&gt;The source&lt;/p&gt;
* dest **string** - &lt;p&gt;The destination&lt;/p&gt;



### deleteRecursive

    bool icms_core_Filesystem::deleteRecursive(string dir, bool deleteRootToo)

Recursively delete a directory or its contents
Replaces icms_unlinkRecursive()



* Visibility: **public**
* This method is **static**.


#### Arguments
* dir **string** - &lt;p&gt;Directory name&lt;/p&gt;
* deleteRootToo **bool** - &lt;p&gt;Delete specified top-level directory as well&lt;/p&gt;



### writeIndexFile

    bool icms_core_Filesystem::writeIndexFile(string path)

Writes index file
Replaces xoops_write_index_file() from cp_functions.php



* Visibility: **public**
* This method is **static**.


#### Arguments
* path **string** - &lt;p&gt;path to the file to write&lt;/p&gt;



### generateChecksum

    mixed icms_core_Filesystem::generateChecksum()

Create a checksum file for your installation directory



* Visibility: **public**
* This method is **static**.




### validateChecksum

    mixed icms_core_Filesystem::validateChecksum()

Validate the current installation directory against an existing checksum file
This reports any changes to your installation directory - added, removed or changed files



* Visibility: **public**
* This method is **static**.




### getDirList

    array icms_core_Filesystem::getDirList(string dirname, array ignore, bool hideDot)

Gets a list of all directories within a path



* Visibility: **public**
* This method is **static**.


#### Arguments
* dirname **string** - &lt;p&gt;A path to a directory&lt;/p&gt;
* ignore **array** - &lt;p&gt;A list of folders to ignore&lt;/p&gt;
* hideDot **bool** - &lt;p&gt;Hide folders starting with a dot?&lt;/p&gt;



### getFileList

    array icms_core_Filesystem::getFileList(string dirname, string prefix, array extension, bool hideDot)

Get a list of files in a directory

This can be used for several different situations -
To retrieve an array of images, use getFileList($dirname, $prefix, array('gif', 'jpg', 'png'))
To retrieve an array of fonts, use getFileList($dirname, $prefix, array('ttf'))
To retrieve an array of HTML files, use getFileList($dirname, $prefix, array('html', 'htm', 'xhtml'))

* Visibility: **public**
* This method is **static**.


#### Arguments
* dirname **string** - &lt;p&gt;A path to a directory&lt;/p&gt;
* prefix **string** - &lt;p&gt;A prefix to add to the beginning of the file names&lt;/p&gt;
* extension **array** - &lt;p&gt;Filter the list by these extensions&lt;/p&gt;
* hideDot **bool** - &lt;p&gt;Hide files starting with a dot?&lt;/p&gt;



### writeFile

    bool icms_core_Filesystem::writeFile(string contents, string filename, string extension, string location, bool overwrite)

Create and write contents to a file

General file system permissions apply
- if the file exists, you need write permissions for the file
- if the file does not exist, you need write permissions for the path

* Visibility: **public**
* This method is **static**.


#### Arguments
* contents **string** - &lt;p&gt;The contents to be written to the file&lt;/p&gt;
* filename **string** - &lt;p&gt;The filename&lt;/p&gt;
* extension **string** - &lt;p&gt;The extension of the new file&lt;/p&gt;
* location **string** - &lt;p&gt;The path to the new file&lt;/p&gt;
* overwrite **bool** - &lt;p&gt;If TRUE, overwrite any existing file. If FALSE, append to any existing file&lt;/p&gt;



### combineFiles

    mixed icms_core_Filesystem::combineFiles(array files, string type, bool minimize, bool replace, int maxage, string location)

Combine several files of the same type (css or js) and write to a single file



* Visibility: **public**
* This method is **static**.


#### Arguments
* files **array** - &lt;p&gt;An array of files, with the URI of the file as the key&lt;/p&gt;
* type **string** - &lt;p&gt;Common extension of the files (css or js)&lt;/p&gt;
* minimize **bool** - &lt;p&gt;If TRUE, minimize the file (reduce whitespace and line breaks, default is FALSE&lt;/p&gt;
* replace **bool** - &lt;p&gt;If TRUE, replace any existing file with an updated version&lt;/p&gt;
* maxage **int** - &lt;p&gt;Maximum age, in seconds, of the file before updating. Default 0 = never expire. $replace value overrides $maxage&lt;/p&gt;
* location **string** - &lt;p&gt;Path of the output file&lt;/p&gt;



### rename

    mixed icms_core_Filesystem::rename(\str oldname, \str newname, bool overwrite)

Rename or relocate a file or directory

General file system permissions apply
- if the file exists, you need write permissions for the file
- if the file does not exist, you need write permissions for the path

* Visibility: **public**
* This method is **static**.


#### Arguments
* oldname **str** - &lt;p&gt;File or directory to rename, with path&lt;/p&gt;
* newname **str** - &lt;p&gt;New name, with full path&lt;/p&gt;
* overwrite **bool** - &lt;p&gt;If TRUE, overwrite an existing file with the same name&lt;/p&gt;



### getImgList

    mixed icms_core_Filesystem::getImgList(mixed dirname, mixed prefix, mixed extension)





* Visibility: **public**
* This method is **static**.


#### Arguments
* dirname **mixed**
* prefix **mixed**
* extension **mixed**



### getFontList

    mixed icms_core_Filesystem::getFontList(mixed dirname, mixed prefix, mixed extension)





* Visibility: **public**
* This method is **static**.


#### Arguments
* dirname **mixed**
* prefix **mixed**
* extension **mixed**



### getPhpFiles

    mixed icms_core_Filesystem::getPhpFiles(mixed dirname, mixed prefix, mixed extension)





* Visibility: **public**
* This method is **static**.


#### Arguments
* dirname **mixed**
* prefix **mixed**
* extension **mixed**



### getHtmlFiles

    mixed icms_core_Filesystem::getHtmlFiles(mixed dirname, mixed prefix, mixed extension)





* Visibility: **public**
* This method is **static**.


#### Arguments
* dirname **mixed**
* prefix **mixed**
* extension **mixed**


