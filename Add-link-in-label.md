Use {{ and }} instead of < and >. So you can generate a link as follows:

~~~xml
[field name="someName" label="Label with {{a href='http://google.de'}}link to Google{{/a}} and a line{{br/}}break ...Halleluja and amen!!" /]
~~~

Available since version 9.1.3.

The history: One nice supportee asked me about the link. And I got so annoyed by the stripped off tags during the tests, that I programmed a workaround. So thank you, Marianna, for stepping on my toes:-)