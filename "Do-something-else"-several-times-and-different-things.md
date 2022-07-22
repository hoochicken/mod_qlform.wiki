There are 2 different ways of doing something else, if you want to do something else and something completely different and other things I might not guess.

## (a) "hardcoded"

All module data - including the id - is passed to SomethingElse(); now just generate a "fork" like

~~~php
<?php
function SomethingElse()
{
    if (132==$this->module->id) $this->doThisVerySomething();
    if (133==$this->module->id OR 142==$this->module->id ) $this->doSomethingCompletlyDifferent();
    return true;
}
# I don't know, if the syntax is really proper (no editor here), but I think you get what I mean:-)
~~~

## (b) more flexible (recommended)

Use the "note" field in your module give some extra information, e. g. emailSender or sms.
This you can add new modules with the already existing functionality - without having to adjust the source code.

~~~php
function SomethingElse()
{
    $note=$this->getNote($this->module->id);   
    if ('sms'==$note) $this->sendSMS();
    if ('emailSender'=$note) $this->sendEmail();
    if ('databaseSpecial'=$note) $this->databaseSpecial();
    return true;
}

function getModuleNote($moduleId)
{
    $db=JFactory::getDbo();
    $db->setQuery('SELECT `note` FROM `#__modules` WHERE `id`=\''.$moduleId.'\'');
    return trim($db->loadObject()->note);
    /*I don't know, if the syntax is proper (no editor here), but I think you get what I mean:-), you find how to do this query on Joomla! dev site*/
}

function sendSMS() {...}
function sendEmail() {...}
function databaseSpecial() {...}
~~~

Of course you could also perform several actions on only one module by using a if (preg_match('/sms/',$note) command or by $arrTasks=preg_split('/ /',$note); plus foreach ($arrTasks ...)


Aaaand you might also use doSomethingCompletelyDifferent()
