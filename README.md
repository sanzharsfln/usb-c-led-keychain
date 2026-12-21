# USB-C LED Keychain | HyTech Racing Onboarding Project

<p align="center">
  <a href="https://github.com/sanzharsfln/led-keychain-pcb/raw/refs/heads/main/images/demo.mp4"><img src="images/demo.gif" width="270" alt="Plugging in the assembled USB-C keychain and watching the plus and minus LEDs flash"></a>
  <br>
  <a href="https://github.com/sanzharsfln/led-keychain-pcb/raw/refs/heads/main/images/demo.mp4">Watch the 6-second demo (MP4)</a>
</p>

I designed a two-layer PCB in Altium Designer and hand-soldered the components. The keychain runs on 5 V from USB-C and uses an LM555 timer to flash six amber LEDs together about three times a second.

| Front · Altium render | Back · Altium render |
|:---:|:---:|
| ![Four LEDs form a plus and two form a minus](images/front.png) | ![USB-C connector, timer and passives on the back](images/back.png) |

## Circuit design

I split the circuit across two schematic sheets. Both share the same 5 V supply and ground.

| USB-C power input | LM555 timer and LEDs |
|:---:|:---:|
| ![USB-C schematic showing separate 5.1 kΩ resistors on CC1 and CC2](images/usb-c.png) | ![LM555 timing circuit driving six parallel LEDs through a shared resistor](images/timer.png) |

Each USB-C configuration pin has its own 5.1 kΩ pull-down so the board can draw power in either plug orientation. The data pins are unused.

I chose the timing resistors and capacitor for a **3 Hz target with a 53% duty cycle**. The six LEDs share one current-limiting resistor. Two capacitors across the timer’s supply help keep the voltage steady as the LEDs switch.

[Timing calculations and component values](documentation/design.md)

## PCB layout and assembly

I built a custom schematic symbol and SOIC-8 footprint from the LM555 datasheet. I placed the LEDs on the front in a plus/minus pattern and kept the timer, USB-C connector and passives on the back to leave space for the solder-mask artwork and keyring hole.

| Custom SOIC-8 footprint | Two-layer routing |
|:---:|:---:|
| ![Timer land pattern with pin 1 marked](images/footprint.png) | ![Bottom view of traces and vias](images/routing.png) |

Some traces split the bottom ground pour into isolated sections. I used vias to connect those sections through the top pour, then reran the design checks to confirm zero unrouted connections. I also adjusted the artwork spacing and corrected the keyring hole plating before hand-soldering the board.

## Open the project

Download or clone the repository and open [the Altium project](hardware/Keychain_Project_Sanzhar_Seifullin.PrjPcb). Keep the [schematics](hardware/Schematics), [PCB](hardware/PCB) and [libraries](hardware/Libraries) together under `hardware`.

I completed this project with design feedback from HyTech Racing leads using the team’s keychain guide and component library.
