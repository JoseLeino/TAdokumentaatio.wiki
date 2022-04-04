# Nimipalvelut
Käyttäjää ajatellen on helpompaa, että koneilla ja verkoilla on nimet. Datasiirrossa tarvitaan kuitenki osoite: Internetin sisällä IP-osoite ja koneen omassa lähiverkossa lisäksi MAC-osoite. Kun IP-osoite on saatu selville, koneen käyttämä MAC-osoite saadaan selville **ARP-kyselyn** avulla.

Tärkein nimipalveluista on Domain Name Services (DNS)

## DNS-Palvelu
DNS-palvelu toimii kolmen eri tekniikan sekamuotona.

### Iteratiivinen kysely

![Iteratiivinen nimikysely](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/Iteratiivinen%20kysely.png)

1. -7 kysytään kohteen IP-osoitetta nimen perusteella: ``www.ibm.com mikä on IP-osoite?``
2. Kysy juuresta, palautetaan juuripalvelinten IP-Osoitteet (tallennettu palvelimen ``root hint`asetukseen``)
4. Kysy .com-päätteistä vastaavalta nimipalvelimelta. palautetaan niiden IP-osoitelista
6. Kysy .ibm nimipalvelimelta, palautetaan lista ibm.n julkisista nimipalvelimista
8. Lopullinen vastaus wwww.ibm.com + lista sen käyttämistä IP-osoitteista

## Repulsiivinen kysely


![repulsiivinen versio](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/Reprsiivinen.png)
Rekursiivisessa kyselyssä oma DNS-palvelin huolehtii kyselystä asiakkaan puolesta ja tallentaa saamansa vastauksen muita asiakkaita varten välimuistiinsa (DNS Cache). Esimerkissä IBM:n DNS-palvelin kertoo Rasekon DNS-palvelimelle, kuinka kauan se saa pitää tieto välimuistissaan.

## Forwarder-palvelimien käyttäminen
Nykyisin käytetään Forwarder-palvelimia. Organisaatio välittää ulkopuolisia koneita koskevat kyselyt oman Internet-operaattorinsa DNS-palvleimelle, jonka välimuistista vastaus löytyy hyvin suurella todennäköisyydellä.
![forward](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/Forwarder.png)
VMWare-verkoissa käytetään ensimmäisenä Forwarder-palvelinena VMWaren omaa DNS-palvelinta.
