## Описание
Контроллер для обеспечения твиттер-авторизации

## Настройки
Для настройки twitter-авторизации необходимо указать ключи в конфигурации - раздел `hybridauth.php`:

```php
return array(
    "providers" => array(
            // twitter
            "Twitter" => array( // 'key' is your twitter application consumer key
                "enabled" => true,
                "wrapper" => array( "path" => "Providers/Twitter.php", "class" => "Hybrid_Providers_Twitter" ),
                "keys" => array("key" => "%%consumerKey%%", "secret" => "%%consumerSecret%%")
            )
    )
);
```

## Использование
Для вывода кнопки авторизации через твитер достаточно вызвать контроллер модуля:

```php
<?php $this->dispatch('twitter', 'widgets/auth'); ?>
```