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

## Quick Start Guide
Install and have your PiNinja working in less than 5 minutes.

1. Download the latest release from the [Releases](LINK HERE) page.

2. Plug the device into a USB port while holding the boot button. It will show up as a removable media device named RPI-RP2.

3. Install CircutlPython on the Pico

4. Copy the adafruit-circuitpython-raspberry_pi_pico-en_US-8.0.0.uf2 file to the root of the Pico (RPI-RP2). The device will reboot and after a second or so, it will reconnect as CIRCUITPY.

5. Copy the lib folder to the root of the CIRCUITPY

6. Copy _code.py_, and _boot.py_ files to the root of the CIRCUITPY

7. Follow the instructions in README.md to enter safe mode

8. Write your payload in _payload.py_ (You can have up to 6 payload files, from _payload.py_ to _payload_5.py_)

9. Unplug the device from the USB port and remove the code jumper.

Enjoy your PiNinja.