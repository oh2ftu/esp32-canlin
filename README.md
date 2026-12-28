# Esp32-2can2lin

ESP32-C6-levy, jossa on 2 × CAN ja 2 × LIN ajoneuvokäyttöön. Suunniteltu KiCad 9:llä, 4 kerrosta.

**Versio 1.3, 12/2026. Tätä versiota ei ole vielä valmistettu eikä testattu.**

![Levy päältä](docs/board-top.png)

- Kytkentäkaavio: [docs/schematic.pdf](docs/schematic.pdf)
- Takapuoli: [docs/board-bottom.png](docs/board-bottom.png)

## Pääosat

| Osa | Tyyppi | Tehtävä |
|---|---|---|
| U1 | ESP32-C6-WROOM-1-N8 | ohjain |
| U4, U5 | TCAN1043A-Q1 | CAN 2 ja CAN 1 |
| U2, U3 | TJA1021BT | LIN 1 ja LIN 2 |
| U6 | TPSM33606S5Q | 5 V, 0,6 A |
| U8 | TPSM33610S3Q | 3,3 V, 1 A |
| U12, Q3 | LM74700-Q1, DMN6040SVTQ | väärän napaisuuden suojaus |
| U7, U9 | TCA6408A | I/O-laajentimet, I²C 0x20 ja 0x21 |
| U11 | INA237 | virran ja jännitteen mittaus, I²C 0x40 |
| U10 | SHT40 | lämpötila ja kosteus |

## GPIO

| GPIO | Käyttö |
|---|---|
| 21 / 6 | CAN 1 TX / RX |
| 2 / 3 | CAN 2 TX / RX |
| 20 / 7 | LIN 1 TX / RX |
| 1 / 0 | LIN 2 TX / RX |
| 18 / 19 | I²C SDA / SCL |
| 11 | I/O-laajentimien keskeytys |
| 4 / 5 | 12 V:n tulot (J6), 12 V näkyy tilana 0 |
| 10 | LED D7 |
| 22, 23, TXD0, RXD0 | J5 |

## Liittimet

**J6 (MQS 2×6)**

| Nasta | Signaali | Nasta | Signaali |
|---|---|---|---|
| 1 | GND | 7 | +12 V |
| 2 | LIN1_INH | 8 | LIN1 |
| 3 | LIN2_INH | 9 | LIN2 |
| 4 | CAN1_L | 10 | CAN1_H |
| 5 | CAN2_L | 11 | CAN2_H |
| 6 | io04 | 12 | io05 |

**J5 (2×4, 2,54 mm):** 1 = 3,3 V, 2 = 5 V (lähtö), 3 ja 4 = GND, 5 = io23, 6 = TXD0, 7 = io22, 8 = RXD0

**SW1, CAN-päätevastukset:** kytkimet 1 ja 2 = CAN 1, kytkimet 3 ja 4 = CAN 2. Yksi kiinni = 120 Ω, molemmat kiinni = 60 Ω.

## Huomioitavaa

- CAN ei toimi pelkällä USB-syötöllä, koska 5 V tehdään vain 12 V:n syötöstä.
- R62 ja C46 jätetään latomatta, koska U8 on kiinteä 3,3 V:n versio.
- Täytä kuparialueet KiCadissa (B) ennen DRC:tä ja gerber-tiedostojen tekoa.
- ESP32-moduulin symboli ja kotelo ovat Espressifin KiCad-kirjastosta (`PCM_Espressif`).
