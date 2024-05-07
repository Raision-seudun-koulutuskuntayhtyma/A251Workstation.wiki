# Käyttöjärjestelmä
Käyttöjärjestelmäksi on otettu kaksi vaihtoehtoa:
 
Käyttöjärjestelmä A on 64 bittinen Windows 10 Enterprise 22H2 (`"I:\ms\KJ\EN\SW_DVD9_Win_Pro_10_22H2_64BIT_English_Pro_Ent_EDU_N_MLF_X23-20019.ISO"`).
I-asema on verkkojako `//10.66.0.162/image`

Käyttöjärjestelmä B on 64 bittinen Windows 11 Enterprise 23H2 (`"I:\ms\KJ\EN\SW_DVD9_Win_Pro_11_23H2_64BIT_English_Pro_Ent_EDU_N_MLF_X23-59562.ISO"`)

Molemmista käyttöjärjestelmistä luodaan testiversiot ja ne testataan sekä A253:n että A251:n koneissa.

# USB-asennusmedian valmistaminen

Käyttöjärjestelmä asennetaan USB-laitteelta ja se saadaan käynnistäväksi laitteeksi erillisellä ohjelmalla. Vaihtoehtoina ovat esimerkiksi:

* Windows Media Creation tool, https://www.microsoft.com/en-us/software-download/windows10
* Rufus https://rufus.ie/en/
* Balena Etcher https://etcher.balena.io/

Oppilaitoksen koneissa käynnistäminen USB-laitteelta on estetty BIOS-asetuksissa. Asennuksen mahdollistamiseksi on muutettava käynnistysasetuksia.

Lenovo ThinkCentre M270 -koneessa BIOS-asetuksiin päästään seuraavasti:
* Kun kone käynnistyy paina `F1`-näppäintä

HP Elite Desk 800 G4 TWR -koneessa BIOS-asetuksia voidaan muuttaa seuraavalla tavalla:
* Kun kone käynnistyy paina `F10`-näppäintä
