# Wireless Arkenswoop

This fork of the 34-key Arkenswoop was made specifically for nice!view support. It removes the wired split connection. Each half has a nice!nano and communicates with the other over Bluetooth.

| Front of the v0.9.2 PCB | Back of the same PCB |
| :---: | :---: |
| ![Front of the reversible Arkenswoop PCB](images/exports/arkenswoop/front.png) | ![Back of the PCB showing the Choc socket pads](images/exports/arkenswoop/back.png) |

## Build a pair

Order two copies of the [keyboard PCB Gerbers](pcbs/3x5_2/arkenswoop/gerbers.zip) at **1.6 mm** thickness. Flip one PCB to build the opposite hand. The [KiCad project and schematic](pcbs/3x5_2/arkenswoop) are included.

| Part | Quantity for both halves |
| --- | --- |
| nice!nano controller | 2 |
| nice!view display and 1×5, 2.54 mm socket | 1 of each per display-equipped half |
| LiPo battery, 301230 or 301228 | 2 |
| MSK 12C02 power switch | 2 |
| Kailh Choc v1 switch and matching keycap | 34 of each |
| Kailh PG1350 hotswap socket, for a hotswap build | 34 |
| 1N4148W diode, SOD-123 | 36 (17 keys and one encoder push switch per half) |
| EVQWGD001 side-scrolling encoder | 2 |
| B3U-1000P(M) reset switch, optional | 2 |

Follow the [build guide](BUILD_GUIDE.md) for assembly. Bridge the [nice!view jumpers](BUILD_GUIDE.md#display) before fitting the display socket.

## Optional plates and covers

Fabrication files are available for the [switch plate](pcbs/3x5_2/switch-plates/gerbers.zip), [backplate](pcbs/3x5_2/plates/gerbers.zip), and [controller cover](pcbs/mcu-cover/gerbers.zip). For a pair, order two of each part you use. The recommended thickness is 1.2 mm for the backplates and 1 mm for the covers. Allow at least four rubber feet per half.

| Left backplate | Right backplate |
| :---: | :---: |
| ![Map artwork on the left backplate](images/exports/plates/left.png) | ![Map artwork on the right backplate](images/exports/plates/right.png) |

## Origins

This wireless fork is based on [SuperFola’s Arkenswoop](https://github.com/SuperFola/arkenswoop), derived from [Swoop](https://github.com/jimmerricks/swoop), [Sweep](https://github.com/davidphilipbarr/Sweep), and [Ferris](https://github.com/pierrechevalier83/ferris).
