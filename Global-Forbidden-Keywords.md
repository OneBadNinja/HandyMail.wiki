In addition to the singular forbidden validation rule, HandyMail can also be configured to detect certain keywords that should be forbidden for all fields.

In this case, the ```set_forbidden_keywords()``` method should be used. Once again, all keywords should be delimited with ```,```.

```php
$form->set_forbidden_keywords("Content-Type:,Hogwarts Express");
```