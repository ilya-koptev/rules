# ear

Правило `wb-rules` для поворотного устройства на двух осях: азимут 0–330°, элевация 35–90°.
Хоминг, наведение, сценарии, согласованное ведение осей, подсветка. Наружу — виртуальное устройство `ear`.

Полное описание MQTT с примерами — **[`MQTT-API.md`](MQTT-API.md)**.

## Удалённое управление по MQTT

Чтение — `/devices/ear/controls/<контрол>`, команда — тот же топик с `/on`.

| Контрол | Доступ | Назначение |
|---|---|---|
| `azimuth` | чт./зап. | текущий азимут 0–330°; запись = ехать туда |
| `elevation` | чт./зап. | элевация 35–90°; **сейчас заглушка**: значение задаётся и читается, мотор не включается (`EL_STUB` в `ear.js`) |
| `home` | зап. | хоминг и парковка (330° / 90°) |
| `stop` | зап. | остановить всё, прервать сценарий |
| `scenario` | зап. | запустить сценарий |
| `sync` | чт./зап. | оси приходят в цель одновременно |
| `scenarioSteps` | чт. | шаги сценария (JSON) |
| `homed` | чт. | референс установлен |
| `status` | чт. | `idle` / `moving` / `homing` / `parked` / `need home` / `scenario …` / `ERROR: …` |
| `azTicks` / `elTicks` | чт. | импульсы датчика за текущее движение |
| `light` | чт./зап. | подсветка: фактическое состояние канала, запись 1/0 = вкл/выкл |

Главное: после перезапуска сначала `home`; пока ось едет, новые команды ей игнорируются.
На команду mosquitto ничего не отвечает — результат проверять по `status`
(`moving` → `idle` / `parked` / `ERROR: …`), подробнее в [`MQTT-API.md`](MQTT-API.md).

Команда и ответ в терминале (устройство в парковке; кнопки `home`/`stop`/`scenario` значения
не хранят и в ответе не видны):

```console
$ mosquitto_sub -h 192.168.69.106 -t '/devices/ear/controls/+' -v
/devices/ear/controls/azTicks 0
/devices/ear/controls/azimuth 330
/devices/ear/controls/elTicks 0
/devices/ear/controls/elevation 90
/devices/ear/controls/homed 1
/devices/ear/controls/light 0
/devices/ear/controls/scenarioSteps [{"az":250,"el":60},{"pause":3},{"az":120},{"pause":2},{"el":45},{"az":40},{"pause":3},{"el":75},{"az":200},{"pause":2}]
/devices/ear/controls/status parked
/devices/ear/controls/sync 0
```

```bash
mosquitto_pub -h 192.168.69.106 -t /devices/ear/controls/home/on      -m 1
mosquitto_pub -h 192.168.69.106 -t /devices/ear/controls/azimuth/on   -m 120
mosquitto_pub -h 192.168.69.106 -t /devices/ear/controls/elevation/on -m 60
mosquitto_pub -h 192.168.69.106 -t /devices/ear/controls/stop/on      -m 1
mosquitto_pub -h 192.168.69.106 -t /devices/ear/controls/light/on     -m 1
```

## Установка

Нужны в `wb-mqtt-serial` модули WB-LED (устройство `wb-led_71`: моторы и концевики) и
WB-MCM8 (устройство `wb-mcm8_46`: датчики положения), для подсветки — канал LD58. Имена
задаются в начале `ear.js` (`LED`, `MCM`, `LIGHT`; `LIGHT = ""` — без подсветки).

```bash
scp ear.js root@192.168.69.106:/etc/wb-rules/
```
