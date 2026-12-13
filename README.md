# Motion Raven

An ESP32-C3 raven prop that responds to movement with sound and illuminated eyes. An MPU6050 senses motion, and a MAX98357A amplifier drives the speaker.

## Build the firmware

Use the [PlatformIO project](raven_esp32c3) in this checkout. With PlatformIO Core installed, run these commands from the repository root.

```sh
cd raven_esp32c3
pio run
```

Check the [wiring guide](raven_esp32c3/README.md) before connecting the board. Upload the firmware and LittleFS audio files separately.

```sh
pio run --target upload
pio run --target uploadfs
pio device monitor --baud 115200
```

## Customize the sounds

The firmware looks for `clip1.wav`, `clip2.wav` and `clip3.wav` in [data](raven_esp32c3/data). Keep those names when replacing clips, then repeat the filesystem upload. To change the filenames or motion settings, edit [main.cpp](raven_esp32c3/src/main.cpp) and rebuild and upload the firmware.
