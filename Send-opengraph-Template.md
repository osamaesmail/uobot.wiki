# Open Graph Template

The Open Graph template allows you to send a structured message with an Open Graph URL, plus an optional button. Currently, only sharing songs is supported. The song will appear in a bubble that allows the message recipient to see album art and preview the song.

![Open Graph Template](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/23423203_163011880970306_7772330384011821056_n.png?_nc_cat=0&oh=49fd255163cf926e23ff404fe2ccbcf4&oe=5C0B2AFE)


***


## Create myOpenGraphTemplate Class


```php
<?php

use UO\UOBot\Elements\OpenGraphElement;
use UO\UOBot\Templates\OpenGraphTemplate;

class myGraphTemplate extends OpenGraphTemplate
{
    public function __construct()
    {
        $this->elements=[
            OpenGraphElement::create()
            ->set_url('IMAGE_URL')
            ->set_buttons([websiteBtn::create()])
        ];
    }
}
```



## Create buttons classes

[here](Button-types) the docs for creating all types of buttons



***


## Send myOpenGraphTemplate

```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(myOpenGraphTemplate::create());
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