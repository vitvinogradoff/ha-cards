# Картки для Home Assistant

Намальовані картки для дашбордів: кожна — це малюнок, який живе й реагує на стан.
Нічого не завантажується ззовні — усе малюється кодом просто в картці.

![картки](docs/preview.webp)

Енергетика окремо — інвертори, фази, батареї, стрінги:

![енергетика](docs/preview-energy.webp)

## Що потрібно

Єдина залежність — **custom:button-card**, ставиться через HACS: `HACS → Frontend → button-card`.

## Як поставити

1. Дашборд → **Редагувати** → **Додати картку**
2. Донизу списку → **Ручний режим**
3. Стерти те, що там є, і вставити вміст потрібного `.yaml`
4. У шапці файлу перелічені сутності — замінити на свої

Якщо сутності немає, картка покаже прочерки, але не зламається.

## Склад

### Універсальні

Працюють у будь-якому домі — потрібен лише відповідний датчик або вимикач.

| картка | що показує |
|---|---|
| [`bojler.yaml`](cards/bojler.yaml) | Бойлер: бак із шарами води, градусник, ТЕН |
| [`buferna-yemnist.yaml`](cards/buferna-yemnist.yaml) | Буферна ємність: бочка з трубками й щупом |
| [`fito-svitlo.yaml`](cards/fito-svitlo.yaml) | Фітосвітло: рослина під лампою |
| [`klimat-kimnata.yaml`](cards/klimat-kimnata.yaml) | Кімнатний клімат: температура, вологість, тренд |
| [`lichylnyk-potuzhnosti.yaml`](cards/lichylnyk-potuzhnosti.yaml) | Лічильник потужності: три фази, графік |
| [`nichnyk.yaml`](cards/nichnyk.yaml) | Нічник: місяць, зорі, яскравість і колір |
| [`nichnyk-velykyi.yaml`](cards/nichnyk-velykyi.yaml) | Нічник, велика картка: сови, вибір кольору, яскравість |
| [`osvitlenist.yaml`](cards/osvitlenist.yaml) | Освітленість надворі: небо з сонцем, місяцем і зорями |
| [`skhody.yaml`](cards/skhody.yaml) | Сходи: хвиля світла біжить маршем |
| [`svitlo-lampa.yaml`](cards/svitlo-lampa.yaml) | Світло: лампа розжарювання, що дихає |
| [`temperatura-podachi.yaml`](cards/temperatura-podachi.yaml) | Подача опалення: чавунний радіатор |
| [`termostat-kotla.yaml`](cards/termostat-kotla.yaml) | Термостат котла: циферблат і уставка |
| [`vologist-gruntu.yaml`](cards/vologist-gruntu.yaml) | Вологість ґрунту: земля в розрізі з коренем |
| [`znyshchuvach-komakh.yaml`](cards/znyshchuvach-komakh.yaml) | Знищувач комах: ліхтар із розрядами |
| [`zvolozhuvach.yaml`](cards/zvolozhuvach.yaml) | Зволожувач: бак, пара, режими, фільтр |

### Інвертор Deye

Потрібен інвертор Deye чи Sunsynk, заведений у HA через Solarman або локальний Modbus.

| картка | що показує |
|---|---|
| [`batareya-zagalna.yaml`](cards-deye/batareya-zagalna.yaml) | Батарея інвертора: заряд і запас |
| [`generator.yaml`](cards-deye/generator.yaml) | Генератор: потужність і заряд від нього |
| [`merezha.yaml`](cards-deye/merezha.yaml) | Мережа: є світло чи нема, три фази |
| [`napruga-fazy.yaml`](cards-deye/napruga-fazy.yaml) | Напруга однієї фази |
| [`navantazhennia.yaml`](cards-deye/navantazhennia.yaml) | Навантаження дому |
| [`potuzhnist-batarei.yaml`](cards-deye/potuzhnist-batarei.yaml) | Потужність батареї: заряд чи розряд |
| [`sonce-pv.yaml`](cards-deye/sonce-pv.yaml) | Сонце: генерація, стрінги, прогноз |
| [`string-pv.yaml`](cards-deye/string-pv.yaml) | Окремий стрінг |
| [`strum-batarei.yaml`](cards-deye/strum-batarei.yaml) | Струм батареї |
| [`temperatura-batarei.yaml`](cards-deye/temperatura-batarei.yaml) | Температура батареї |

### JK BMS

Потрібна інтеграція до JK BMS — по Bluetooth (`bms_ble`) або по RS485.

| картка | що показує |
|---|---|
| [`pak-batarei.yaml`](cards-jk-bms/pak-batarei.yaml) | Пак LiFePO4: заряд, комірки, розбіжність, цикли |

### Зарядка Eveus

Потрібна інтеграція Eveus. Назва зарядки у вас буде своя.

| картка | що показує |
|---|---|
| [`zariadka-keruvannia.yaml`](cards-eveus/zariadka-keruvannia.yaml) | Зарядка: пуск і стоп |
| [`zariadka-potuzhnist.yaml`](cards-eveus/zariadka-potuzhnist.yaml) | Зарядка: потужність і сеанс |

### Басейн

Станція дозації Aquaviva (`pooldose`), тепловий насос і фільтрація на звичайних перемикачах.

| картка | що показує |
|---|---|
| [`dozatsiia-aquaviva.yaml`](cards-pool/dozatsiia-aquaviva.yaml) | Дозація Aquaviva: pH, редокс, рівень реагентів |
| [`filtratsiia.yaml`](cards-pool/filtratsiia.yaml) | Фільтрація басейну |
| [`pidsvitka.yaml`](cards-pool/pidsvitka.yaml) | Підсвітка басейну |
| [`teplovyi-nasos.yaml`](cards-pool/teplovyi-nasos.yaml) | Тепловий насос басейну |

### 3D-принтер Bambu Lab

Потрібна інтеграція Bambu Lab.

| картка | що показує |
|---|---|
| [`printer-hud.yaml`](cards-bambu/printer-hud.yaml) | Принтер Bambu: друк, камера, AMS, температури |

## Як це зроблено

- **усе в одному файлі** — ні картинок, ні шрифтів, ні додаткових залежностей;
- **тягучі розміри** — усе рахується від ширини самої картки, тож вона однаково виглядає і поруч із сусідкою, і на всю ширину;
- **анімація зі змістом** — гріє означає жевріє, качає означає крутиться, відпало означає згасло.

## Ліцензія

MIT.
