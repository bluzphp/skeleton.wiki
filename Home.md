## Установка

### Linux

### Windows

## Модули

Системные:
* [acl](wiki/Module-Acl) - раздача прав по ролям
* [cache](wiki/Module-Cache) - просмотр статистики memcached и сброс кеша
* [system](wiki/Module-System) - системные утилиты
* [tests](wiki/Module-Tests) - различные тестовые модули, подборка best practice

Функциональные:
* [categories](wiki/Module-Categories) - категории `UNDER CONSTRUCTION`
* [comments](wiki/Module-Comments) - комментарии `UNDER CONSTRUCTION`
* [media](wiki/Module-Media) - медиа-контент
* [options](wiki/Module-Options) - произвольные настройки
* [pages](wiki/Module-Pages) - статические страницы
* [users](wiki/Module-Users) - управление пользователями

## База данных
* [Db Standards](wiki/Database-Standards)
* [Db Notes](wiki/Database-Notes)

## Фронт-енд

* [HTML и CSS](wiki/HTML-and-CSS-Notes)
* [JavaScript](wiki/JavaScript-Notes)

## Настройки
Для настройки используются следующие переменные окружения:

* `BLUZ_ENV` - отвечает за то, какой именно конфигурационный файл будет подключен
* `BLUZ_LOG` - отвечает за логирование данных в `data/logs`
* `BLUZ_DEBUG` - включение `debug` режима
* `BLUZ_DEBUG_KEY` - тут хранится ключ, который отслеживает система в `cookies` для включение `debug` режима

## Отладка
По умолчанию, все ошибки логируются в папке `./data/logs/` (для отключения удалите строчку `SetEnv BLUZ_LOG true` из `.htaccess` файла).

Для включения режима отладки в браузере необходимо добавить куку `BLUZ_DEBUG` используя закладки из модуля [system](wiki/Module-System).

Для включения режима отладки для PHP web-сервера используйте флаг `-d` (подробнее в статье [Server](https://github.com/bluzphp/skeleton/wiki/Server))

## Стандарты кодирования

https://github.com/php-fig/fig-standards/tree/master/accepted