# Message Templates

Message templates offer a way for you to offer a richer in-conversation experience than standard text messages by integrating buttons, images, lists, and more alongside text a single message. Templates can be use for many purposes, such as displaying product information, asking the message recipient to choose from a pre-determined set of options, and showing search results.


![Message Templates](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/22880422_1740199342956641_1916832982102966272_n.png?_nc_cat=0&oh=af60e7c7c87593fa1245abaeb558dc28&oe=5BDD263C)


***


## Create myGenericTemplate Class


```php
<?php

use UO\UOBot\Templates\GenericTemplate;

class myGenericTemplate extends GenericTemplate
{

    public function __construct()
    {
        $this->elements=[
            myGenericElement1::create(),
            myGenericElement2::create(),
            myGenericElement3::create(),
        ];
    }
}
```


## Create myGenericElement1 Class

```php
<?php

use UO\UOBot\Elements\TemplateElement;

class myGenericElement1 extends TemplateElement
{
    protected $title='Item one';
    protected $subtitle='subtitle';

    public function __construct()
    {
        $this->image_url="IMAGE_URL";

        $this->buttons=[
            shareBtn::create(),
            callBtn::create(),
            githubBtn::create(),
        ];
    }
}
```


## Create buttons classes

[here](Button-types) the docs for creating all types of buttons


***


## Send myGenericTemplate

```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->typing_on()->send(myGenericTemplate::create());
});
```