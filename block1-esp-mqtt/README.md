# Блок 1 — ESP ↔ Node-RED ↔ ESP (MQTT-пинг-понг массивами)

## Цель
ESP A шлёт `[0..10]` → ESP B разворачивает в `[10..0]` → обратно A. Цикл бесконечный, задержка ~5 с.

## Архитектура
ESP A (Роутер 1) ⇄ Mosquitto:1883 ⇄ Node-RED:1884 ⇄ Mosquitto:1883 ⇄ ESP B (Роутер 2)

## Топики MQTT (QoS 0)
| Топик | Кто publish | Кто subscribe |
|---|---|---|
| `esp/A_out` | ESP A | Node-RED |
| `esp/A_in`  | Node-RED | ESP A |
| `esp/B_out` | ESP B | Node-RED |
| `esp/B_in`  | Node-RED | ESP B |

Формат JSON: `{"from":"A"|"B","data":[...]}`

## Реквизиты
- Роутер 1: TP-LINK_88D2 / `192.168.0.1` (Wi-Fi `26237145`)
- Роутер 2: TP-LINK_E7BD4C / `192.168.1.1` (Wi-Fi `46703033`, без интернета)
- ПК1 (Mosquitto + Node-RED 1884): `192.168.0.103`

## Файлы
- `esp8266-A/esp8266-A.ino` — инициатор
- `esp8266-B/esp8266-B.ino` — ответчик (`setBufferSize(512)` обязателен!)
- `node-red/flows_1884.json` — экспорт потоков Node-RED (порт 1884)
- `mqtt-topics.md` — детали по топикам

## Подробно
- Конспект: `../docs/01-block1-esp-mqtt.md`
- Грабли: `../docs/99-grabley.md`