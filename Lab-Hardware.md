This page collects some useful lab hardware which has been successfully tested by labgrid users.

## PDUs

Pengutronix uses GUDE 8080 and [87-1210-18](https://gude-systems.com/en/products/expert-power-control-87-1210/) in the rack-based labs. For smaller labs, [plugs supported by Tasmota](https://templates.blakadder.com/plug.html) are an alterternative.

Analog Devices uses tinycontrol tcPDU.

## USB UART / Serial Adapters

Pengutronix uses simple adapters based on the Silicon Labs CP210x ICs.

The Raspberry Pi [Debug Probe](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html) is an alternative which also features Arm SWD, and has an indicator light for when data is being transceived.

## USB Hubs

Any [hub supported by uhubctl](https://github.com/mvp/uhubctl?tab=readme-ov-file#compatible-usb-hubs) should work.

Pengutronix successfully tested the [D-Link DUB-H4 4-Port USB 2.0 Hub](https://www.dlink.com/en/products/dub-h4-4-port-usb-2-hub).

## SD Card Mux / Switcher

Linux Automation USB-SD-Mux [Classic](https://linux-automation.com/de/products/usb-sd-mux.html) and [FAST](https://linux-automation.com/en/products/usb-sd-mux-fast.html) are supported.

## Remote GPIO Control

Pengutronix uses [LXA IOBus 4DO-3DI-3AI](https://linux-automation.com/en/products/lxa-iobus.html) boards, connected via simple CAN-USB-interfaces or the LXA TAC.

Analog Devices uses the following USB GPIO adapters.

- [FT232H](https://ftdichip.com/products/ft232hq/) modules like the [UM232H](https://ftdichip.com/products/um232h/)
- FT-X series modules like the [UMFT234XF](https://ftdichip.com/products/umft234xf/)
- [MCP2221A](https://www.microchip.com/en-us/product/mcp2221a) modules

## Webcam

Pengutronix uses Logitech HD Pro Webcam C920 and a few other [USB UVC](https://en.wikipedia.org/wiki/USB_video_device_class) compatible webcams. Magnetic camera mounts are useful to position them in the lab racks.

## Test Controller

Pengutronix uses the [LXA TAC](https://linux-automation.com/en/products/lxa-tac.html) when an integrated controller is needed.