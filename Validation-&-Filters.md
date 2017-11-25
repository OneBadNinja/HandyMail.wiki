* Covered in this section: ```set_rules()```, ```set_filters()```, ```run_validation()``` and ```encode_response()```.

With HandyMail you can assign validation rules and filters to all your form elements.
These rules and filters are then applied to form submissions whenever the ```run_validation()``` method is called.

***

### Assigning validation rules

The ```set_rules()``` method assigns validation rules to predefined form fields. All rules are entered within a single string per field and are delimited with "|".

```php
$form->set_rules(array(
    // Defined "field_id" => "rules"
    "first_name" => "required|limit{10}", // Required field and maximum characters = 10
    "email" => "required|valid_email" // Required field and checks if a valid email has been entered.
));
```

The following validation rules are currently available:

* **required** - Field is required.
* **numeric** - Field must be numeric.
* **alphanumeric** - Field must be alphanumeric.
* **limit{x}** - Field input must not exceed x characters.
* **valid_email** - Field input must be a valid email.
* **matches{y}** - Field input must match that of field with field id y.
* **forbidden{x,y,z}** - Field input must not contain the words ```x```, ```y```, ```z``` et cetera. Words must be comma separated and can contain any alphanumeric characters and spaces along with ```-_:<>```.


***

### Assigning filters

The ```set_filters()``` method assigns filters to predefined form fields. Similarly to ```set_rules()``` all filters are entered in a single string and are delimited with "|".

```php
$form->set_filters(array(
    // Defined "field_id" => "filters"
    "first_name" => "trim|escape_html", // trim ends and escape html characters
    "email" => "trim|escape_html",
    "message" => "trim|escape_html|nl2br" // same as above 2 but also convert \n to <br> for textarea
));
```

The following input filters are available:

* **strip_html** - recursively strips html tags from input.
* **escape_html** - recursively escapes html characters from input.
* **trim** - recursively trims whitespace from the ends of a submitted input.
* **hash** - recursively applies password_hash() to the submitted input.
* **nl2br** - recursively converts newline characters (\n) to tags. Useful for ```<textarea>``` elements.

#### xss_rescue() method.

The ```xss_rescue()``` method can be called to automatically apply the following filters to all fields:

* ```"trim|strip_html|escape_html"```

***


### Form submissions: run_validation() & encode_response()

Once validation rules and filters have been assigned to their corresponding fields, they can then be applied to form submissions with the ```run_validation()``` method.

To present submission feedback to the user, ```run_validation()``` must be followed up with ```encode_response()```.

```php
$form->set_rules(array(
    // Defined "field_id" => "rules"
    "first_name" => "required|limit{10}", // Required field and maximum characters = 10
    "email" => "required|valid_email" // Required field and checks if a valid email has been entered.
));
$form->xss_rescue(); // Strip tags, escape remaining html and trim all form fields.

// Recommended code for processing the form submission.
if($_SERVER["REQUEST_METHOD"] == "POST") {
    $errors = array(); // Create an empty array for storing errors.
    list($boolean, $data) = $form->run_validation();
    if($boolean) {
         // code to run when validation passes ie: send email.
    }
    else {
        $errors = $data; // returned data is an array of errors; stored it in the $errors array.
    }
    $form->encode_response($errors); // send the response in JSON form.
}
```

```run_validation()``` and ```encode_response()``` are explained in detail below.

#### run_validation()

```run_validation()``` returns an array containing two important pieces of information:

* The first element is a boolean value: true if validation has passed, false otherwise.

* If validation has passed, the second element contains an array of the validated and filtered submissions*, otherwise it contains an array of the error messages encountered.

*```run_validation()``` can return processed fields in two forms. By default it returns an array with ```[$field_id]=>$input``` key-values. This form is useful for database input.

If a boolean true value is input as an argument to ```run_validation()```, the fields are returned in semantic form in the following array tree:

```php
array(
   [$fieldset_id] => array(
       ["label"] => $fieldset_label,
       ["fields"] => array(
           [$field_id] => $input
       )
   )
);
```

#### encode_response()

This method should be called after ```run_validation()``` in order to send back the validation response in AJAX form.

```encode_response()``` accepts a single parameter - an array of errors encountered. This is usually the one returned by ```run_validation()``` upon failure. An empty array should be submitted otherwise.