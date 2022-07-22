Symptom: Nothing happens; the captcha is static.

Probably the caching of the website is activated. Then the captcha pic won't be reloaded anymore.

(1) For modules in a generic template module position

Recommended setting:

global configuration>caching:"no chaching"
modules>mod_qlform>advanced>caching:"no"
(2) For modules bound to an article via {'loadposition ...} or {'loadmodule ...} or so:

Only one possible action:

 deactivate global configuration>caching:"no" and activate captcha