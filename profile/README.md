<p align="center">
  <a href="https://shop.mearm.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mimeindustries/mime.co.uk/HEAD/assets/mearm/logo.svg">
      <img src="https://raw.githubusercontent.com/mimeindustries/mime.co.uk/HEAD/assets/mearm/logo_bl.svg" alt="MeArm" width="150">
    </picture>
  </a>
</p>

<p align="center"><strong>The pocket-sized, open source robot arm you build yourself.</strong></p>

<p align="center">
  <a href="https://shop.mearm.com/">Shop</a> ·
  <a href="https://shop.mearm.com/pages/mearm-build-instructions">Build instructions</a> ·
  <a href="https://learn.mearm.com/">Learn</a> ·
  <a href="https://shop.mearm.com/blogs/news">News</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/mimeindustries/mime.co.uk/HEAD/assets/mearm/mearm-pi-product.jpg" alt="An orange MeArm with its joystick controller board" height="240">
</p>

MeArm is a small, affordable robot arm for learning about robotics, electronics and coding. It has four servos, four degrees of freedom and a gripper, and it comes as a flat-pack kit. Control it with joysticks, or program it from an Arduino, micro:bit, Raspberry Pi or Raspberry Pi Pico.

This is where we share the designs and code. New here? Start with the [MeArm repository](https://github.com/MeArm/MeArm).

## Pick your controller

| Controller | Best for | Code | Get one |
|------------|----------|------|---------|
| **WiFi (Arduino compatible)** | A complete kit you can program from a phone, tablet or laptop | [MeArm-Wifi](https://github.com/mimeindustries/MeArm-Wifi) | [Full kit](https://shop.mearm.com/products/mearm-pocket-sized-robot-arm) |
| **BBC micro:bit** | Beginners and classrooms, using MakeCode blocks | [pxt-microbit-mearm](https://github.com/MeArm/pxt-microbit-mearm) | [Controller board](https://shop.mearm.com/products/mearm-controller-board-for-micro-bit) |
| **Raspberry Pi Pico** (beta) | Learning MicroPython | [mearm-pico](https://github.com/MeArm/mearm-pico) | [Controller board](https://shop.mearm.com/products/raspberry-pi-pico-mearm-robot-arm-controller-board) |
| **Raspberry Pi** | Programming in the browser, with a joystick HAT | [mearm-js](https://github.com/mimeindustries/mearm-js) | [MeArm range](https://shop.mearm.com/collections/mearm) |
| **Your own** | Anything that can drive four servos | [MeArm-Arduino](https://github.com/MeArm/MeArm-Arduino) is a good start | [MeArm range](https://shop.mearm.com/collections/mearm) |

The micro:bit and Pico boards don't include the micro:bit or Pico itself. For help deciding, read [Choose the Right MeArm Controller](https://shop.mearm.com/blogs/news/choose-the-right-mearm-controller).

## Find your way around

### Hardware

- [**MeArm**](https://github.com/MeArm/MeArm): laser cutting files and assembly instructions for the arm.
- [**MeArm_microbit_pcb**](https://github.com/MeArm/MeArm_microbit_pcb): KiCad files for the micro:bit controller board.
- [**V1_PCBs**](https://github.com/MeArm/V1_PCBs): the original version 1 controllers, including sliders and joysticks.

### Code for your controller

- [**MeArm-Arduino**](https://github.com/MeArm/MeArm-Arduino): inverse kinematics for Arduino. Tell the gripper where to go in x, y and z, and it works out the servo angles.
- [**pxt-microbit-mearm**](https://github.com/MeArm/pxt-microbit-mearm): MakeCode blocks for the micro:bit.
- [**mearm-pico**](https://github.com/MeArm/mearm-pico): MicroPython firmware for the Pico, and desktop apps to control it over USB.

### Control it from your computer

- [**mearm-web-controller**](https://github.com/MeArm/mearm-web-controller): move the arm from a web page over USB. Works in desktop Chrome, Edge and Opera.
- [**mearm-gui**](https://github.com/MeArm/mearm-gui): control a MeArm, or another servo-based arm, from the desktop or a browser.

### WiFi and Raspberry Pi

The WiFi firmware, Raspberry Pi software and their board designs are in the [Mime Industries organisation](https://github.com/mimeindustries). It's also home to Mirobot, our drawing robot.

## Which version do I have?

| Version | How to recognise it | Typical build time |
|---------|---------------------|--------------------|
| **V3** | PCB in the build, no elastic bands | About 40 minutes |
| **V2** | PCB in the base, uses elastic bands or O-rings | About 30 minutes |
| **V1** | No PCB needed | About 2 hours |

## Open source

MeArm is [certified open source hardware (UK000047)](https://certification.oshwa.org/uk000047.html). Study it, change it, build your own and share what you make. The arm's design is released under [Creative Commons Attribution-ShareAlike 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Other projects have their own licences, so check each repository.

Buying a kit from [our shop](https://shop.mearm.com/) helps us keep sharing the designs and code.

Found a bug or made an improvement? Open an issue or pull request on the relevant repository.

## Get help

- **Building or using a kit:** start with the [build instructions](https://shop.mearm.com/pages/mearm-build-instructions), or email [support@mime.co.uk](mailto:support@mime.co.uk)
- **Schools and everything else:** [info@mime.co.uk](mailto:info@mime.co.uk)
