# List Template

The list template is a list of 2-4 structured items with an optional global button rendered at the bottom. Each item may contain a thumbnail image, title, subtitle, and one button. You may also specify a default_action object that sets a URL that will be opened in the Messenger webview when the item is tapped.

![List Template](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/28126658_223368134877650_2823033985926430720_n.png?_nc_cat=0&oh=fd1581eb5aff7ed9f8f7bb0926ec5c65&oe=5BDCFC22)


![List Template](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/21201919_1215144078631552_6152307842817720320_n.png?_nc_cat=0&oh=d0ce9c622475c7cc541200f6a84323b1&oe=5C0D656A)


***


## Create myListTemplate Class


```php
<?php

use UO\UOBot\Templates\ListTemplate;

class myListTemplate extends ListTemplate
{

    protected $top_element_style='large';

    public function __construct()
    {
        $this->elements=[
            myListElement1::create(),
            myListElement2::create(),
            myLstElement3::create(),
        ];

        $this->buttons=[
            shareBtn::create()
        ];
    }
}
```



## Create myListElement1 Class

you can repeat this step to create myListElement2 and myListElement3 and so on.

```php
<?php

use UO\UOBot\Elements\TemplateElement;

class myListElement1 extends TemplateElement
{
    protected $title='Item one';
    protected $subtitle='subtitle';

    public function __construct()
    {
        $this->image_url='IMAGE_URL';

        $this->buttons=[
            callBtn::create(),
        ];
    }
}
```


## Create buttons classes

[here](Button-types) the docs for creating all types of buttons



***


## Send myListTemplate

```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(myListTemplate::create());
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