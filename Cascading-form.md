Assuming we got 3 forms cascaded. All 3 forms gather the data; only the last one does something (like saving to database or sending an e-mail)

## Form 1

is seated on page /index.php/form-1
Settings:

* Email>email (always required)
* Cascading Forms>action > "/index.php/form-2" (without quotes)

## Form 2

is seated on page /index.php/form-2
Settings:

* Email>email (always required)
* Cascading Forms>action > "/index.php/form-3" (without quotes)
* Cascading Forms>addPostDataToForm > "yes"

## Form 3
is seated on page /index.php/form-3
Form that finally sends data to database and/or send e-mail
Settings:

* Email>email (always required)
* Cascading Forms>action > NO Action, adressing itself with "#" (without quotes)
* Cascading Forms>addPostDataToForm > "yes"
* Basic Options>send email >"yes" (if desired)
* Basic Options>safe to database >"yes" (if desired, watch out database settings)
 