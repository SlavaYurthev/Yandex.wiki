## Яндекс Autocomplete

### Установка

Модуль является компонентом общего модуля Яндекс.Доставка, и станет доступен после его [установки](https://github.com/SlavaYurthev/Yandex/wiki/Installation).

### Настройка

В настройках модуля сохранить такие данные:

* ID Отправителя - ID Вашего магазина
* ID Клиента - ID Вашей учётной записи в delivery.yandex.ru
* "autocomplete" и "getIndex" ключи доступа полученные в delivery.yandex.ru

### Использование

Поля для autocomplete инициализируются автоматически с помощью id элементов

### Список id 

* shipping:city
* shipping:street1
* shipping:house
* shipping:postcode
* billing:city
* billing:street1
* billing:house
* billing:postcode

### Callback

* [Callback функция на onchange элементов](https://github.com/SlavaYurthev/Yandex/blob/master/js/SY/yandex/autocomplete/autocomplete.js#L151)