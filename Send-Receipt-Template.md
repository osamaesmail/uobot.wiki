# Receipt Template

The receipt template allows you to send an order confirmation as a structured message. The template may include an order summary, payment details, and shipping information.

![Receipt Template](https://scontent-cai1-1.xx.fbcdn.net/v/t39.2365-6/23208289_889588377870772_7170760265053503488_n.png?_nc_cat=0&oh=3721c514ebe58c02d7f9332fe2e1358d&oe=5BDEB18C)


***


## Create myReceiptTemplate Class

```php
<?php

use UO\UOBot\Elements\ReceiptAdjustment;
use UO\UOBot\Templates\ReceiptTemplate;

class myReceiptTemplate extends ReceiptTemplate
{
    protected $recipient_name='user name';
    protected $currency='USD';
    protected $payment_method='Visa 1234';
    protected $order_number='123456789';
    protected $timestamp='1428444852';

    public function __construct()
    {
        $this->summary=myReceiptSummary::create();
        $this->address=myReceiptAddress::create();
        $this->elements=[
            myReceiptElement1::create(),
            myReceiptElement2::create(),
        ];

        $this->adjustments=[
            ReceiptAdjustment::create()->set_name('New Customer Discount')->set_amount('20'),
            ReceiptAdjustment::create()->set_name('$10 Off Coupon')->set_amount('10'),
        ];
    }
}
```


## Create myReceiptSummary Class

```php
<?php

use UO\UOBot\Elements\ReceiptSummary;

class myReceiptSummary extends ReceiptSummary
{
    protected $shipping_cost='4.95';
    protected $subtotal='75.00';
    protected $total_cost='56.14';
    protected $total_tax='6.19';
}
```



## Create myReceiptAddress Class

```php
<?php

use UO\UOBot\Elements\ReceiptAdress;

class myReceiptAddress extends ReceiptAdress
{
    protected $street_1='street one';
    protected $street_2='street two';
    protected $city='cairo';
    protected $postal_code='12345';
    protected $country='egypt';
    protected $state='state';
}
```


## Create myReceiptElement1 Class

You can repeat this step for myReceiptElement2 and so on.

```php
<?php

use UO\UOBot\Elements\ReceiptElement;

class myReceiptElement1 extends ReceiptElement
{
    protected $title='Classic White T-Shirt';
    protected $subtitle='100% Soft and Luxurious Cotton';
    protected $currency='USD';
    protected $quantity='2';
    protected $price='50';

    public function __construct()
    {
        $this->image_url='IMAGE_URL';
    }
}
```


## Create buttons classes

[here](Button-types) the docs for creating all types of buttons


## Send myReceiptTemplate

```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(myReceiptTemplate::create());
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