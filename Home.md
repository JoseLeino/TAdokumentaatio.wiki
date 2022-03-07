#  Julkiset ja yksityiset osoitteet
Julkinen (public) IP-osoite ostetaan operaattorilta. Yksityisiä (private) IP-osoitteita saa käyttää kuka tahansa. Sama osoite voi olla useammalla käyttäjällä samanaikaisesti. Siksi näitä osoitteita ei voi käyttää Internet-liikenteessä. 

## Yksityiset eli intranet-osoitteet

| Luokka | Osoitemäärä / Verkko | Alue | Maski |
|---|---|---|---|
A | n.16 milj. | 10.0.0.0 -10.255.255.255 | 255.0.0.0 (/8)
B | n.65 000 | 172.16.0.0 - 172.31.255.255 | 255.255.0.0 (/16)
C | n.250 | 192.168.0.0 - 192.168.255.255 | 255.255.255.0 (/24)

Intranet-osoitteeesta tulevaa tai niihin menevää liikennettä ei saa välittää internetissä. Operaattorien Runkoreitittimien

on hylättävä kaikki paketit, joissa on lähettäjänä tai vastaanottajana jokin em.intranet-osoite.

## Verkkopeitteet
Ip-osoitteessa on aina kaksi osaa: verkko-osa (network) ja koneosa (host). Nykyisin luokkajakoa ei enää käytetä, vaan verkko- ja koneosien raja kerroyaan verkkopeitteen (maskin) avulla. Käyttössä on 2 tapaa.

### Luokattomat osoitteet
Ipv4-osoitteessa on kaiken kaikkiaan 32 biittiä. Maski kertoo kuinka monta niistä kuuluu verkon osoitteeseen. Esim 192.168.196.100/24 merkintä kertoo, että osoitteen alusta 24 biittiä on verkkoa ja viimeiset 32-24 = 8 biittiä kuuluvat koneosaan.

Verkko-osan pituus ei välttämättä noudata  luokkajakoa, vaan kaikki vaihtoehdot 1-30 biitin välillä ovat mahdollisia. pienimpään mahdolliseen verkoon tarvitaan kaksi laitetta, jolloin osoitteitta on 4: verkkonosoite, 1. kone, 2.Verkon levitysosoite (broadcast), Tälläisiä verkkoja käytetään reittittimien välillä. Seuraavassa kuvassa on orfanisaation ja sen operaattorin välinen valokuituverkko eli ns. linkkiverkko.
![Operaattorin linkkiverkkot](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/Operaattorienlinkkiverkkot.png)

# Yhteydet ja Portit
Kun kone ottaa yhteyden toiseen koneeseen, sen tiedettävä kohdekoneen IP-osoitteen lisäksi sovelluksen käyttämä porttinumero. Yhdessä ne muodostavat ns. Socetin. Termi tarkoittaa pistotulppaa ja analogia on melko osuvat.![UDP-yhteys](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/UDP%20yhteys.png)

UDP-Protokollaa (User datagram protocol) käyttäessä asiakas lähettää palvelimelle viestin, kun palvelimen IP-osoite on selvitetty DNS-palvelimelta- Asiakasohjelmisto tietää aina palvelimen käyttämän porttinumeron. Yhteyden mukana palvelimelle menee tieto asiakkaan käyttämästä IP-osoitteesta ja porttinumerosta. UDP on ns. yhteydetön protokolla, jossa paketit lähetettään siitä erikseen sopimatta. Pakettien perille menoa ei myöskään tarkaisteta protokolla tasolla. UDP-protokollaa kutsutaan tästä syystä lähetä ja rukoile protokollaksi (Send and pray protocol). Käytetään lähinnä pikkusovellusten kanssa. Esim DNS-palvelu perustuu UDP-Protokollaan. Siinä palvelimet käyttävät porttiaa 53 . portteja on kaiken kaikkiaan 65535 kpl.

Jos tarvitaan luotettavaa yhteyttä, käytetään tcp-protokollaa (Transmission control protocol). Siinä socket muodostetaan samalla tavalla. yhteyttä ei kuitenkaa voida avata, ennen kuin sen muodostamisesta on sovittu. Yhteyden aikana laitteet ilmoittavat toisilleen kuinka paljon dataa ne kulloinkin suostuvat ottamaan vastaan ja kuittaavat saamansa paketit määrävälein. Monimutkainen ja hitaampi, mutta luotettava. Käytetään suuremmissa palveluissa esim. Web-palvelut HTTP ja HTTPS käyttävät TCP-protokollaa. 


##  Osoitteenkääntöpalvelu
Intranet-osoitetta käytetään organisaatioiden sisäisissä verkoissa. Kun liikenne menee internettiin, yksityinen osoite vaihdetaan julkisesksi osoitteeksi Network Addres Translation - palvelussa (NAT).

![NAT-Palvelu](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/NAT-Palvelu.png)

| Alkuperäinen lähettäjä | Alkuperäinen lähetysportti | Alkuperäinen vastaanottaja | Alkuperäinen v:ottoportti | Muunettu lähettäjä | Muunettu lähettäjän portti | 
|---|---|---|---|---|---|
|192.168.196.100 | 5237 | 123.77.1.10 | 80 | 86.88.124.2 | 9000 
|192.168.196.105 | 4201 | 123.77.1.10 | 80 | 86.88.124.2 | 9001

