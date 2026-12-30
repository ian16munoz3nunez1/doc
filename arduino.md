- Para verificar un archivo para una tarjeta _**Arduino UNO**_

```
arduino --board arduino:avr:uno --verify <filename> -v
```

- Para cargar un sketch a una tarjeta _**Arduino UNO**_

```
arduino --board arduino:avr:uno --port /dev/ttyACM0 --upload <filename> -v
```

- Para verificar un archivo para una tarjeta _**esp32**_

```
arduino --board espressif:esp32:esp32 --verify <filename> -v
```

- Para cargar un sketch a una tarjeta _**esp32**_

```
arduino --board espressif:esp32:esp32:JTAGAdapter=default,PSRAM=disabled,PartitionScheme=default,CPUFreq=240,FlashMode=qio,FlashFreq=80,FlashSize=4M,UploadSpeed=115200,LoopCore=1,EventsCore=1,DebugLevel=none,EraseFlash=none,ZigbeeMode=default --port /dev/ttyUSB0 --upload <filename> -v
```

- Librería de servo motor para _**Arduino**_ [Servo](https://github.com/arduino-libraries/Servo)
- Librería de servo motor para _**esp32**_ [ESP32Servo](https://github.com/jkb-git/ESP32Servo)


# Conexión serial desde terminal

```bash
picocom -b 9600 --omap crlf /dev/ttyACM0
```