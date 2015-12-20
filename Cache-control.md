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

## Automatic control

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

## Manual control

You cannot switch off automatic control, but you can use instead it manual control. It means, if you do not use manual control, flex will use automatic control.

### flex.settings.js

In your configuration file (flex.settings.js) you can switch off caching for all resources of for some bundles of resources.

    (function () {
        "use strict";
        var init = function () {
                flex.init({
                    resources: {
                        MODULES         : [
                            //List of modules
                        ],
                        EXTERNAL        : [
                            //List of external resources
                        ],
                        ASYNCHRONOUS    : [
                            {
                                resources: [
                                    //List of resources in bundle
                                ],
                                storage : false,
                                finish  : null
                            }
                        ],
                        USE_STORAGED    : true,
                    },
                });
            },
            start = function () {
                if (typeof flex !== 'undefined') {
                    init();
                } else {
                    setTimeout(start, 50);
                }
            };
        start();
    }());

Directive [**USE_STORAGED**] allows you switch off/on caching. It's global directive.

Also for each bundle in **ASYNCHRONOUS** you can use directive [**storage**] to switch off/on caching for resources in bundle.

In addition for each resource in **EXTERNAL** and **ASYNCHRONOUS** groups you can define your own [**hash**]

    (function () {
        "use strict";
        var init = function () {
                flex.init({
                    resources: {
                        MODULES         : [
                            //List of modules
                        ],
                        EXTERNAL        : [
                            { url: '/program/body.css', hash: 'HASHPROPERTY' },
                            { url: '/app/short.js',     hash: 'HASHPROPERTY' },
                        ],
                        ASYNCHRONOUS    : [
                            {
                                resources: [
                                    { url: '../jquery/jquery.min.js',  hash: 'HASHPROPERTY' },
                                    { url: '../highcharts.js',         after: ['../jquery/jquery.min.js'], hash: 'HASHPROPERTY' },
                                    { url: '../highcharts-more.js',    after: ['../highcharts.js'], hash: 'HASHPROPERTY' },
                                ],
                                storage : false,
                                finish  : null
                            }
                        ],
                        USE_STORAGED    : true,
                    },
                });
            },
            start = function () {
                if (typeof flex !== 'undefined') {
                    init();
                } else {
                    setTimeout(start, 50);
                }
            };
        start();
    }());

If you defined your own [hash] for some resource, flex will check actuality of resource by your [hash] and will update resource only if your hash is changed.

Remember, file flex.settings.js never cached. It means - any changes of this file will available on client side.

### flex.registry.modules.js

To get control on modules, you should define your hashes in module registry.

    (function() {
        "use strict";
        /*TODO: remove settings*/
        if (typeof flex !== 'undefined') {
            //Declaration of modules
            flex.libraries = {
                events  : {  source: 'KERNEL::flex.events.js', hash: 'HASHPROPERTY' },
                html    : {  source: 'KERNEL::flex.html.js',   hash: 'HASHPROPERTY' },
                css     : {
                    animation   : {  source: 'KERNEL::flex.css.animation.js', hash: 'HASHPROPERTY' },
                    events      : {  source: 'KERNEL::flex.css.events.js',    hash: 'HASHPROPERTY' },
                },
                ui      : {
                    window      : {
                        move    : {  source: 'KERNEL::flex.ui.window.move.js',     hash: 'HASHPROPERTY' },
                        resize  : {  source: 'KERNEL::flex.ui.window.resize.js',   hash: 'HASHPROPERTY' },
                        focus   : {  source: 'KERNEL::flex.ui.window.focus.js',    hash: 'HASHPROPERTY' },
                        maximize: {  source: 'KERNEL::flex.ui.window.maximize.js', hash: 'HASHPROPERTY' },
                    },
                    scrollbox   : {  source: 'KERNEL::flex.ui.scrollbox.js',      hash: 'HASHPROPERTY' },
                    areaswitcher: {  source: 'KERNEL::flex.ui.areaswitcher.js',   hash: 'HASHPROPERTY' },
                    arearesizer : {  source: 'KERNEL::flex.ui.arearesizer.js',    hash: 'HASHPROPERTY' },
                },
            };
        }
    }());

## Global control

Flex will reset whole cache in two cases:

* some cache's event is fired;
* global hash is changed;

In flex.settings.js you can define section with cache's events.

    (function () {
        "use strict";
        var init = function () {
                flex.init({
                    resources: {
                        MODULES         : [
                            //List of modules
                        ],
                        EXTERNAL        : [
                            //List of external resources
                        ],
                        ASYNCHRONOUS    : [
                            {
                                resources: [
                                    //List of resources in bundle
                                ],
                                storage : false,
                                finish  : null
                            }
                        ],
                        USE_STORAGED    : true,
                    },
                    cache       : {
                        reset   : {
                            //Reset whole cache if some new resource detected
                            ON_NEW_MODULE       : true ,
                            //Reset whole cache if some resource is updated
                            ON_UPDATED_MODULE   : false ,
                            //Reset whole cache if some new resource detected
                            ON_NEW_RESOURCE     : false ,
                            //Reset whole cache if some resource is updated
                            ON_UPDATED_RESOURCE : false ,
                            //Reset whole cache if some critical error was
                            ON_CRITICAL_ERROR   : true ,
                        }
                    },

                });
            },
            start = function () {
                if (typeof flex !== 'undefined') {
                    init();
                } else {
                    setTimeout(start, 50);
                }
            };
        start();
    }());

For example, with [**ON_NEW_MODULE**] in true, flex will clear whole cache if detect new module. 

And to have global control on cache, you can use parameter [**flexhash**]:

`<script type="text/javascript" src="/kernel/flex.core.js?flexhash=134"></script>`

If flex detects new value of [**flexhash**], flex will reset whole cache and reload all resources.