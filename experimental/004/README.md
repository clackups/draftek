# Experiment 004: two monochrome TFT displays

## BOM
* Two YDP420H001-V3 4.2-inch 300x400 full-reflection TFT monochrome displays, ST7306 driver IC, 24-pin SPI interface  https://www.aliexpress.us/item/3256811928276779.html
* [WEMOS LOLIN S3 Pro](https://www.wemos.cc/en/latest/s3/s3_pro.html)

## Wiring

Display 1:
* Pin 9 (TE): GPIO 15
* Pin 10 (RES): GPIO 4
* Pin 11 (D/C): GPIO 5
* Pin 12 (CS): GPIO 16
* Pin 13 (SCLK) : GPIO 6
* Pin 14 (SDI): GPIO 7
* Pin 15 (IOVCC): +3.3V
* Pin 16 (VCI):  +3.3V
* Pin 17 (GND): GND

Display 2:
* Pin 9 (TE): GPIO 17
* Pin 10 (RES): GPIO 4
* Pin 11 (D/C): GPIO 5
* Pin 12 (CS): GPIO 18
* Pin 13 (SCLK) : GPIO 6
* Pin 14 (SDI): GPIO 7
* Pin 15 (IOVCC): +3.3V
* Pin 16 (VCI):  +3.3V
* Pin 17 (GND): GND
