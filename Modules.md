You have two ways to create module within flex:
* Standard module;
* Extended module.

## Standard module
To create standard module, you should create JS file with next template:

    _append({
        //Name of your module - alias
        name        : 'my_module',
        require     : [
        //List of references of your module (will be loaded before this module)
            { url: 'PATH::my_module_1.js' },
            { url: 'PATH::my_module_2.js' },
            { url: 'kernel/css/short.css' }
        ],
        constructor : function () {
            //Here you can define constructor of your module
        },
        //Body of your module
        module      : function () { 
            var //All your modules will be placed in object [flex.libraries].
                //To get them you can call method [create], which will be attached automatically
                my_module_1 = flex.libraries.my_module_1.create(),
                my_module_2 = flex.libraries.my_module_2.create(),
                my_method   = null;
            my_method = function(){
                //Do somthing
            };
            return {
                my_method : my_method 
            };
        },
    });

Minimal definition 

    _append({
        //Name of your module - alias
        name    : 'my_module',
        module  : function () { 
            var my_method   = null;
            my_method = function(){
                //Do somthing
            };
            return {
                my_method : my_method 
            };
        },
    });
