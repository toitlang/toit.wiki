## Devices

### Supported models
 
The various types of devices compatible with Toit are listed below.

Note that the web-based flash-tool (https://console.toit.io/serial) may not work for all devices, and can have different experiences depending on the operating system. If your device should be supported but doesn't work with the web-based tool, download the executable and flash from the command-line.

| Device | Comments |
| --------------- | --------------- |
| [ESP32-WROOM-32](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/hw-reference/modules-and-boards.html#esp32-wroom-32) | Can be flashed with a [programmer](https://www.amazon.com/Programming-Burning-Fixture-Development-Without/dp/B07FP95KM6). |
| [ESP32-WROVER](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/hw-reference/modules-and-boards.html#esp32-wrover-series) | Extra PSRAM is not yet supported. Can be flashed with a [programmer](https://www.amazon.com/Programming-Burning-Fixture-Development-Without/dp/B07FP95KM6). |
| [ESP32-DevKitC v1 / ESP-32S](https://www.banggood.com/ESP32-Development-Board-WiFi+bluetooth-Ultra-Low-Power-Consumption-Dual-Cores-ESP-32-ESP-32S-Board-Geekcreit-for-Arduino-products-that-work-with-official-Arduino-boards-p-1109512.html) | Flashing can be unreliable. Might need to press the 'boot' button or [add a capacitor](https://randomnerdtutorials.com/solved-failed-to-connect-to-esp32-timed-out-waiting-for-packet-header/) |
| [Ai-Thinker ESP32-S](https://www.waveshare.com/esp32-s.htm) | Can be flashed with a [programmer](https://www.amazon.com/Programming-Burning-Fixture-Development-Without/dp/B07FP95KM6). Might not work with the web-based tool. |
| [NodeMCU ESP32 WROOM](https://esphome.io/devices/nodemcu_esp32.html) | Flashing can be unreliable. Might need to press the 'boot' button or [add a capacitor](https://randomnerdtutorials.com/solved-failed-to-connect-to-esp32-timed-out-waiting-for-packet-header/) |
| [ESP32-DevKitC v4](https://www.espressif.com/en/products/devkits/esp32-devkitc) | All dual core models (but not the ESP32-SOLO-1) are supported. However, extra features (like PSRAM) might not be supported. |
| [ESP32-PICO-Kit v4](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-pico-kit.html#get-started-pico-kit-v4-board-front) | Supported. |
| [ESP32-Ethernet-Kit-A_v1.2](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-ethernet-kit.html) | This device exposes two COM ports. The first one is for JTAG and the second one is for flashing. When user selects the first COM port provisioning freezes at 0%. The user must restart the process and select the second COM port which works. |
| [ESP32-CAM](https://www.espressif.com/en/news/ESP32_CAM) | Camera and extra RAM [not yet supported](https://github.com/toitlang/toit/issues/218). Difficult to flash. Requires an external flasher (or a different dev-board) to flash. |
| [AZ-Delivery ESP-32 Dev Kit C V4](https://www.az-delivery.de/en/products/esp-32-dev-kit-c-v4) | Supported. Some users have reported difficulties flashing with console.toit.io |
| [AZ-Delivery ESP32 D1 Mini NodeMCU](https://www.az-delivery.de/en/products/esp32-d1-mini) | Supported. However, some revisions of this device use the 4B2X regulator which is severely underpowered and leads to brownouts when the WiFi is initialized (see the comments at the [Amazon product page](https://www.amazon.de/-/en/AZDelivery-Bluetooth-Internet-Development-Compatible/dp/B08BTR1DCQ)). |
| [KeeYees Mini](https://www.amazon.fr/gp/product/B08TBPBJGV/) | Supported. |
| [WeMos D1 R32](https://community.platformio.org/t/wemos-d1-r32-any-users/15304) | Wroom based. Supported. |
| [M5 Atom Switch](https://shop.m5stack.com/products/atom-hub-switch-kit) | Might need lower baud rates, and thus can't be flashed with the console.toit.io. |
| [M5Core2](https://shop.m5stack.com/products/m5stack-core2-esp32-iot-development-kit) | Uses the ch340 USB-to-serial chip, which needs a [driver-update on macos](https://github.com/WCHSoftGroup/ch34xser_macos). Read the [discussion](https://github.com/toitlang/toit/discussions/5) to see how to use its peripherals. |
| [M5 Stamp-Pico](https://docs.m5stack.com/en/core/stamp_pico) | Requires an external flasher (or a different dev-board) to flash. Note that M5's [ESP32-Downloader](https://docs.m5stack.com/en/tool/usb_downloader) might use the CH92102 chip which requires a [driver-update on macos](https://github.com/WCHSoftGroup/ch34xser_macos). M5 also has a "Driver Installation" section on the [USB Downloader page](https://docs.m5stack.com/en/tool/usb_downloader). |
| [PyCom GPy](https://pycom.io/product/gpy/) | For toit.io needs a manual claiming step. Use the command-line tool and provision with the `--skip-claim` flag: `toit serial provision -p wifi.ssid="MY_SSID" -p wifi.password="my_password" --skip-claim`. Then claim the device in a separate step: `toit device claim HARDWARE_ID`. When using the "monitor" functionality, use the `--attach` flag: `toit serial monitor --attach`. With Jaguar use the `--attach` flag for `jag monitor`. |
| [PyCom LoPy4](https://pycom.io/product/lopy4/) | Same as the GPy. |
| [Heltec WiFi Kit 32](https://heltec.org/project/wifi-kit-32/) | Only supported by OSS Toit. |
| [FireBeetle ESP32-E](https://www.dfrobot.com/product-2231.html) | SKU:DFR0654 Uses the ch340 USB-to-serial chip, which needs a [driver-update on macos](https://github.com/WCHSoftGroup/ch34xser_macos). |
| [FireBeetle ESP32](https://www.dfrobot.com/product-1590.html) | SKU:DFR0478 Uses the ch340 USB-to-serial chip, which needs a [driver-update on macos](https://github.com/WCHSoftGroup/ch34xser_macos). |
| [Olimex DevKit-LiPo](https://www.olimex.com/Products/IoT/ESP32/ESP32-DevKit-LiPo/open-source-hardware) | Open-hardware, with LiPo battery support. |
| [Olimex ESP32-POE](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE/open-source-hardware)[-ISO](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware) | Open-hardware. Requires lower baud rate when flashing and therefore doesn't work with the web-based flashing tool. |
| [Olimex Gateway](https://www.olimex.com/Products/IoT/ESP32/ESP32-GATEWAY/open-source-hardware) | Open-hardware. Ethernet requires an [sdkconfig change](https://github.com/toitlang/toit/blob/aab72c85324a04fd12e6a64286c9177b985c286c/lib/net/ethernet.toit#L43) which can only be done with the open-source version. |
| [Lilygo TTGO Wristband](http://www.lilygo.cn/claprod_view.aspx?TypeId=21&Id=1282&FId=t28:21:28) | Requires lower baud rate when flashing, and therefore doesn't work with the web-based flashing tool. |
| [Lilygo TTGO T7](http://www.lilygo.cn/prod_view.aspx?TypeId=50033&Id=1258) | Requires lower baud rate when flashing, and therefore doesn't work with the web-based flashing tool.  Uses the ch340 USB-to-serial chip, which needs a [driver-update on macos](https://github.com/WCHSoftGroup/ch34xser_macos). |

### Unsupported models

The types of devices known **not** to be compatible with Toit are listed below.

| Device | Comments |
| --------------- | --------------- | 
| [ESP8266](https://www.espressif.com/en/products/socs/esp8266) | Not powerful enough. |
| [ESP32-S2](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware) | Only single core. All boards using this module, like the [ESP32-S2-DevKitC-1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s2/hw-reference/esp32s2/user-guide-s2-devkitc-1.html) or the [ESP32-S2-Saola-1](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s2/hw-reference/esp32s2/user-guide-saola-1-v1.2.html), are not supported. |