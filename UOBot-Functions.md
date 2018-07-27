# UOBot Fubctions

listening to face book messages# UOBot

UOBot is the main class to listen to user messages and send message back to the user



## to()

Is a static function to create a new instance.
* in this example the bot will to user who has the given **PSID** send **hi** message.

```php

UOBot::to('PSID')->send('hi');
```


## on()

Takes to arguments
1. boolean
2. callable function

when the first argument is true so the callable function is called.
* in this example, the bot will always will send **hi** message on any request.

```php

UOBot::on(true,function($uoBot){
    $uoBot->send('hi');
});
```


## onMessage()

It listen to user message (**normal text**) and it takes to arguments
1. regExp
2. callable function

when the first argument matches the  so the callable function is called.
* in this example when user send **hello** message, the bot will send **hi** message.

```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->send('hi');
});
```



## onPostback()

It listen to user postbacks (**payload text**) and it takes to arguments
1. regExp
2. callable function

when the first argument matches the  so the callable function is called.
* in this example when user click on a **button** which has payload **payload**, the bot will send **hi** message.

```php

UOBot::onPostback('payload',function($uoBot){
    $uoBot->send('hi');
});
```


## onQuickReply()

It listen to user onQuickReplies (**chosen payload**) and it takes to arguments
1. regExp
2. callable function

when the first argument matches the  so the callable function is called.
* in this example when user click on a **quick reply button** which has payload **replyOne**, the bot will send **hi** message.

```php

UOBot::onQuickReply('replyOne',function($uoBot){
    $uoBot->send('hi');
});
```



## send()

Used to send a message and it takes a string or SendApi object
* in this example when user send hello, the bot will send **hi** message.

```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->send('hi');
});
```


## seen()

Used to send seen action.
* in this example when user send **hello** message, the bot will send seen action and then send a hi message.

```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->seen()->send('hi');
});
```


## typing_on()

Used to send typing action.
* in this example when user send **hello** message, the bot will send typing action and then send **hi**.

```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->typing_on()->send('hi');
});
```



## typing_off()

Used to stop typing action.
* in this example when user send **hello** message, the bot will send typing action and then stop typing after 2 seconds.

```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->typing_on()->wait(2)->typing_off();
});
```



## wait()

Takes number of seconds to wait.
* in this example it send typing action for  seconds and then send a hi message.

```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->typing_on()->wait(2)->send('hi');
});
```


## user()

will return current user info
* first_name
* last_name
* profile_pic
* locale
* timezone
* gender

* in this example when user send **hello** message, the bot will **hi USER_FIRST_NAME!** message.


```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->send("hi $uoBot->user()->first_name()!");
});
```



## set_FUNCTIONS()
* set_messaging_type()
* set_notification_type()
* set_tag()

this functions used to set the option to your message.
look at this [link]() for more details.

* in this example when user send **hello** message, the bot will **send **hi**USER_FIRST_NAME!** message.


```php

UOBot::onMessage('hello',function($uoBot){
    $uoBot->send("hi $uoBot->user()->first_name()!");
});
```


# note
you can extends UOBot class and add your own function.


* lets create a new myUOBot class and define onHello() function.


```php


use UO\UOBot\Http\Request;
use UO\UOBot\UOBot;

class myUOBot extends UOBot
{
    public function onHello(callable $callable){
        self::on(Request::getMessageText()=='hello',$callable);
    }
}
```


* you also writ it like this

```php


use UO\UOBot\UOBot;

class myUOBot extends UOBot
{
    public function onHello(callable $callable){
        self::onMessage('hello',$callable);
    }
}
```