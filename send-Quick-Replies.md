# Quick Replies

Quick replies provide a way to present a set of up to 11 buttons in-conversation that contain a title and optional image, and appear prominently above the composer. You can also use quick replies to request a person's location, email address, and phone number.

![Quick Replies](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/14175277_1582251242076612_248078259_n.png?_nc_cat=0&oh=9788b0cdec80d584c1a7cf68566d5821&oe=5BCD01D6)


***


## Create myQuickReplies Class


```php
<?php

use UO\UOBot\QuickReplies\LocationQuickReply;
use UO\UOBot\QuickReplies\MailQuickReply;
use UO\UOBot\QuickReplies\PhoneQuickReply;
use UO\UOBot\QuickReplies\TextQuickReply;
use UO\UOBot\SendApi\Message;

class myQuickReplies extends Message
{
    protected $text='quick Replies title';

    public function __construct()
    {
        $this->quick_replies=[

            LocationQuickReply::create(),

            MailQuickReply::create(),

            PhoneQuickReply::create(),

            TextQuickReply::create()
                ->set_title('title')
                ->set_payload('btn1')
                ->set_image_url(URLs::get(URLS::$smileImg)),

        ];
    }
}
```


***


## Send myQuickReplies

```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->typing_on()->send(myQuickReplies::create());
});
```