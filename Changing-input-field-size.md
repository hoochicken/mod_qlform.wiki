# (a) xml: add attribute size (sometimes not reliable)

Add the attribute "size" to your field - textareas require rows and cols attributes , e. g.:

~~~
[field type="text" size="20" ... /]
[field type="textarea" rows="20" cols="20" ... /]
Rating: Fast and easy, yet not reliable, as size attributes are interpreted differently by the browsers
~~~

# (b) css: add stylesheets (always reliable, therefore recommended)

Go to your stylesheets:

* templates/yourTemplateName/css/yourCssFile.css<br />or via Joomla!
* Extensions > Templates > Style > YourTemplateName > yourStylesheetFile.css

Alter single, individual field:

* div.qlform #jform_name input {background:green; color:yellow;} /*input of field 'name'*/

If you want whole groups of inputs to look the same, call the via the fieldset they are in, like:

~~~css
#fieldset1 input {background:green; color:yellow;} /* all inputs in #fieldset1*/
Or call them via their class, that you have stated in the xml:
~~~

~~~xml
[field type="text" class="myGreenfields" ... /]
[field type="text" class="myGreenfields" ... /]
~~~

~~~css
div.myGreenFields  {background:green; color:yellow;} /* all inputs with class .myGreenFields*/
~~~

Rating: A little bit of work, but clean solution for every browser