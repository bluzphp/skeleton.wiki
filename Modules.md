## Modules structure
Модули имеют следующую структуру:

.<br/>
├──assets<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp;├── js<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp;├── css<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp;└── fonts<br/> 
&nbsp;|<br/> 
├──src<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp;├── modules<br/>
&nbsp;| &nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;└── `module-name`<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp; |<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp;├── models<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;└── `ModelName`<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp; |<br/> 
&nbsp;| &nbsp;&nbsp;&nbsp;└── migrations<br/> 
&nbsp;|<br/> 
└──tests<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── modules<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;└──`module-name`<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  |<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── models<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | &nbsp;&nbsp;&nbsp;└── `ModelName`<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──postman<br/> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── `module-name`<br/> 
composer.json<br/>

**Пример файла composer.json**
<pre>
...
{
  "name": "bluzphp/module-name",
  "type": "bluz-module",
  "license": "MIT",
  "description": "Description for bluz module",
  "require": {
    "bluzphp/composer-plugin": "~1.0"
  },
  "extra": {
    "bluz": {
      "module_name": "module-name",
      "required_models": "modelName"
    }
  }
}
...
</pre>

 * `module-name` - имя модуля
 * `modelName` - имя модели (может быть несколько моделей, перечисленных через запятую, в camelcase)
 * `type` - должен быть `bluz-module`, иначе плагин его проигнорирует 

### Модули доступные для установки
-------------------------
* [bluzphp/module-options](https://github.com/bluzphp/module-options)
* [bluzphp/module-categories](https://github.com/bluzphp/module-categories)
* [bluzphp/module-media](https://github.com/bluzphp/module-media)
* [bluzphp/module-auth-google](https://github.com/bluzphp/module-auth-google)
* [bluzphp/module-auth-twitter](https://github.com/bluzphp/module-auth-twitter)
* [bluzphp/module-auth-facebook](https://github.com/bluzphp/module-auth-facebook)
* [bluzphp/module-test](https://github.com/bluzphp/module-test)

### Установка модуля
Для установки модуля необходимо выполнить команду:

   `$ composer require bluzphp/module-options`

Ввести текущий environment

   `Please, enter  your environment[dev, production, testing or another] dev`

При использовании режима no-interaction, выполнить команду:

   `$ BLUZ_ENV=dev composer require bluzphp/module-options -n` 

### Удаление модуля
Выполнить команду:

   `$ composer remove bluzphp/module-options`

