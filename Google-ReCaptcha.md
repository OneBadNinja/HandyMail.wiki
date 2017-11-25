By default, HandyMail utilises a hidden honeypot field as a security mechanism against bots.

However, it can be easily be configured to use Google Recaptcha for the added layer of security.

```php
$form->use_captcha(string $secret, string $sitekey);
```

Note: you must first register for ReCaptcha [here](https://www.google.com/recaptcha/intro/index.html) to receive the necessary parameters for ```use_captcha()```.