# Files

Core of flex is in _flex.core.js_. This is file will be enough to use flex with default settings. 

In addition, you can add three next files:
* _flex.settgings.js_ – settings of your instance of flex
* _flex.registry.modules.js_ – list of all modules from your project. Pay your attention, it’s list of all modules from project, not list of modules, which are used on some page.

Pay your attention, **you should not attach _flex.settings.js_ and _flex.registry.modules.js_**, flex will do it automatically. Just place files in same folder as flex.core.js.

Also and _flex.settings.js_, and _flex.registry.modules.js_ never will be cached, because information in these files can be critical for work of flex.

# Attaching

Use standard way.

`<script type="text/javascript" src="/kernel/flex.core.js"></script>`

It doesn’t matter where you will attach flex.core.js: in HEAD or BODY. But I believe that HEAD will be better, because flex does a lot of background works at start and if you have a lot of modules in your project, flex will prepare it during page is loading.

