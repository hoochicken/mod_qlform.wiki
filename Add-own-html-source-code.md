* Create an override of the mod_qlform
  * generate folder templates/yourTemplate/html/mod_qlform/
  * copy all file you can find in modules/mod_qlform/tmpl to the generated folder
  * now work with these files
* Manipulate overwriting file templates/yourTemplate/html/mod_qlform/default_form.php
  * add you html code here, e. g. table etc.
  * strip that foreach stuff
  * Getting field stuff with following commands (without ' of course)

~~~php
<'?php getInput('fieldId'); ?>
<'?php getLabel('fieldId'); ?>
# around the label you can add your links
<'a href="http://www.ql.de"><'?php getInput('fieldId'); ?>
~~~

In this file you can do everything you like and know about html, css and forms. Just make sure, that everything works afterwards and that you haven't forgotten a maybe very important field.