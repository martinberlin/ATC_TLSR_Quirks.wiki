Required connections

![Hanshow wiring](https://github.com/martinberlin/ATC_TLSR_Quirks/blob/main/USB_UART_Flashing_connection.jpg?raw=true)

3v3 -> VCC
TX  -> RX
RTS -> NRST

Flashing the device is quite straight-forward. Needs an CH340 USB to Serial connected to your PC and you just need to use [WebSerial Firmware flasher Tool](https://atc1441.github.io/ATC_TLSR_Paper_UART_Flasher.html)
RX -> TX is needed only if you want to use Serial debuggging. Same as with ESP32's it sends Serial with a baudrate of 155200.

## Bluetooth over the air update

[Bluetooth OTA update](https://atc1441.github.io/ATC_TLSR_Paper_OTA_writing.html) works great also but of course needs to have the custom firmware first and it's slower than sending it via Serial.

## Putting it together

After successful flashing, and provided BLE OTA also works, you can put back together the batteries if you desolder the serial cables. But be warned that the hacked Firmware consumes about 0.03 mA per hour so the battery won't last for 5 years like Hanshow announces, but much less (Cannot predict but at least 8 to 9x times shorter, since originally consumes 0.003 mA)