>:warning: Kaikki sovellukset eivät käytä porttinumerointia lainkaa. Esimerkiksi PING käyttää ICMP-protokollaa (Internet Control Management Protocol).
Koska ICMP:ssä ei ole porttinumeroita, useampi kone ei voi pingata samaa internetosoitetta. Ping vastaukset (ICMP Reply) internetistä tulevat sille koneelle, jolka ensimäisen aloitti niiden lähettämisen. Toinen kone ei saa vastauksia lainkaan. Koska toisen koneen vastaukset menevät ensimäiselle koneelle sen palomuuri hylkää liikenteen.

# Protokollat ja kapselointi

Lähiverkossa dataa siirretään ethernet-kehyksinä. Niiden sisällä kulkevat korkeamman tason protokollat. Sisäkkäisten pakettirakenteiden käyttämistä kutsutaan kapseloinniksi (Encapsulation). Kullekkin kapselille on käyttöjärjestlmässä oma komponentti. Rakennetta voidaan kuvata myös erilaisten kerrosmallien avulla. Niistä tunnetuin on ISO:n OSI-malli.

![](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/Kapselointi.png)

## Ethernet - kehys
Kehyksen ensimmäinen tieto on tahdistuskuovio, josta verkkokortti tietää, että se lukee kehystä alusta asti. Sen jälkeen tulevat vastaanottavan ja lähettävän koneen MAC-osoitteet (Media Acces Control). Niiden jälkeen tulee 2 kenttää SSAP (Source Service Acces Point) ja DSAP (Destination Service Access Point) joissa oleva numero koodi kertoo, mitä pakettia ethernet-kehys kantaa sisällään. Viimeisenä tietona kehyksessä on varmistussumma. Siitä käytetään kahta lyhennettä FCS (Frame Check Sequence) tai CRC (Cyclical Redundancy Check). Lähettävä verkkokortti laskee sen ja lisää kehyksen loppuun. Vastaanottavaa verkkortti laskee sen myös ja vertaa sitä kehyksen mukana tulleeseen. Jos luku on sama, oletetaan etteivät tiedot ole muuttuneet matkalla.

![](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/Ethernet%20Kehys.png)

Verkkoanalysaattorilla kaapatusta kehyksestä nähdään seuraavat tiedot (WireShark):

    Frame 639: 54 bytes on wire (432 bits), 54 bytes captured (432 bits) on interface \Device\NPF_{D27B3BE4-D9BD-480B-B676-07C1E05DD00A}, id 0
    Encapsulation type: Ethernet (1)
    Frame Length: 54 bytes (432 bits)
    Capture Length: 54 bytes (432 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
    Ethernet II, Src: VMware_14:be:18 (00:0c:29:14:be:18), Dst: VMware_04:e6:7e (00:0c:29:04:e6:7e)
    Destination: VMware_04:e6:7e (00:0c:29:04:e6:7e)
        Address: VMware_04:e6:7e (00:0c:29:04:e6:7e)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: VMware_14:be:18 (00:0c:29:14:be:18)
        Address: VMware_14:be:18 (00:0c:29:14:be:18)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv4 (0x0800)


## IP-Datagrammi
IP-paketin täsmällinen kuvaus löytyy [Wikipediasta](https://en.wikipedia.org/wiki/IPv4)
Yksinkertaistettuna rakenne on seuraava :  ![IPDatagram](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/Pdatagrammi.png)

##  UDP-Datagrammi
lyhyitä ja rutiininluonteisia sanomia lähettäessä käytetään UDP-protokollaa

![](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/UDP%20datgrammi.png)

´´´
Frame 176: 126 bytes on wire (1008 bits), 126 bytes captured (1008 bits) on interface \Device\NPF_{BF491846-201B-4E29-AEFD-6D46F72FCF8E}, id 0
    
    Encapsulation type: Ethernet (1)
    Frame Length: 126 bytes (1008 bits)
    Capture Length: 126 bytes (1008 bits)
    [Frame is marked: False]
    [Frame is ignored: False]
        
Ethernet II, Src: VMware_61:cf:ee (00:0c:29:61:cf:ee), Dst: VMware_b1:55:90 (00:0c:29:b1:55:90)
    Destination: VMware_b1:55:90 (00:0c:29:b1:55:90)
        Address: VMware_b1:55:90 (00:0c:29:b1:55:90)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Source: VMware_61:cf:ee (00:0c:29:61:cf:ee)
        Address: VMware_61:cf:ee (00:0c:29:61:cf:ee)
        .... ..0. .... .... .... .... = LG bit: Globally unique address (factory default)
        .... ...0 .... .... .... .... = IG bit: Individual address (unicast)
    Type: IPv4 (0x0800)
´´´´
## TCP-Segmentti
Silloin, kun tarvitaan luotettavaa tiedonsiirtoa, käytetään TCP-Protokollaa. Siinä on mekanismit yhteyden avaamisesta ja päättämisestä sopimiseen sekä kulloinkin lähetettävän datamäärän hallintaan. Yhteyden avaamisesta ja sulkemisesta käytetään yleisesti termiä kättely (hand shaking) ja siirtomäärien hallinnasta termiä vuonohjaus (Flow control). Kättely tapahtuu lippujen (Flag) avulla ja vuonohjaus ns. ikkunakoon (Window size) avulla. Tarkka kuvaus [Wikipediasta](https://en.wikipedia.org/wiki/Transmission_Control_Protocol).

![Yksinkertaistaistettu TCP-Segmenttin rakenne](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/TCP-Segmentti.png)


