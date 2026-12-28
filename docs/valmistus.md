# Valmistus

- Nelikerroksinen, 1,6 mm, 100 × 60 mm
- Kaikki ladottavat osat ovat yläpuolella
- Osanumerot ovat LCSC-numeroita, [bom.csv](bom.csv)

## Ennen tilausta

1. Avaa levy KiCadissa ja täytä kuparialueet (**B**). Tallennetussa tiedostossa ne voivat olla täyttämättä.
2. Aja DRC. Tunnetut huomautukset ovat silkkipainon ulkoasua, BOOT1:n ja RESET1:n kirjastoeroja ja J1:n käyttämättömiä nastoja.
3. Tee gerberit, osaluettelo ja sijoittelutiedosto uudelleen. Niitä ei säilytetä tässä repossa.
4. Tarkista osien saatavuus, varsinkin U6, U8, D17 ja D18.

## Ladonta

- **Ei ladota:** C46, R2, R11, R15 ja R62. Ilman R62:ta ja C46:ta U8 toimii kiinteänä 3,3 V:n versiona.
- **Juotetaan käsin:** J5 (2×4-piikkirima, 2,54 mm) ja J6 (TE 1355505-1). J6:n vastakappaleen osat ovat tiedostossa [laitteisto.md](laitteisto.md).
- **BOOT1 ja RESET1** voi jättää pois. ESP32-C6:n voi yleensä ohjelmoida USB:n kautta ilman niitä.
- **D17 ja D18** ovat CAN-linjojen ylijännitesuojat. Asenna ne ennen ajoneuvokäyttöä.

## 3D-malli

[board.step](board.step) on tehty KiCadilla (`kicad-cli pcb export step`). Siitä puuttuvat J1, J5, J6, BOOT1, RESET1, U6, U8 ja U10, joten mittaa liittimet erikseen ennen kotelon suunnittelua.
