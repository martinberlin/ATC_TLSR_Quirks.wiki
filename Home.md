## Welcome to the ATC_TLSR_Quirks

The WiKi is the place to plan future Quirks and proposals to the original Firmware. This is my first time trying to code something for a [TLSR8359 MCU](http://wiki.telink-semi.cn/doc/ds/PB_TLSR8359-E_Product%20Brief%20for%20Telink%20ULP%202.4GHz%20RF%20SoC%20TLSR8359.pdf) so for sure I'm going to crash things and make some obvious but necessary learning mistakes. 

This Firmware that was put together by [atc1441](https://github.com/atc1441) might beta and work in progress but is already fully functional and offers a nice set of features:

* Starts BLE in the MCU ([Original Firmware](https://www.hanshow.com/esl_solution.html) is only NFC)
* Accepts over the air (OTA) updates from BLE (Amazing feature that has already CRC tests to ensure the right bytes come)
* Is fully working accepting BLE image pushes and consuming between 0.02 and 0.03 Ma in my measurements

This fork is just my personal try to learn more and add features or wishes that I want to test and it does not necessarily follows the original repository Roadmap. 
Some ideas that I will try to implement: 

1. [BLE-image-compression](BLE-image-compression)