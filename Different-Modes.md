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

## **Different Modes**

## Safe mode

To edit the payload, enter safe mode by connecting the pin 9 (`GP6`) to any ground pin (`GND`), this will stop the PiNinja from running the payload on your computer.
The easiest way to do so is by using a jumper wire between the pins seen below.

![Safe mode pins](https://raw.githubusercontent.com/EvMaster114-eng/PiNinja/main/images/safe_mode.png)

## USB enable/disable mode

If you need the PiNinja to not show up as a storage device, follow these instructions:
- Connect a jumper wire between pin 21, 22, 24, 25, 26, 27, 29, 31, 32, or 34 (`GP16`, `GP17`, `GP18`, `GP19`, `GP20`, `GP21`, `GP22`, `GP26_A0`, `GP27_A1`, `GP28_A2`) and any ground pin (`GND`).  
This will prevent the PiNinja from showing up as a USB drive when plugged into the computer.  
- Remove the jumper and reconnect to your PC to reprogram.  

The default mode is USB mass storage disabled.   

![USB enable/disable mode](https://raw.githubusercontent.com/EvMaster114-eng/PiNinja/main/images/show_storage.png)