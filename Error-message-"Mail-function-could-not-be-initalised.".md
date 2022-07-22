This message means, that everything is all right with mod_qlform.
mod_qlform hands over all mail data to the J! mailer object ... and this object fails to send the mail.
There might be several reasons why J! cannot send the message.
I suppose that the server does not allow J! so send the e-mails.
Do as follows:

* go to configuration> server->mailing/e-mail setting
* ask your provider for the parameters to be set in the fieldset "Mailing"; especially the smtp setting and the port.
* Then it should work.

Good luck!