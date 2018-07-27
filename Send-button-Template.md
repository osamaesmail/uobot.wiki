# Button Template

The button template sends a text message with up to three attached buttons. This template is useful for offering the message recipient options to choose from, such as pre-determined responses to a question, or actions to take.

![Button Template](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/23204276_131607050888932_1057585862134464512_n.png?_nc_cat=0&oh=c21338e41bf2a7327ea8f6ebaf7939a2&oe=5BDFB50A)

***


## Create myButtonTemplate Class


```php
<?php

use UO\UOBot\Templates\ButtonTemplate;

class myButtonTemplate extends ButtonTemplate
{
    protected $text='Call me';

    public function __construct()
    {
        $this->buttons=[
            websiteBtn::create(),
            callBtn::create(),
        ];
    }
}
```



## Create buttons classes

[here](Button-types) the docs for creating all types of buttons


***


## Send myButtonTemplate

```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(myButtonTemplate::create());
});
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