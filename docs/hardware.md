# Hardware

Currents and sleep consumption are calculated, not measured.

## Connectors

### J6: vehicle connector (MQS 2×6)

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | GND | 7 | +12 V |
| 2 | LIN1_INH | 8 | LIN1 |
| 3 | LIN2_INH | 9 | LIN2 |
| 4 | CAN1_L | 10 | CAN1_H |
| 5 | CAN2_L | 11 | CAN2_H |
| 6 | io04 (12 V input) | 12 | io05 (12 V input) |

Connector parts (TE Connectivity, MQS, 12 positions):

| Part | Manufacturer part number | Mouser |
|---|---|---|
| Board header, right angle, soldered by hand | 1355505-1 | 571-1355505-1 |
| Wire harness receptacle housing | 968473-1 | 571-968473-1 |
| Cover for the receptacle housing | 929051-1 | 571-929051-1 |

The receptacle housing also needs MQS female contacts, which are crimped onto the wires. They are not included in this list.

### J5: expansion (2×4, 2.54 mm)

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | 3.3 V | 2 | 5 V (output only) |
| 3 | GND | 4 | GND |
| 5 | io23 | 6 | TXD0 |
| 7 | io22 | 8 | RXD0 |

The J5 signals use 3.3 V logic levels and are not 5 V tolerant. Each signal has a 330 Ω series resistor (R66–R69) that limits fault current.

### J7: expansion power (1×3, 2.54 mm)

| Pin | Signal |
|---|---|
| 1 | 12 V, 1 A fuse (F4) |
| 2 | GND |
| 3 | EXT_EN, 3.3 V output from U7 P7 |

J7 is meant for an add-on board with its own regulator, for example an LTE modem. The 12 V supply is taken after the reverse-polarity protection and the current shunt, so the INA237 measures its current too. EXT_EN has a pull-down resistor (R65), so the add-on board stays off until the firmware enables it. The regulator of the add-on board must tolerate the vehicle's voltage transients: D11 limits them to about 53 V.

**The connector is not keyed. Check the orientation before connecting it.**

### J1: USB-C

Programming and 3.3 V supply. The 5 V rail is generated only from the 12 V supply, so **CAN does not work on USB power alone**.

## CAN termination (SW1)

| Switches | Bus |
|---|---|
| 1 and 2 | CAN 1 |
| 3 and 4 | CAN 2 |

Both open = no termination, one closed = 120 Ω, both closed = 60 Ω.

## GPIO

| GPIO | Use | Direction |
|---|---|---|
| 0 | LIN 2 RX | input |
| 1 | LIN 2 TX | output |
| 2 | CAN 2 TX | output |
| 3 | CAN 2 RX | input |
| 4 | io04, 12 V = 0 | input |
| 5 | io05, 12 V = 0 | input |
| 6 | CAN 1 RX | input |
| 7 | LIN 1 RX | input |
| 8, 9 | boot mode, GPIO9 = BOOT1 | |
| 10 | LED D7, 0 = on | output |
| 11 | I/O expander interrupt, 0 = active | input |
| 12, 13 | USB D−, D+ | |
| 16, 17 | TXD0, RXD0 (J5) | |
| 18, 19 | I²C SDA, SCL | |
| 20 | LIN 1 TX | output |
| 21 | CAN 1 TX | output |
| 22, 23 | J5 | free |

The RX lines of the CAN and LIN buses, as well as io04 and io05, are on pins 0–7, so all of them can wake the ESP32 from deep sleep.

## I²C

| Address | Device |
|---|---|
| 0x20 | U7, TCA6408A |
| 0x21 | U9, TCA6408A |
| 0x40 | U11, INA237 (shunt R3 = 50 mΩ) |
| 0x44 | U10, SHT40 |

### U7 (0x20)

| Pin | Signal |
|---|---|
| P0 | CAN 2 nSTB |
| P1 | CAN 2 EN |
| P2 | LIN 1 SLP |
| P3 | LIN 2 SLP |
| P4 | CAN 1 EN |
| P5 | CAN 1 nSTB |
| P6 | INA237 alert, 0 = active (input) |
| P7 | EXT_EN, J7 pin 3, 1 = on |

The nSTB and EN lines have pull-down resistors, so CAN stays off until the firmware enables it.

### U9 (0x21)

| Pin | Signal |
|---|---|
| P0–P3 | LEDs D1–D4, 0 = on |
| P4 | LED D6, 0 = on |
| P5 | LED D5, 0 = on |
| P6, P7 | free |

### INA237 (0x40)

| Setting | Value |
|---|---|
| ADCRANGE | 0 (±163.84 mV, about ±3.28 A with R3) |
| CURRENT_LSB | 100 µA |
| SHUNT_CAL | 4096 (0x1000, the reset value) |

A positive reading is current drawn by the board. Do not use ADCRANGE = 1: its range ends at about 0.82 A. The bus voltage is measured on the supply side of R3.

## Power supply

| Part | Function |
|---|---|
| F1, D11 | 2 A fuse and surge suppressor |
| U12, Q3 | reverse-polarity protection |
| F4 | 1 A fuse for J7 |
| U6 | 5 V, 0.6 A |
| U8 | 3.3 V, 1 A |

U8 is supplied from either 12 V or USB. The 5 V and 3.3 V rails are always on so that the buses can wake the board.

## Sleep mode

Calculated consumption from a 12.6 V supply at room temperature:

| Condition | Current |
|---|---|
| All devices in sleep mode, D8 removed | about 0.17 mA |
| Same, D8 lit | about 1.5 mA |

D8 is lit whenever the 3.3 V rail is on. Remove R49 to disable it. The supply of a device connected to J5 cannot be switched off by firmware.

Before entering deep sleep, the firmware must:

1. put U4 and U5 into sleep mode with the go-to-sleep command
2. set the SLP lines of the LIN transceivers low
3. put the INA237 into shutdown mode
4. set the LED outputs high
5. configure P6 and P7 of U9 as outputs driven low, because they float when used as inputs
6. set EXT_EN (P7 of U7) low to switch off the add-on board.
