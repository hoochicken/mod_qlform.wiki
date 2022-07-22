There are 2 different ways of doing something else, if you want to do something else and something completely different and other things I might not guess.

(a) "hardcoded"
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

Aaaand you might also use doSomethingCompletelyDifferent()
