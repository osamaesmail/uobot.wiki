# The Persistent Menu

The persistent menu allows you to have an always-on user interface element inside Messenger conversations. This is an easy way to help people discover and access the core functionality of your Messenger bot at any point in the conversation.

![The Persistent Menu](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/16686128_804279846389859_443648268883197952_n.png?_nc_cat=0&oh=e36eb9b54d6151c617111dacece6a281&oe=5BD72CD6)


***


## Create myPersistentMenu Class

* setting **composer_input_disabled** to true will disable chatting and the user can only use buttons.


```php
use UO\UOBot\ProfileApi\PersistentMenu;

class myPersistentMenu extends PersistentMenu
{

    protected $composer_input_disabled=true;

    public function __construct()
    {
        $this->call_to_actions=[
            demosBtn::create(),
            githubBtn::create(),
            myNestedMenu::create(),
        ];
    }
}
```


***


## create myNestedMenu class

```php
use UO\UOBot\Elements\NestedMenu;

class myNestedMenu extends NestedMenu
{
    protected $title='TITLE';

    public function __construct()
    {
        $this->call_to_actions=[
            demosBtn::create(),
            githubBtn::create(),
        ];
    }
}
```


## Create buttons classes

[here](Button-types) the docs for creating all types of buttons


## Note

you can create other menus for different locales by overriding **locale** property.

```php
use UO\UOBot\ProfileApi\PersistentMenu;

class myPersistentMenu2 extends PersistentMenu
{
    protected $locale='ar_AR';

    public function __construct()
    {
        $this->call_to_actions=[
            demosBtn::create(),
            githubBtn::create(),
            myNestedMenu::create(),
        ];
    }
}
```

## set myPersistentMenus

```php
Profile::persistentMenu([
    myPersistentMenu::create(),
    myPersistentMenu2::create(),
]);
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