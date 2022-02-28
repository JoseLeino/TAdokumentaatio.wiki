# Asetustenjakelu
Nykyisissä TCP/IP-verkoissa työasemat saavat asetuksensa DHCP-Palvelimelta

![DHCP-Liikenne](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/DHCP-Liikenne.png)

## Asetusten haku ensimäisen kerran

**DHCP Discover**-Viesti lähetetään verkon kaikkille koneille, koska DHCP-asiakkaan asetuksissa ei ole tietoa DHCP-palvelimen osoitteista (MAC- Tai IP- osoite) kaikkien koneiden MAC-osoite on `FF.FF.FF.FF.FF.FF.FF`ja IP-osoitteena on 255.255.255.255. Tällaisesta sanomasta käytetään termiä yleislevitysviesti (Broadcast). niitä voi käyttää vain omassa lähiverkkossa. Viestin tarkoituksena on saada vastaus DHCP-Palvelimena toimivalta koneelta.

Palvelin vastaa **DHCP Offer**-viestillä, jonka sisältönä on tarjous konelle sopivista IP-asetuksista. Asiakas ei kuitenkaa saa vielä ottaa asetuksia käyttöön. Tarjouksessa on mukana asetusten käyttöaika (Lease Time).

Saatuaan tarjouksen DHCP-asiakas pyytää saada ottaa tarjouksen mukaiset asetukset käyttöön **DHCP Request**-Viestillä. Palvelin vastaa tähän **DHCP Acknowledgement**-viestillä, jolloin asetukset ovat lopulta käytettävissä. Palvelin voi myös estää niiden käytön lähettämällä **DHCP Not Acknowledged**-viestin. 