## 1. SETTINGS

Use following settings (example here with recipe table):

* Basic Options > Save to Database : Yes
* Database > Database table : #__recipes [put here your table's name)
* Database > Add date created : Yes

## 2. XML

Say, we have a form for recipes people can send. XML looks like that:

~~~xml
[form]
[fieldset name="fieldset1"]
[field name="name" type="text"  size="50" required="true" /]
[field name="ingredients" type="textarea" size="50" cols="50" rows="20" required="true" /]
[field name="todo" type="textarea" size="50" cols="50" rows="20" required="true" /]
[/fieldset]
[/form]
~~~

## 3. CREATE TABLE

Create the table #__recipes in your database. This table has the following cols:

* id [autoincrement; important!]
* name
* ingredients
* todo
* created

## 4. TROUBLE SHOOTING

The module itself tells you, what it needs. Do as follows:

* Basic Options > Save to Database : Yes
* Basic Options > Message type : In module itself
* Database > Show db-form conflict : Yes
* Cascading forms > Add post data to form : No [default of elder versions was "yes", but might lead to problems here]

## 5. READ ERROR MESSAGE AND ADJUST

Now submit your form and see, what the form tells you. E. g. my qlform tells me now the following error message

* "Table `fwj25_qlform_survey1` was not found in database `snoopy`. To store data, create new table in database.
* For help check module parameters and read description of module.

~~~ 
mod_qlform : Db-form conflict:
`name` column could not be found in database.
`email` column could not be found in database.
`subject` column could not be found in database.
`message` column could not be found in database.
~~~ 

If intended, ignore message. (Tip: Set 'Display db-form conflict' to 'No' before going online.)"

Here you can see right away, what's missing. In my case, the table is not found (therefore no table cols are found, too:-).