# Esp32-2can2lin

ESP32-C6-levy, jossa on kaksi CAN- ja kaksi LIN-väylää 12 V:n ajoneuvokäyttöön. Levy on 100 × 60 mm ja nelikerroksinen, ja se on suunniteltu KiCad 9:llä.

![Levyn 3D-kuva](docs/board-3d.png)

> **Versio 1.3 (12/2026). Tätä versiota ei ole vielä valmistettu eikä testattu.**

## Ominaisuudet

- ESP32-C6-WROOM-1-N8: Wi-Fi, Bluetooth LE ja 802.15.4
- 2 × CAN (TCAN1043A-Q1), päätevastus valittavissa kytkimellä
- 2 × LIN (TJA1021BT)
- 2 × 12 V:n tulo, jotka voivat herättää ESP32:n
- Virran ja jännitteen mittaus (INA237), lämpötila ja kosteus (SHT40)
- Syötön suojaus: sulake, ylijännitesuoja ja väärän napaisuuden suojaus
- USB-C ohjelmointiin
- Lepovirta laskennallisesti noin 0,17 mA ilman merkkivaloa D8 ja lisälaitteita

## Dokumentaatio

| Tiedosto | Sisältö |
|---|---|
| [docs/laitteisto.md](docs/laitteisto.md) | liittimet, GPIO:t, I/O-laajentimet, syöttö ja lepotila |
| [docs/valmistus.md](docs/valmistus.md) | valmistus, ladonta ja tarkistukset ennen tilausta |
| [docs/schematic.pdf](docs/schematic.pdf) | kytkentäkaavio |
| [docs/bom.csv](docs/bom.csv) | osaluettelo LCSC-numeroilla |
| [kotelo/](kotelo/) | 3D-tulostettava kotelo |
| [docs/board.step](docs/board.step) | 3D-malli esimerkiksi kotelon suunnitteluun |
| [Levy päältä](docs/board-top.png), [levy alta](docs/board-bottom.png) | kuvat |

## Avaaminen

Avaa `esp32-canlincanlin.kicad_pro` KiCad 9:llä. ESP32-moduulin symboli ja 3D-malli tulevat Espressifin kirjastosta, jonka voi asentaa KiCadin lisäosien hallinnasta (Plugin and Content Manager). Levy avautuu ilman sitäkin.

## Lisenssi

Copyright (C) 2026 oh2ftu

Tämä suunnitelma on vapaa: sitä saa levittää ja muokata GNU General Public License -lisenssin version 3 ehdoilla. Koko teksti on tiedostossa [LICENSE](LICENSE). SPDX-tunnus: `GPL-3.0-only`.

KiCadin, Espressifin ja osavalmistajien symboleita, footprinttejä ja 3D-malleja koskevat niiden omat lisenssit.

## Vastuuvapaus

Suunnitelma julkaistaan sellaisenaan ilman mitään takuuta. Levyllä ei ole ajoneuvohyväksyntää, ja sen käyttö ajoneuvossa on omalla vastuullasi. Älä käytä sitä turvallisuuden kannalta tärkeisiin toimintoihin.
