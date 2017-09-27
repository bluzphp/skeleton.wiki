## Описание
Контроллер для обеспечения твиттер-авторизации

## Настройки
Для настройки twitter-авторизации необходимо указать ключи в конфигурации - раздел `auth.php`:

```php
return [
    "hybridauth" => [
        "providers" => [
            "twitter" => [ // 'key' is your twitter application consumer key
                "enabled" => true,
                "keys" => ["key" => "%%consumerKey%%", "secret" => "%%consumerSecret%%"]
            ]
        ]
    ]
];
```

## Использование
Для вывода кнопки авторизации через твитер достаточно вызвать контроллер модуля:

```php
<?php $this->dispatch('twitter', 'widgets/auth'); ?>
```