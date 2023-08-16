# Sovelluksen perusarkkitehtuuri

Sovellus koostuu Web-sivustossa, joka näyttää sähkön tuntihinnat seuraavan 24 tunnin ajaksi päivittäin kello 12.00. Lisäksi se hakee ilmatieteen laitoksen sääennustedataa. Tavoitteena on luoda ennustemalli pidemmän aikavälin sähkön hinnan arviointiin.
Sivuston palvelin tallentaa keräämänsä tiedot SQL-pohjaiseen tietokantapalvelimeen. Sivusto toteutetaan MVC-mallin mukaisesti Node.js-palvelimen avulla. Palvelimen hintatietojen perusteella kodin sähkölaitteita voidaan ohjata Raspberry Pi -mikrokontrollerin avulla.

![arkkitehtuuri](https://github.com/TimoKuukka/SmartHome/blob/main/docs/pictures/arkkitehtuuri.drawio.png)

