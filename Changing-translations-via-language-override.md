For changes generate an override.ini. Works like that

* generate folder languages/overrides
* generate file languages/overrides/en-GB.override.ini
* Enter the line you wish in the the file, e. g.: MOD_QLFORM_SENDCOPY_LABEL="Here is your translation"
* You can look up all placeholders in the following file `languages/en-GB/mod_qlform.ini` Do not change this very file; change the override.ini

Explanation: In the module's template are only placeholders; if you change existing translations, you can adjust them by calling the placeholders in the override.ini.

Thus you avoid that translations are unwillingly overridden when upgrading the module.