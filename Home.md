## What is UOBot?

uobot is a library for php to develop messenger chatbot using oop, and send all types of templates, attachments and quickreplies, and setup page profile (greeting text, getstarted button, persistent menu), and listen to many types of messages.

## [Our demo](http://m.me/uobot123) 

You can test our [demo](http://m.me/uobot123) at facebook to see the types of messeges and how it will be like.

## Installing

* Require the plugin using composer

```
composer require uo/uobot:dev-master
```

## Get Started

* Setup and verify webhook

```
Webhook::verify('VERIFY_TOKEN');
```

* Set your facebook page token

```
Config::setToken('YOUR_PAGE_TOKEN');
```

* Send your first message

this code listen to message hi and send reply hello.

```
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send('hello');
});
```

## Usage

* send test message
* send quickreplies
* send generic template
* send list template
* send button template
* send opengraph template
* send audio attachment
* send image attachment
* send video attachment
* send file attachment
* set greeting text
* set get started button
* set persistent menu
* listen to normal message
* listen to postback message
* listen to quickreply message
* create your own listener
* send a message to a specific user
* send all types of buttons (postback, url, call, etc).



## Authors

* **Osama Esmail** - *Initial work* - [osamaesmail](https://github.com/osamaesmail)


## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

