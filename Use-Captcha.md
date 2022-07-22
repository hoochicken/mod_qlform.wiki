To use a captcha withing your module, do as follows:

## (1) Get captcha plugin extension

* download any captcha plugin from http://extensions.joomla.org/ - maibe recaptcha or qlcaptcha
* go to extensions> manage>install
* install the plugin

## (2) Configure captcha plugin

* go to extension>plugins
* open theCaptchaPluginOfYourChoice
* adjust params of plugin
* save

## (3) Joomla! configuration

* go to System>configuration
* find parameter "Captcha"
* select the captcha of your choice
* save

## (4) Module params

* go to extensions>modules
* open mod_qlform
* go to captcha tab
* set parameter "Captcha" to "yes"
* save, DONE