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





