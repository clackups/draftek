# Experiment 003
## BOM
* [JLX384160G-9805-PN](http://www.jlxlcd.cn/html/zh-detail-1658.html) 5.1-inch, 384×160 dot-matrix monochrome graphic LCD module with SPI interface and 3.3v power, manufactured by Shenzhen Jinglianxun Electronics https://www.aliexpress.us/item/3256809601951569.html
* [WEMOS LOLIN S3 Pro](https://www.wemos.cc/en/latest/s3/s3_pro.html)
## Wiring
* Pin 5 (LEDA): transistor or MOSFET driven by GPIO 4
* Pin 6 (VSS): Ground
* Pin 7 (VDD): +3.3V power
* Pin 8 (RS/SCL): GPIO 5
* Pin 9 (RST): GPIO 6
* Pin 10 (CS): GPIO 7
* Pin 17 (D1, RS) : GPIO 15
* Pin 18 (D0, SDA): GPIO 16

LEDA input can drive up to 200mA, so it cannot be connected directly to the GPIO. 
The following shema with two transistors provides up to 3V on LEDA:
```
3.3V ---------------+-------------- E
                    |
                  [10k]             BC327 (PNP)
                    |
                    +-------------- B
                    |               C ----------> LEDA (module pin 5)
                    |
                 [470 ohm]
                    |
                    C
GPIO4 --[4.7k]--+-- B    BC337 (NPN)
                |   E
             [100k] |
                |   |
GND   ----------+---+------------------ VSS (GND)
```
## Testing
[A short review video](https://youtu.be/lA2FxK6j8Cg)
