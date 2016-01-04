Let’s create new [module](https://github.com/DmitryAstafyev/Flex/wiki/Modules) with one method, which add new attribute to node or return value of it.

        //Create your class of module
        var protofunction       = function () { };
        protofunction.prototype = function () {
            var methods         = null;
            methods = {
                attr : function(node, name, value){
                    if (node.setAttribute && name){
                         if (value){
                             node.setAttribute(name, value);
                         } else {
                             return node.getAttribute(name);
                         }
                    }
                    return null;
                }
            };
            return {
                attr : methods.attr 
            };
        };
        //Attach module to flex modules controller
        flex.modules.attach({
            //Name of your module
            name            : 'nodes',
            //Link to your module's class
            protofunction   : protofunction,
        });

Now in some other module you can use your [nodes] module

            //Create your class of module
            var protofunction       = function () { };
            protofunction.prototype = function () {
                var //Link to module
                    nodes   = flex.libraries.nodes.create(),
                    //Variables
                    methods = null;
                methods = {
                    init : function(){
                        var node  = document.getElementById('some_node_id'),
                            value = null;
                        //Set attribute
                        nodes.attr(node, 'data-my-attr', 'nothing');
                        //Read attribute
                        value = nodes.attr(node, 'data-my-attr');
                    }
                };
                return {
                    init : methods.init
                };
            };
            //Attach module to flex modules controller
            flex.modules.attach({
                name            : 'other_module',
                protofunction   : protofunction,
                reference       : function () {
                    //Define reference
                    flex.libraries.nodes();
                },
            });