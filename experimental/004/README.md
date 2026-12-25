# Experiment 004: two monochrome TFT displays
## BOM
* Two YDP420H001-V3 4.2-inch full-reflection TFT monochrome displays, ST7306 driver IC, 24-pin SPI interface  https://www.aliexpress.us/item/3256811928276779.html
* * [WEMOS LOLIN S3 Pro](https://www.wemos.cc/en/latest/s3/s3_pro.html)
## Wiring
* Pin 5 (LEDA): transistor or MOSFET driven by GPIO 4
* Pin 6 (VSS): Ground
* Pin 7 (VDD): +3.3V power
* Pin 8 (RS/SCL): GPIO 5
* Pin 9 (RST): GPIO 6
* Pin 10 (CS): GPIO 7
* Pin 17 (D1, RS) : GPIO 15
* Pin 18 (D0, SDA): GPIO 16
