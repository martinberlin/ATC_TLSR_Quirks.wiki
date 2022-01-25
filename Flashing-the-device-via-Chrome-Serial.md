Required connections

![Hanshow wiring](https://github.com/martinberlin/ATC_TLSR_Quirks/blob/main/USB_UART_Flashing_connection.jpg?raw=true)

```
USB || ESL tag PCB
3v3 -> VCC
TX  -> RX
RTS -> NRST
```

Flashing the device is quite straight-forward. Needs an CH340 USB to Serial connected to your PC and you just need to use [WebSerial Firmware flasher Tool](https://atc1441.github.io/ATC_TLSR_Paper_UART_Flasher.html)
RX -> TX is needed only if you want to use Serial debuggging. Same as with ESP32's it sends Serial with a baudrate of 155200.

## Bluetooth over the air update

[Bluetooth OTA update](https://atc1441.github.io/ATC_TLSR_Paper_OTA_writing.html) works great also but of course needs to have the custom firmware first and it's slower than sending it via Serial.

## Putting it together

After successful flashing, and provided BLE OTA also works, you can put back together the batteries if you desolder the serial cables. But be warned that the hacked Firmware consumes about 0.03 mA per hour so the battery won't last for 5 years like Hanshow announces, but much less (Cannot predict but at least 8 to 9x times shorter, since originally consumes 0.003 mA)

## Notes about BLE image sending

There is now 3 possibilities to send an image, using 0x03 command followed by buffer (Check the [Chrome BLE send javascript part](https://atc1441.github.io/ATC_TLSR_Paper_Image_Upload.html)) and then depending on the payload:

**0x01** Push raw 1bit per pixel buffer to the display (No compression) 

**0x04** CCITT G4 Tiff decompression. Make test image with image-magick: convert <input> -compress group4 file.tif

**0x05** LZF deflate has less compression ratio for text but is good to reduce up to 2x dithered images (Implemented on Cale.es)

On another note, be aware that if you are paired with device A to the ESL tag, you won't see it from device B. As far as I tested this works only sending with one device at a time. But the same happens with most Bluetooth devices I guess.