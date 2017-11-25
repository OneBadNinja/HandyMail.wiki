Sending mail is done in two steps: ```prepare_mail()``` and ```send_mail()```.

## prepare_mail()

```prepare_mail()``` can accept 4 parameters, the first two being mandatory.

```php
$form->prepare_mail(mixed $recipient, string $from, string $subject = "", string $template = "");
```

* **$recipient** - an array of email addresses to send the submission to. A single email can be submitted as a string.
* **$from** - The name for the FROM email field. Will have the server name automatically appended [name]@server.tld.
* **$subject** - The email subject.
* **$template** - The email template to use - a php file stored in /templates. Defaults an empty string to default.php.

**Note:** Submitted inputs are automatically added into the body through the template. No need to insert them here.

## send_mail()

```send_mail()``` must always follow ```prepare_mail()```. Returns an array of errors - empty if mail has been successfully sent.

```php
if($_SERVER["REQUEST_METHOD"] == "POST") {
        // Empty $errors array to populate with any returned errors. 
        $errors = array();
        $form->xss_rescue(); // Sanitize inputs
        list($success, $data) = $form->run_validation();
        if($success) {
          // Replace recipient@site.tld with TO email and admin with prefix of FROM email ie [admin]@yoursite.com
          $form->prepare_mail("recipient@site.tld", "admin");
          // Return an array of errors. If blank, $errors will be blank too.
          $errors = $form->send_mail();
        }
        else {
          $errors = $data;
        }
        // Prepare response messages in JSON.
        $form->encode_response($errors);
    }
```