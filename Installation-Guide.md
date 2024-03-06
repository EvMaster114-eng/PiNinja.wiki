<h1 align="center">PiNinja</h1>

<div align="center">
  <strong>Turn your Raspberry Pi Pico into a cheap hacking device</strong>
</div>
<br />
<div align="center">
  <img alt="GitHub code size in bytes" src="https://img.shields.io/github/languages/code-size/EvMaster114-eng/PiNinja">
  <img alt="GitHub license" src="https://img.shields.io/github/license/EvMaster114-eng/PiNinja">
  <a href="https://github.com/dbisu/pico-ducky/graphs/contributors"><img alt="GitHub contributors" src="https://img.shields.io/github/contributors/EvMaster114-eng/PiNinja"></a>
  <img alt="GitHub commit activity" src="https://img.shields.io/github/commit-activity/m/EvMaster114-eng/PiNinja">
  <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/EvMaster114-eng/PiNinja">
</div>
<br />

## Installation Guide
Install and have your USB Rubber Ducky working in less than 5 minutes.

1. Clone the repo or download the code to get a local copy of the files.

2. Download [CircuitPython for the Raspberry Pi Pico](https://circuitpython.org/board/raspberry_pi_pico/).

3. Plug the device into a USB port while holding the boot button. It will show up as a removable media device named `RPI-RP2`.

4. Copy the downloaded _.uf2_ file to the root of the Pico (`RPI-RP2`). The device will reboot and after a second or so, it will reconnect as `CIRCUITPY`.
   
6. Navigate to `lib` in the source code folder and copy _adafruit_hid_ to the lib folder on your Raspberry Pi Pico.

7. Copy _adafruit_debouncer.mpy_ and _adafruit_ticks.mpy_ to the `lib` folder on your Raspberry Pi Pico.

8. Copy _asyncio_ to the `lib` folder on your Pico.

10. Copy _boot.py_ from the source code to the root of your Pico.

11. Copy _code.py_ to the root folder of the Pico.

13. Use the _blank_payload.py_

14. Be careful, if your device isn't in safe mode, the device will reboot and after half a second, the script will run.

15. **Please note:** by default Pico will not show as a USB drive

### Multiple payloads

Multiple payloads can be stored on the Pico.  
To select a payload, ground one of these pins:

- None - _patload.py_
- GP1 - _payload_1.py_
- GP2 - _payload_2.py_
- GP3 - _payload_3.py_
- GP4 - _payload_4.py_
- GP5 - _payload_5.py_