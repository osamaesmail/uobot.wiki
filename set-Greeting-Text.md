# Greeting Text

The greeting property of your bot's Messenger profile allows you to specify the greeting message people will see on the welcome screen of your bot. The welcome screen is displayed for people interacting with your bot for the first time.

![Greeting Text](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/14287888_188235318253964_1078929636_n.png?_nc_cat=0&oh=d3a3c5faafb069a7021e22fec74074ee&oe=5BCAB6F5)



## set Greeting Text
you can use one of this to access user name
* user_full_name
* user_first_name
* user_last_name

```php
Profile::greeting([
    Greeting::create()->set_text('Welcome {{user_full_name}}'),
    Greeting::create()->set_text('Welcome {{user_first_name}}')->set_locale('ar_AR'),
]);
```



## note
### you can use any of this approaches
* using chain methods of base .
* creating new class extends the base class and also use the chain method on it.

