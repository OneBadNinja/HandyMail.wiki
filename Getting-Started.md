## Basic Setup

To import the handymail library, you must include the handymail.init.php file within your page:

```php
require_once("handymail.init.php");
```

HandyMail utilizes AJAX technology for validating forms, and hence requires the jQuery library to function. If you don't already use jQuery, include the following CDN within the section of your form page:

```html
<head>
    <script src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
</head>
```

## Initializing

You can now instantiate the handymail object and proceed with generating your form. When first creating the HandyMail object, several arguments may be supplied:

* _string_ **$name**: set the form name.
* _string_ **$action**: relative or absolute URL for the form's action attribute.
* _string_ **$submit** (optional): The text to display for the submit button. Defaults to "Submit" if ignored.