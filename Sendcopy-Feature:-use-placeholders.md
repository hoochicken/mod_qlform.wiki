Within the "send copy" params you can add a so-called pretext. This pretext will be displayed within the copy mail to the person who used the form.

In the pretext you can use placeholders like {*salutation*} or {*secondname*}. The words within the {*...*} correspond with the field names used in the xml. A pretext like:

~~~
Dear {*salutation*} {*secondname*}, bla bla
~~~

generate a sendcopy e-mail like this:

~~~
Dear Ms. Greedberg, bla bla
~~~

Enjoy:-)