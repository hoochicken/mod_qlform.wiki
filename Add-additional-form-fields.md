* Generate an overriding layout. Generate copies of all files that you can find in modules/mod_qlcontact/tmpl/...
* generate overriding folder
  * templates/yourTemplate/html/mod_qlcontact/
* Copy **all** .php-files into overriding template folder, e. g.:
  * templates/yourTemplate/html/mod_qlcontact/default.php
  * templates/yourTemplate/html/mod_qlcontact/default_data.php
  * ...
* Go to templates/yourTemplate/html/mod_qlcontact/default_form.php
  * Add your additional fields here in html.
  * Add verifications via html (attribute required="required", e. g. <input type="text" name="product" required="required" id="product" />)
  * Add verifications via Javascript (for devs who can code Javascript)
* A lot of testing until the e-mail and the data sent delivers the data you want;-)
* And: you're lucky*, that's it

*Fortunately mod_qlform sends  a l l  post data given to it, no further coding needed, strike! :-)