# Cache controller
Functions of cache controller:
* prepare resources (JS and CSS) for saving in cache
* save resources on client-side
* update cache of resource, if resource was updated

Types of control
* automatic
* manual
* global
* mixed

Automatic control

To understand logic of control, let's see on actions of flex:

_Page is loaded first time on client._ 

1. Flex get content of JS and CSS files;

2. Flex saves content of JS and CSS files on client side;

3. Flex creates hashes list based on file sizes;

_Second and next loading of page._ 

1. Flex prevents loading files from server and restores files from cache;

2. Flex gets information (from server) about actual sizes of files

3. Flex updates hashes list of all files

4. If some file was updated (on server), flex "reset" hash of such file, remove file from cache and reload page to load it again with actual version of file.

Pay your attention, last step, when flex reload page, takes minimum time and user will not notice reloading of page.