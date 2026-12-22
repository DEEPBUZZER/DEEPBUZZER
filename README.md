[![DEEPBUZZER — ESP32, computer vision and Home Assistant](https://raw.githubusercontent.com/DEEPBUZZER/DEEPBUZZER/main/assets/banner.svg)](https://deepbuzzer.github.io/freenove-gc0308-watermeter/)

## Reading a water meter with an ESP32

I wanted to bring the digits on a mechanical water meter into Home Assistant. Before I could read a single digit, the camera driver on my Freenove ESP32-S3 stopped with `0x106`.

I identified the sensor as a **GC0308** and patched [AI-on-the-Edge Device](https://github.com/Slider0007/AI-on-the-edge-device) to capture its raw pixels and encode JPEGs on the ESP32.

**Bench test** · I captured three photos and three video frames on the N8R8 board. All six decoded at 640 × 480. The firmware is still experimental. Next up is testing digit recognition on a mounted meter.

[**Project website**](https://deepbuzzer.github.io/freenove-gc0308-watermeter/)　·　[**Firmware & setup**](https://deepbuzzer.github.io/freenove-gc0308-watermeter/#install)　·　[**Source patch**](https://github.com/DEEPBUZZER/freenove-gc0308-watermeter/blob/main/GC0308.patch)　·　[**Camera test**](https://github.com/DEEPBUZZER/freenove-gc0308-watermeter/blob/main/tools/camera_test.py)
