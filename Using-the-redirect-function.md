* Create article like "Thank you very much for your message bla bla"
* Create "Shadow menu", it means a menu, that you will not display on website
* Create Menu entry in shadow menu link "thank you very much"
  * save
  * copy the url (here: "index.php/thank-you-very-much")
  * cancel
* Go to mod_qlform administration:
  * redirctions: use redirection: "yes"
  * redirctions: redirection: "/index.php/thank-you-very-much"
  * important!: leading "/" in front of "index.php"
  * save
* That should do it;-)

Explanation: After sending the mail (or doing whatever to the data) mod_qlform redirects to new page. This page is identified by it's url. As we want wo have a nice url ("/index.php/blabla") we create a menu entry in a shadow menu. Thus we avoid an seo unfriendly url like "indep.php?option=com_components&...". As it is only a shadow entry, it will be displayed nowhere.