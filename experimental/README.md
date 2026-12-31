# Draftek experiments

Each experiment connects a display to the same board, a
[WEMOS LOLIN S3 Pro](https://www.wemos.cc/en/latest/s3/s3_pro.html)
(ESP32-S3, MicroSD slot, battery charger), and runs
[Draftling](https://github.com/clackups/draftling) on it with a Bluetooth
keyboard. The folders have the parts, the wiring and the videos.

| # | Display | Result |
| --- | --- | --- |
| [001](001) | Waveshare 7.5" e-paper HAT V2, 800x480 (UC8179) | Works with the fast refresh Draftling has for other 7.5" boards. [Video](https://www.youtube.com/watch?v=dZ4EKycNC7I) |
| [002](002) | 5.83" e-paper, black and white, 648x480 (UC8179) | Runs with the same driver as 001. [Video](https://www.youtube.com/watch?v=Gp15XPyp-K8) |
| [003](003) | 5.1" LCD with 4 grey levels and a backlight, 384x160 (ST7586S) | Works. The backlight needs a transistor switch: it takes more current than a GPIO pin can deliver. [Video](https://youtu.be/lA2FxK6j8Cg) |
| [004](004) | Two 4.2" reflective LCDs, 400x300 each (ST7306) | Works, with one document on each display. The panel voltages and the refresh rate had to be tuned to stop flicker. |
| [005](005) | GooDisplay 5.76" e-paper, 920x680 (SSD2677) | Works, with a fast refresh tuned for typing. [Video](https://www.youtube.com/watch?v=oarf9b0Gfss) |
| [006](006) | HDMI monitor through a Sipeed SPI2HDMI module, 640x480 | Works, but not recommended for new builds. 640x480 is the highest real resolution: in 1280x720 the module only doubles a 640x360 picture. It was very slow with one of the tested displays. |

## What we learned about the LOLIN S3 Pro

* **Solder jumpers:** on our board, the "VBAT" jumper (battery level on
  GPIO 3) and the charging LED's jumper were open. Both had to be bridged.
* **Battery current while idle**, keyboard connected, measured on 005:
  65 mA at first, 50 mA with the Bluetooth radio off between packets, and
  31-33 mA when the chip also sleeps for moments between key presses.
* **Deep sleep:** about 700 uA. About 300 uA of it is the MicroSD card,
  whose power the board cannot switch off.

## Firmware

The experiments are for testing only. Their firmware is in Draftling's
[pull request 158](https://github.com/clackups/draftling/pull/158), which
will not be merged. What is useful for other boards goes into Draftling
separately.
