# ear

Правило `wb-rules` для поворотного устройства на двух осях: азимут 0–330°, элевация 35–90°.
Хоминг, наведение, сценарии, согласованное ведение осей. Наружу — виртуальное устройство `ear`.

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

Главное: после перезапуска сначала `home`; пока ось едет, новые команды ей игнорируются.

```bash
mosquitto_sub -h 192.168.хх.хх -t '/devices/ear/controls/+' -v
mosquitto_pub -h 192.168.хх.хх -t /devices/ear/controls/home/on      -m 1
mosquitto_pub -h 192.168.хх.хх -t /devices/ear/controls/azimuth/on   -m 120
mosquitto_pub -h 192.168.хх.хх -t /devices/ear/controls/elevation/on -m 60
mosquitto_pub -h 192.168.хх.хх -t /devices/ear/controls/stop/on      -m 1
```

## Установка

Нужны в `wb-mqtt-serial` модули WB-LED (устройство `wb-led_71`: моторы и концевики) и
WB-MCM8 (устройство `wb-mcm8_46`: датчики положения). Имена задаются в начале `ear.js`
(`LED`, `MCM`).

```bash
scp ear.js root@192.168.хх.хх:/etc/wb-rules/
```
