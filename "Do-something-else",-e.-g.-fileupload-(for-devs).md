Mark: If you are a developer, if you can code, here is the "how to":-)
If you are not, maybe you try to get the component "jdownloads" or some other form module.

**Override templates files**

* go to modules/mod_qlform/tmpl
* copy all files in this folder
* create folder templates/yourTemplate/html/mod_qlform
* insert copied files here
* modifytemplates/yourTemplate/html/mod_qlform/default_form.php: add 'enctype="multipart/form-data"' in form tag

**modify module and doSomethingElse**

* set params "do Something Else" to "yes"
* rename "modules/mod_qlform/classes/modelQlSomethingElse.php-rename-me-when-you-use-me" to "modules/mod_qlform/classes/modelQlSomethingElse.php"
* add own code in modules/mod_qlform/classes/modelQlSomethingElse.php; here you can add saving files etc.