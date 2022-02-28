# Asetustenjakelu
Nykyisissä TCP/IP-verkoissa työasemat saavat asetuksensa DHCP-Palvelimelta

![DHCP-Liikenne](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/DHCP-Liikenne.png)

## Asetusten haku ensimäisen kerran

**DHCP Discover**-Viesti lähetetään verkon kaikkille koneille, koska DHCP-asiakkaan asetuksissa ei ole tietoa DHCP-palvelimen osoitteista (MAC- Tai IP- osoite) kaikkien koneiden MAC-osoite on `FF.FF.FF.FF.FF.FF.FF`ja IP-osoitteena on 255.255.255.255. Tällaisesta sanomasta käytetään termiä yleislevitysviesti (Broadcast). niitä voi käyttää vain omassa lähiverkkossa. Viestin tarkoituksena on saada vastaus DHCP-Palvelimena toimivalta koneelta.

Palvelin vastaa **DHCP Offer**-viestillä, jonka sisältönä on tarjous konelle sopivista IP-asetuksista. Asiakas ei kuitenkaa saa vielä ottaa asetuksia käyttöön. Tarjouksessa on mukana asetusten käyttöaika (Lease Time).

Saatuaan tarjouksen DHCP-asiakas pyytää saada ottaa tarjouksen mukaiset asetukset käyttöön **DHCP Request**-Viestillä. Palvelin vastaa tähän **DHCP Acknowledgement (DHCP ACK)**-viestillä, jolloin asetukset ovat lopulta käytettävissä. Palvelin voi myös estää niiden käytön lähettämällä **DHCP Not Acknowledged (HDCP NAK)**-viestin. 

## Asetusten uudistaminen
Kun kone saa ensimäisen kerran itselleen asetukset, se yrittää uudistaa niitä, kun puolet asetusten voimassaoloajasta (Lease Time) on kulunut. Tämä tapahtuu lähettämällä **DHCP-Request**-Viesti uudelleen. Jos saadaan vastauksesksi **DHCP-ACK**-viesti, samoja asetuksia voi käyttää edelleen. Jos viesti on **DHCP NAK**, osoitepyyntö aloitetaan alusta (Discovery - Offer - Request - ACK)

'''
73	18.909504	0.0.0.0	255.255.255.255  	DHCP    344     DHCP Discover - Transaction ID 0xff26d77f
77	19.343744	0.0.0.0	255.255.255.255	        DHCP 	370	DHCP Request  - Transaction ID 0xff26d77f
108	20.343473	192.168.196.10	255.255.255.255	DHCP	342	DHCP Offer    - Transaction ID 0xff26d77f
'''

Edellisessä kaappauksessa nähdään että DHCP-palvelin on tehnyt tarjouksen (77 rivi) ja 192.168.196.10:n tekemästä tarjouksesta on lähetetty tilausvahvistus (ACK)

Seuraavassa tulosteessa näkyy koneelle tarjotut IP-asetukset:

'''
Frame 108: 342 bytes on wire (2736 bits), 342 bytes captured (2736 bits) on interface \Device\NPF_{D27B3BE4-D9BD-480B-B676-07C1E05DD00A}, id 0
Ethernet II, Src: VMware_04:e6:7e (00:0c:29:04:e6:7e), Dst: Broadcast (ff:ff:ff:ff:ff:ff)
Internet Protocol Version 4, Src: 192.168.196.10, Dst: 255.255.255.255
User Datagram Protocol, Src Port: 67, Dst Port: 68
Dynamic Host Configuration Protocol (Offer)
    Message type: Boot Reply (2)
    Hardware type: Ethernet (0x01)
    Hardware address length: 6
    Hops: 0
    Transaction ID: 0xff26d77f
    Seconds elapsed: 0
    Bootp flags: 0x0000 (Unicast)
        0... .... .... .... = Broadcast flag: Unicast
        .000 0000 0000 0000 = Reserved flags: 0x0000
    Client IP address: 0.0.0.0
    Your (client) IP address: 192.168.196.3
    Next server IP address: 192.168.196.10
    Relay agent IP address: 0.0.0.0
    Client MAC address: VMware_7c:04:f4 (00:0c:29:7c:04:f4)
    Client hardware address padding: 00000000000000000000
    Server host name not given
    Boot file name not given
    Magic cookie: DHCP
    Option: (53) DHCP Message Type (Offer)
    Option: (1) Subnet Mask (255.255.255.0)
    Option: (58) Renewal Time Value
    Option: (59) Rebinding Time Value
    Option: (51) IP Address Lease Time
    Option: (54) DHCP Server Identifier (192.168.196.10)
        Length: 4
        DHCP Server Identifier: 192.168.196.10
    Option: (3) Router
        Length: 4
        Router: 192.168.196.2
    Option: (6) Domain Name Server
        Length: 4
        Domain Name Server: 192.168.196.10
    Option: (15) Domain Name
        Length: 12
        Domain Name: firma.intra
    Option: (255) End

'''