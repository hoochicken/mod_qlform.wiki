You can add additional fieldsets with (or without) labels, e. g.

~~~xml
[form]
   [fieldset name="fieldset1" label="Personal data"]
     [field name="firstname" type="text"  size="50"
     required="true" /]
     [field name="lastname" type="email" size="50"
     required="true" /]
     [field name="subject" type="text" size="50" /]
     [field name="message" type="textarea"
     cols="50" rows="20" required="true" /
  [/fieldset]
  [fieldset name="fieldset2" label="Adress data"]
     [field name="street" type="text"  size="50"
     required="true" /]
      [field name="suburb" type="text" size="50"
      required="true" /]
      [field name="zip" type="text" size="50" /]
  [/fieldset]
[/form]
~~~