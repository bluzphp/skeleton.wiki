## Описание

## Модули

Системные:
* [acl](wiki/Module-Acl) - раздача прав по ролям
* [cache](wiki/Module-Cache) - просмотр статистики memcached и сброс кеша
* [system](wiki/Module-System) - системные утилиты
* [tests](wiki/Module-Tests) - различные тестовые модули, подборка best practice

Функциональные:
* [categories](wiki/Module-Categories) - категории
* [comments](wiki/Module-Comments) - комментарии
* [media](wiki/Module-Media) - медиа-контент
* [options](wiki/Module-Options) - произвольныые настройки
* [pages](wiki/Module-Pages) - статические страницы
* [users](wiki/Module-Users) - управление пользователями

## Фронт-енд

* [HTML и CSS](wiki/HTML-and-CSS-Notes)
* [JavaScript](wiki/JavaScript-Notes)

## Отладка
Для включения режима отладки необходимо добавить куку `debug` используя закладки из модуля [system](wiki/Module-System), либо следующие ссылки:

* [Bluz Debug ON]("javascript:(function(){document.cookie='debug=1;path=/;';window.location.reload();})()")

## Стандарты кодирования

https://github.com/php-fig/fig-standards/tree/master/accepted

## TODO TBD

* Добавить datepicker - http://www.eyecon.ro/bootstrap-datepicker/
* Добавить colorpicker - http://www.eyecon.ro/bootstrap-colorpicker/
* Добавить File Uploader - http://blueimp.github.com/jQuery-File-Upload/