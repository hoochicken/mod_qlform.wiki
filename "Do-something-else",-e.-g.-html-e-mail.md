* backend>modules>mod_qlform>basic settings>"do Something else" >"Yes"
* activate "modelQlSomethingElse.php", thus read the pregoing paragraph about doing something else
* copy all method (functions within class "modQlMailer") from "modelQlMailer.php"
* paste all qlmailer methods into the class "modelQlSomethingElse" in "modelQlSomethingElse.php"
* add the following lines into the doSomethingElse() method:

~~~php
<?php
$recipient=preg_split("?\n?",$this->params->get('recipient'));
$subject=$this->params->get('subject');
$data=$this->data;
foreach ($recipient as $k=>$to)
{
     $this->mail($to, $subject, $data);
}
~~~

adjust method generateMail() to your html needs
I haven't tried this very code yet, so there might be a syntax mistakes in it; nevertheles it should be clear, how it works:-) Good luck!