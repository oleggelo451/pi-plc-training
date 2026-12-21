# Блок 3 — IIoT-стенд (Pi + CODESYS SL + ПЛК-100 + Node-RED)

## Состав
- **Raspberry Pi** (OS Lite): CODESYS SL, Modbus TCP Slave/Master, I²C + PCF8574T, прерывания через FastTask
- **ПЛК-100**: CODESYS 2.3, Modbus
- **Node-RED** (порт 1886): дашборд, MQTT, Modbus
- **Mosquitto** (порт 1883): брокер

## Реквизиты
- ПК1: `192.168.0.103`
- ПЛК-100: `192.168.0.20`
- Pi: кабель `.102` / Wi-Fi `.105` (MAC `00:0F:00:C8:B1:61`)
- ZeroTier: сеть `a581878f7dcd47b4`, ПК1 `10.236.202.13`, Pi `10.236.202.148`
- PCF8574: `0x20`, INT → GPIO17 (пин 11), подтяжка 9.1 кОм
- Docker: mosquitto `:1883`, nodered-pingpong `:1884`, nodered-iiot `:1886`

## Файлы
- `codesys/Pi_Full_IIoT.project` — CODESYS V3.5 для Pi
- `codesys/PLC100.project` — CODESYS 2.3 для ПЛК-100
- `node-red/flows_1886.json` — потоки Node-RED IIoT
- `pi-configs/` — `bridge.conf`, `listener.conf`, `local.conf`
- `docker-compose.yml` — поднять стенд одной командой

## Запуск
```bash
docker compose up -d