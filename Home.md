# OSTicket-sovellus

_OSTicket on palvelupyyntö hallintaan tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper- V virtuaalikone
Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-V-koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
| --- | --- |
RAM | 4 GB
CPU | ydin | 3 kpl
Levytila | 20 GB
Verkkoliitäntä | NatSwitch
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy | Helpdesk.vhdx
DVD-asema | `M:\lnx\Debian\debian-12.7.0.-amd64-netinst.iso`

![image](https://github.com/user-attachments/assets/a09587bc-57ad-4889-82b3-619e8018a8e3)

Nimetään virtuaalikone (1), valitaan tallennushakemisto (2) ja painetaan Next (3)

![image](https://github.com/user-attachments/assets/a41f2446-56d8-49a3-aebc-53efe1b7b25d)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (Generation 2).

![image](https://github.com/user-attachments/assets/a7c81084-c8d4-40fb-9ca5-d65e9f95d9ab)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.

![image](https://github.com/user-attachments/assets/c3fbac4c-057a-4d84-aa6f-b4c5c1d1ed98)

Valitaan tarkoitukseen soveltuva virtuaalikytkin. `Bridged`-verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi internettiin, sen IP- osoitteen tilalle annetaan oikean koneen IP- osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä internettiin.

![image](https://github.com/user-attachments/assets/f9f3212b-b797-4a58-8d02-53bd65fcda32)
Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1) tai virtuaalikone voi käyttää aiemmin luotua levyä (2) tai se voidaan luoda myöhemmin (3). 

> ⚠️  Oletuksena kiintolevyn koko on 127 GB, levyn koko OSTicketille voi olla esim. 20 GB.

![image](https://github.com/user-attachments/assets/e98d103e-cc37-4c10-a427-0686e1a94b86)

Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmän asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtuva asennus (1). Asennuksen voi tehdä myös oikealta DVD-asemalta tai ISO-tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4).

```
Name: HelpdeskMV
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\HelpdeskMV.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed at a later time
```
## ## Asetusten korjaaminen
![image](https://github.com/user-attachments/assets/ecd2f51c-2a87-4674-a448-32c7fe6e74b8)

![image](https://github.com/user-attachments/assets/e4c694bd-779c-40b4-9253-924f4c757a68)

>:warning: DVD-asema ei toimi, jos asennusmedia lisätään jälkikäteen. Valitse siis asennusmedian sijainti ennen virtuaalikoneen käynnistämistä.