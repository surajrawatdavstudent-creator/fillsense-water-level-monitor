# FillSense | Water-Level Monitor

FillSense measures the gap between an ultrasonic sensor and the surface of water. An Arduino Uno displays the gap and alert status on an LCD and sounds a buzzer as rising water approaches the sensor.

**Status:** Working bench prototype. The photos and demo show the build in operation. The ruler-comparison test sheet is still open.

![FillSense system overview](hardware/system-overview.svg)

[Watch the demo](https://drive.google.com/file/d/1bnug7F7jj_QptsPVGImMKt6OIEiTQtgo/view?usp=sharing) · [Full prototype](media/photos/safe-test-10cm.jpg) · [LCD close-up](media/photos/lcd-status-closeup.jpg)

## Alert behavior

| Gap as water rises | LCD status | Buzzer behavior |
| --- | --- | --- |
| Above 10 cm | SAFE | Silent |
| 5–10 cm | WARNING | Short beep at five-second intervals while water is rising |
| Below 5 cm | CRITICAL | Continuous sound while water is rising |

The firmware uses median filtering and different entry and recovery thresholds to reduce rapid changes near a boundary. It silences the buzzer after about three seconds without a detected rise. See the [system design](docs/system-design.md) for thresholds and timing.

## What the prototype showed

![FillSense LCD showing a 5.1 cm gap and WARNING status](media/photos/warning-test-5-1cm.jpg)

The LCD photographed here displays **5.1 cm** and **WARNING**. This is the device’s reported gap. The [test sheet](docs/testing-results.md) tracks independent ruler measurements and buzzer timing.

## Reproduce the build

1. Gather the Arduino Uno, HC-SR04, 16×2 parallel LCD, piezo buzzer and [remaining components](hardware/components.md).
2. Follow the [pin guide](hardware/pin-connections.md) and [wiring diagram](hardware/wiring-diagram.svg). Mount the HC-SR04 above the water and keep the electronics dry.
3. Install **LiquidCrystal**, open [FillSense.ino](firmware/FillSense/FillSense.ino) in the Arduino IDE and upload it to the Uno.
4. Compare the LCD reading with a ruler, then use the [test sheet](docs/testing-results.md) to check the buzzer and sensor error behavior.

[Prototype photos](media/photos/) · [Limitations and future work](docs/limitations-and-future-work.md) · [MIT license](LICENSE)
