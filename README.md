# FillSense

I built a water level alarm with an Arduino Uno, an ultrasonic sensor and a buzzer. The LCD shows the gap between the sensor and the water. As the water rises, the gap gets smaller.

![Warning at 5.1 cm](media/photos/warning-test-5-1cm.jpg)

The warning range is 5 to 10 cm. Below 5 cm the gap is critical. I still need to compare the readings with a ruler.

Follow the [wiring guide](hardware/pin-connections.md), install LiquidCrystal in Arduino IDE and upload the [sketch](firmware/FillSense/FillSense.ino). Keep the electronics dry.

[Alarm settings](docs/system-design.md) · [Tests](docs/testing-results.md) · [Demo](media/demo-video.md)
