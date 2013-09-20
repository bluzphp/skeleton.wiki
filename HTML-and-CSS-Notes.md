## HTML

Для построения интерфейса используем [Twitter Bootstrap](http://getbootstrap.com/).
Стараемся как можно меньше дублировать код фреймворка в нашем styles.css

## CSS

В довесок к bootstrap стилям присутствуют следующие "быстрые" стили:

```
.center {
    display: block;
    margin-left: auto;
    margin-right: auto;
}
.center:after {
    clear:both
}
```