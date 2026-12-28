# Laitteisto

Virrat ja lepokulutus ovat laskettuja, eivät mitattuja.

## Liittimet

### J6: ajoneuvoliitin (MQS 2×6)

| Nasta | Signaali | Nasta | Signaali |
|---|---|---|---|
| 1 | GND | 7 | +12 V |
| 2 | LIN1_INH | 8 | LIN1 |
| 3 | LIN2_INH | 9 | LIN2 |
| 4 | CAN1_L | 10 | CAN1_H |
| 5 | CAN2_L | 11 | CAN2_H |
| 6 | io04 (12 V:n tulo) | 12 | io05 (12 V:n tulo) |

Liitinosat (TE Connectivity, MQS, 12-napainen):

| Osa | Valmistajan osanumero | Mouser |
|---|---|---|
| Levyn rima, kulmamalli, juotetaan käsin | 1355505-1 | 571-1355505-1 |
| Johtosarjan pistokerunko | 968473-1 | 571-968473-1 |
| Pistokerungon suojakansi | 929051-1 | 571-929051-1 |

Pistokerunkoon tarvitaan lisäksi MQS-naaraskontaktit, jotka puristetaan johtoihin. Ne eivät ole tässä luettelossa.

### J5: laajennus (2×4, 2,54 mm)

| Nasta | Signaali | Nasta | Signaali |
|---|---|---|---|
| 1 | 3,3 V | 2 | 5 V (vain lähtö) |
| 3 | GND | 4 | GND |
| 5 | io23 | 6 | TXD0 |
| 7 | io22 | 8 | RXD0 |

J5:n signaalit ovat 3,3 V:n tasoisia.

### J1: USB-C

Ohjelmointi ja 3,3 V:n syöttö. 5 V tehdään vain 12 V:n syötöstä, joten **CAN ei toimi pelkällä USB-syötöllä**.

## CAN-päätevastukset (SW1)

| Kytkimet | Väylä |
|---|---|
| 1 ja 2 | CAN 1 |
| 3 ja 4 | CAN 2 |

Molemmat auki = ei päätettä, toinen kiinni = 120 Ω, molemmat kiinni = 60 Ω.

## GPIO

| GPIO | Käyttö | Suunta |
|---|---|---|
| 0 | LIN 2 RX | tulo |
| 1 | LIN 2 TX | lähtö |
| 2 | CAN 2 TX | lähtö |
| 3 | CAN 2 RX | tulo |
| 4 | io04, 12 V = 0 | tulo |
| 5 | io05, 12 V = 0 | tulo |
| 6 | CAN 1 RX | tulo |
| 7 | LIN 1 RX | tulo |
| 8, 9 | käynnistystila, GPIO9 = BOOT1 | |
| 10 | LED D7, 0 = palaa | lähtö |
| 11 | I/O-laajentimien keskeytys, 0 = aktiivinen | tulo |
| 12, 13 | USB D−, D+ | |
| 16, 17 | TXD0, RXD0 (J5) | |
| 18, 19 | I²C SDA, SCL | |
| 20 | LIN 1 TX | lähtö |
| 21 | CAN 1 TX | lähtö |
| 22, 23 | J5 | vapaa |

CAN- ja LIN-väylien RX-linjat sekä io04 ja io05 ovat nastoissa 0–7, joten ne kaikki voivat herättää ESP32:n deep sleepistä.

## I²C

| Osoite | Piiri |
|---|---|
| 0x20 | U7, TCA6408A |
| 0x21 | U9, TCA6408A |
| 0x40 | U11, INA237 (vastus R3 = 50 mΩ) |
| 0x44 | U10, SHT40 |

### U7 (0x20)

| Nasta | Signaali |
|---|---|
| P0 | CAN 2 nSTB |
| P1 | CAN 2 EN |
| P2 | LIN 1 SLP |
| P3 | LIN 2 SLP |
| P4 | CAN 1 EN |
| P5 | CAN 1 nSTB |
| P6 | INA237:n hälytys, 0 = aktiivinen (tulo) |
| P7 | vapaa (TP4) |

nSTB- ja EN-linjoissa on alasvetovastukset, joten CAN on pois päältä, kunnes ohjelma kytkee sen.

### U9 (0x21)

| Nasta | Signaali |
|---|---|
| P0–P3 | LEDit D1–D4, 0 = palaa |
| P4 | LED D6, 0 = palaa |
| P5 | LED D5, 0 = palaa |
| P6, P7 | vapaat |

## Syöttö

| Piiri | Tehtävä |
|---|---|
| F1, D11 | 2 A:n sulake ja ylijännitesuoja |
| U12, Q3 | väärän napaisuuden suojaus |
| U6 | 5 V, 0,6 A |
| U8 | 3,3 V, 1 A |

U8 saa syöttönsä joko 12 V:sta tai USB:stä. 5 V ja 3,3 V ovat aina päällä, jotta väylät voivat herättää levyn.

## Lepotila

Laskennallinen kulutus 12,6 V:n syötöstä ja huoneenlämmössä:

| Tilanne | Virta |
|---|---|
| Kaikki piirit lepotilassa, D8 poistettu | noin 0,17 mA |
| Sama, D8 palaa | noin 1,5 mA |

D8 palaa aina, kun 3,3 V on päällä. Sen saa pois irrottamalla R49:n. J5:een kytketyn laitteen syöttöä ei voi katkaista ohjelmallisesti.

Ennen deep sleepiä ohjelman pitää:

1. ajaa U4 ja U5 sleep-tilaan go-to-sleep-komennolla
2. asettaa LIN-piirien SLP-linjat alas
3. asettaa INA237 shutdown-tilaan
4. asettaa LED-lähdöt ylös
5. asettaa U7:n P7 sekä U9:n P6 ja P7 lähdöiksi alas, koska ne kelluvat tuloina.
