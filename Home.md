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

## Osoitteenkääntöpalvelu
Intranet-osoitetta käytetään organisaatioiden sisäisissä verkoissa. Kun liikenne menee internettiin, yksityinen osoite vaihdetaan julkisesksi osoitteeksi Network Addres Translation - palvelussa (NAT).

![NAT-Palvelu](https://github.com/JoseLeino/TAdokumentaatio/blob/main/Docs/Pictures/NAT-Palvelu.png)

| Alkuperäinen lähettäjä | Alkuperäinen lähetysportti | Alkuperäinen vastaanottaja | Alkuperäinen v:ottoportti | Muunettu lähettäjä | Muunettu lähettäjän portti | 
|---|---|---|---|---|---|
|192.168.196.100 | 5237 | 123.77.1.10 | 80 | 86.88.124.2 | 9000 
|192.168.196.105 | 4201 | 123.77.1.10 | 80 | 86.88.124.2 | 9001
