## Buttons

there are many types of buttons which you can send with templates, persistent menu and so on.
* PostbackButton
* URLButton
* CallButton
* ShareButton
* LoginButton
* LogoutButton
* GamePlayButton
* BuyButton

you can read more about this buttons on facebook docs, and each one of this button has a class which contains methods for setting its attribute.

### examples

* create myWebsiteButton class

```php
use UO\UOBot\Buttons\URLButton;

class websiteBtn extends URLButton
{
    protected $title='BUTTON_TITLE';

    public function __construct()
    {
        $this->url='WEBSITE_URL';
    }
}
```


* create myPostbackButton class

```php
use UO\UOBot\Buttons\PostbackButton;

class myPostbackButton extends PostbackButton
{
    protected $payload='PAYLOAD';
    protected $title='TITLE';
}
```


## note
### you can use any of this approaches
* using chain methods of base .
* creating new class extends the base class and also use the chain method on it.

### chain methods example

```php
$myPostbackBtn= PostbackButton::create()
    ->set_payload('PAYLOAD')
    ->set_title('TITLE');
```