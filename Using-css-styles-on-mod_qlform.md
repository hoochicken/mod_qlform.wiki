
mod_qlform generates regular html code. So use the normal css styles.
You can call the html code e. g. via following commands:

~~~css
div.qlform {} /*this div container around mod_qlform; depends on what name you gave it in the xml*/
div.qlform dt {} /*the dt container around the labels*/
div.qlform dd {} /*the dt container around the inputs*/
div.qlform dt.jform_name {} /*the very dt container of name field; depends on what name you gave it in the xml */
div.qlform dd.jform_name {} /*the very dt container of name field; depends on what name you gave it in the xml */
div.qlform input,div.qlform textarea, div.qlform button {} /*any button, textarea, input in mod_qlform*/
div.qlform .jform_name input {} /*input of field 'name'*/
~~~