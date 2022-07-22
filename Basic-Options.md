
Here you add the xml code. Use Joomla! xml style for form. [Params U see here](http://docs.joomla.org/Category:Standard_form_field_types). As textarea doesn't allow , use [ and ] instead. So the form xml might look like that.

~~~xml
[form]
[fieldset name="fieldset1"]
[field name="name" type="text"  size="50"
required="true" /]
[field name="email" type="email" size="50"
required="true" /]
[field name="subject" type="text" size="50" /]
[field name="message" type="textarea"
cols="50" rows="20" required="true" /]
[/fieldset]
[/form]

~~~

You must use a form tag and a fieldset tag. Fieldset tag MUST have a name, otherwise Joomla! can't display fields