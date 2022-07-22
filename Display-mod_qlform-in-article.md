
To display a mod_qlform or any other module in an article, do as follows:

* generate a mod_qlform; give it the position "qlform1"
* go to your article; enter {'loadposition qlform1} (without ' of course) into it
* that works already!
* optimization: go to mod_qlform, change "Menu Assignement", activate module only for that very menu item, you call the article with (<-not neccassary, but nice:-)

Explanation: Joomla! has a plugin called up with the {'loadposition XXX} command (without ' of course). For "XXX" set the name for the module position you attach the module to; I always use something meaningful like "qlform1" or "contactform" a. s. o. You can call any module with this plugin command.

(Addition: Alternatively you could use the [plg_qlmodule](https://blackforest-software.com/index.php/en/favourite-downloads/qlmodule/download); that would make sense, if you have a bunch of forms that look all alike, but shall be sent to different e-mail recipient. For one or two forms the Joomla! core plugin is definately enough:-)