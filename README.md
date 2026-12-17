# Home Assistant cards

Hand-drawn dashboard cards: each one is a picture that lives and reacts to state.
Nothing is loaded from outside — everything is drawn by code inside the card itself.

![cards](docs/preview.webp)

Energy separately — inverters, phases, batteries, strings:

![energy](docs/preview-energy.webp)

[Українською](README.uk.md)

## Requirements

One dependency — **custom:button-card**, install it from HACS: `HACS → Frontend → button-card`.

## How to use

1. Dashboard → **Edit** → **Add card**
2. Scroll to the bottom → **Manual**
3. Replace everything there with the contents of a `.yaml` file from this repo
4. The file header lists the entities it needs — swap them for yours

A missing entity shows dashes, it will not break the card.

> **Labels are in Ukrainian.** They live inside the card body as plain strings —
> search for the word you see on the card and replace it. Nothing else depends on them.

## Contents

### Universal

Work in any home — you only need a matching sensor or switch.

| card | what it shows |
|---|---|
| [`bojler.yaml`](cards/bojler.yaml) | Water heater: tank with hot/cold layers, thermometer, heating element |
| [`buferna-yemnist.yaml`](cards/buferna-yemnist.yaml) | Buffer tank: barrel with pipes and a probe |
| [`fito-svitlo.yaml`](cards/fito-svitlo.yaml) | Grow light: a plant under the lamp |
| [`klimat-kimnata.yaml`](cards/klimat-kimnata.yaml) | Room climate: temperature, humidity, trend |
| [`lichylnyk-potuzhnosti.yaml`](cards/lichylnyk-potuzhnosti.yaml) | Power meter: three phases and a graph |
| [`nichnyk.yaml`](cards/nichnyk.yaml) | Night light: moon, stars, brightness and colour |
| [`nichnyk-velykyi.yaml`](cards/nichnyk-velykyi.yaml) | Night light, large card: owls, colour picker, brightness |
| [`osvitlenist.yaml`](cards/osvitlenist.yaml) | Outdoor light level: sky with sun, moon and stars |
| [`skhody.yaml`](cards/skhody.yaml) | Stairs: a wave of light running up the steps |
| [`svitlo-lampa.yaml`](cards/svitlo-lampa.yaml) | Light: a breathing incandescent bulb |
| [`temperatura-podachi.yaml`](cards/temperatura-podachi.yaml) | Heating flow: a cast-iron radiator |
| [`termostat-kotla.yaml`](cards/termostat-kotla.yaml) | Boiler thermostat: dial and setpoint |
| [`vologist-gruntu.yaml`](cards/vologist-gruntu.yaml) | Soil moisture: ground cross-section with a root |
| [`znyshchuvach-komakh.yaml`](cards/znyshchuvach-komakh.yaml) | Insect killer: lantern with sparks |
| [`zvolozhuvach.yaml`](cards/zvolozhuvach.yaml) | Humidifier: tank, mist, modes, filter life |

### Deye inverter

Requires a Deye or Sunsynk inverter in HA (Solarman or local Modbus).

| card | what it shows |
|---|---|
| [`batareya-zagalna.yaml`](cards-deye/batareya-zagalna.yaml) | Inverter battery: state of charge and reserve |
| [`generator.yaml`](cards-deye/generator.yaml) | Generator: power and battery charging from it |
| [`merezha.yaml`](cards-deye/merezha.yaml) | Grid: power in or out, three phases |
| [`napruga-fazy.yaml`](cards-deye/napruga-fazy.yaml) | Single phase voltage |
| [`navantazhennia.yaml`](cards-deye/navantazhennia.yaml) | House load |
| [`potuzhnist-batarei.yaml`](cards-deye/potuzhnist-batarei.yaml) | Battery power: charging or discharging |
| [`sonce-pv.yaml`](cards-deye/sonce-pv.yaml) | Solar: production, strings, forecast |
| [`string-pv.yaml`](cards-deye/string-pv.yaml) | A single PV string |
| [`strum-batarei.yaml`](cards-deye/strum-batarei.yaml) | Battery current |
| [`temperatura-batarei.yaml`](cards-deye/temperatura-batarei.yaml) | Battery temperature |

### JK BMS

Requires a JK BMS integration — Bluetooth (`bms_ble`) or RS485.

| card | what it shows |
|---|---|
| [`pak-batarei.yaml`](cards-jk-bms/pak-batarei.yaml) | LiFePO4 pack: charge, cells, delta, cycles |

### Eveus EV charger

Requires the Eveus integration. Your charger names will differ.

| card | what it shows |
|---|---|
| [`zariadka-keruvannia.yaml`](cards-eveus/zariadka-keruvannia.yaml) | EV charger: start and stop |
| [`zariadka-potuzhnist.yaml`](cards-eveus/zariadka-potuzhnist.yaml) | EV charger: power and session |

### Pool

Aquaviva dosing station (`pooldose`), heat pump and filtration on plain switches.

| card | what it shows |
|---|---|
| [`dozatsiia-aquaviva.yaml`](cards-pool/dozatsiia-aquaviva.yaml) | Aquaviva dosing: pH, ORP, reagent levels |
| [`filtratsiia.yaml`](cards-pool/filtratsiia.yaml) | Pool filtration |
| [`pidsvitka.yaml`](cards-pool/pidsvitka.yaml) | Pool light |
| [`teplovyi-nasos.yaml`](cards-pool/teplovyi-nasos.yaml) | Pool heat pump |

### Bambu Lab printer

Requires the Bambu Lab integration.

| card | what it shows |
|---|---|
| [`printer-hud.yaml`](cards-bambu/printer-hud.yaml) | Bambu Lab printer: job, camera, AMS, temperatures |

## How it is built

- **single file** — no images, no fonts, no extra dependencies;
- **fluid sizing** — everything scales from the card's own width, so a card looks right
  both next to a sibling and across the full dashboard;
- **animation that means something** — heating glows, pumping spins, offline goes dark.

## License

MIT.
