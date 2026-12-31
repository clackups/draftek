# Experiment #006

## BOM
* [Sipeed SPI2HDMI module](https://wiki.sipeed.com/hardware/en/modules/spi2hdmi/spi2hdmi.html)
* [WEMOS LOLIN S3 Pro](https://www.wemos.cc/en/latest/s3/s3_pro.html)

## Wiring

* SCK: 4
* CS: 5
* RST: 6
* IO0: 7
* IO1: 15
* IO2: 16
* IO3: 17
* TE: 18

## Testing

It works, but the maximum real resolution on SPI2HDMI module is 640x480. The 1280×720 mode works with 2x upscaling only, even that the module has enough RAM for higher resolution.

With one of the tested displays the module worked very slowly for some reason.

All in all, not recommended for new builds. 
