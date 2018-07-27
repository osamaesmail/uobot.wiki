# URL Attachment

send any type of this attachments
* image attachment
* audio attachment
* video attachment
* file attachment


***


## send Image Attachment


```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(ImageAttachment::create()->set_url('IMAGE_URL'));
});
```


## send audio Attachment


```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(AudioAttachment::create()->set_url('AUDIO_URL'));
});
```


## send video Attachment


```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(VideoAttachment::create()->set_url('VIDEO_URL'));
});
```


## send file Attachment


```php
UOBot::onMessage('hi',function ($uoBot){
    $uoBot->send(FileAttachment::create()->set_url('FILE_URL'));
});
```


***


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