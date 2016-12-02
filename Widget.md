## Яндекс Доставка (Виджет)

### Установка
Модуль является компонентом общего модуля Яндекс.Доставка, и станет доступен после его [установки](https://github.com/SlavaYurthev/Yandex/wiki/Installation).

### Настройка

В настройках модуля сохранить такие данные:

* ID Отправителя - ID Вашего магазина
* ID Клиента - ID Вашей учётной записи в delivery.yandex.ru
* Ключ Виджета
* Добавить в ваши shipping и\или billing формы поле с `name="`billing\shipping`[house]"` и `id="`billing\shipping`:house"`
* Установить [Callback]() функции

Пример: `<script type="text/javascript" src="https://delivery.yandex.ru/widget/loader?resource_id=`**ID_Отправителя**`&amp;sid=`**ID_Клиента**`&amp;key=`**Ключ_Виджета**`"></script>`

### Callback

* [После выбора доставки](https://github.com/SlavaYurthev/Yandex/blob/master/js/SY/yandex/delivery/delivery.js#L146) (Например вам надо сделать update ваших totals)

**Пример**: `sy.yandex.delivery.onDeliveryChange(function(){ shippmentMethodStep.save(); });`

* [Сохранение черновика заказа](https://github.com/SlavaYurthev/Yandex/blob/master/js/SY/yandex/delivery/delivery.js#L99) (Необходимо разместить в вашей корзине после успешной валидации и сохранением НО перед редиректом, а сам редирект передать в качестве callback функции внутри)

**Пример**: `sy.yandex.delivery.save(function(){ window.location.href = this.successUrl; });`

### Примечание

При создании черновика учтён флаг яндекс.доставки, это означает что при выборе другого способа доставки черновик в ЯД не будет создан