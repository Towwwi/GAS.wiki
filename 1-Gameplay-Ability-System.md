Tässä osioissa käydään läpi, mikä on GAS-liitännäinen, mitä hyötyä siitä on ja mihin sitä käytetään. Tarkoituksena on saada tietopohja liitännäisen käyttöön.


## 1.1	Mikä on Gameplay Ability System?


”Gameplay Ability System (GAS eli kykyjärjestelmä)” on Epic Gamesin luoma laajennus Unreal Engine-pelimoottorille. Se luotiin alun perin pelin Paragon-hahmojen iskujen ja kykyjen luomiseen. Paragon kuitenkaan ei ikinä päässyt julkaisupisteeseen asti, mutta siinnä käytetyt työkalut ja mallit jäivät Unreal Engine 4:n ja Unreal Engine 5:n käyttöön ilmaiseksi. Myöhemmin Epic Games hyödynsi GAS:ia pelissä Fortnite, joka oli jättimenestys (kuva 1). (Prinke 2021.)

![1200px-Fortnite_gameplay](https://user-images.githubusercontent.com/55107172/144231425-0e46546f-b08d-4bf5-bcf3-6a0246fc7d77.png)

*Kuva 1. Pelin Fortnite kaikki kyvyt ja rakentaminen on tehty käyttäen GAS-liitännäistä (Wikipedia 2021).*

GAS ei kuitenkaan heti tullut pelikehittäjien suosioon. Pitkään GAS ei ollut valittavissa laajennuksien joukosta ja se oli vain sisällä pelimoottorin koodissa. Pelikehittäjät eivät siis välttämättä tienneet edes sen olemassaoloa, tai sitä ei osattu hyödyntää. Myös dokumentaatio oli äärimmäisen puutteellista. Myöhemmin Epic Games kuitenkin lisäsi erillisen valinnan laajennukset valikkoon nimeltä ”Gameplay Ability System”. Siitä lähtien GAS:n käyttö on yleistynyt suuresti ja dokumentaatiota aiheesta löytyy jo paljon enemmän. (Sabre-DartStudios 2018.)

GAS on siis erittäin joustava rajapinta rakentaa RPG (roolipeli) tai MOBA (taisteluareenamoninpeli) esiintyviä kykyjä ja ominaisuuksia. Sen avulla voi rakentaa toimintoja tai passiivisia kykyjä pelin hahmojen käytettäväksi sekä tehosteita, jotka voivat lisätä tai kuluttaa erilaisia ominaisuuksia näiden toimintojen seurauksena. Liitännäisellä pystyy myös säätämään helposti, milloin, miten ja missä kykyjä voi käyttää sekä miten ne käyttäytyvät. GAS voi auttaa käyttäjää suunnittelemaan, toteuttamaan ja yhdistämään tehokkaasti pelin sisäisiä kykyjä yksinkertaisesta hyppäämisestä, niin monimutkaisiin kykyihin kuin nykyaikaisissa RPG- tai MOBA-nimikkeissä on nähty. (Epic Games 2004–2021.)


## 1.2	GAS:n hyödyt


Useasti ohjelmoijat luovat omia tapoja luoda attribuutteja ja kyky/iskuja ominaisuuksien luomiseen. Tämä yleensä johtuu halusta luoda oma systeemi, jota on helppo lukea ja muokata, eikä tarvitse pelätä liitännäisen tuomia rajotteita. GAS kuitenkin on erittäin joustava rajoitteiden suhteen ja lähes kaikkea pystyy muokkaamaan projektin toimintojen ja tyylin mukaan.  (Epic Games 2004–2021.)

GAS:n kaikki kyvyt tukevat projektiilien ennustamista (prediction) ja kykyjen ennalleen palauttamista (rollback). Ennustaminen ja palauttaminen on enemmän monipeliominaisuuksia ja siksi niitä ei käydä läpi. Ohjelmoijan on kuitenkin tärkeä huomioida, että nämä toiminnot ovat GAS:n avulla helppo toteuttaa ja se helpottaa moninpeliohjelmointia todella paljon. (SabreDartStudios 2018.)


## 1.3	Iskut ja kyvyt


Ennen kuin rupeaa tekemään kykyjä ja iskuja peliin, kannattaa miettiä, mitä kyvyt ja iskut pelissä voisivat olla. Pelaajan hahmolla roolipelissä on yleensä mahdollista esimerkiksi hypätä, avata ovia, vaihdella aseita, ampua, rakentaa, lyödä miekalla, juosta eri nopeuksilla ja käyttää erilaisia rohtoja ja juomia. Kaikki nämä voisivat olla pelissä kykyjä ja itse toteuttaisin kaikki varmasti hyödyntäen GAS:ia. Hyppäämiselle tosin on olemassa jo valmis funktio Unreal Enginessä joka omiin projekteihini on soveltunut hyvin vähäisellä muokkaamisella.  

GAS:ia käyttäessä ei ole varsinaista sääntöä siihen missä sitä kannattaa hyödyntää ja missä ei, mutta yleensä, ”Tranek’s GAS (2021)”-dokumentaation mukaan "kannattaa jättää tavalliset liikkumiskäskyt ja jotkut HUD-ominaisuudet omiksi toiminnoikseen". Esimerkiksi tavaran ostaminen kaupasta ei kannata olla GAS:lla luotu kyky, vaan oma suunniteltu mekaniikkansa, jossa voi käyttää toki esimerkiksi GAS:in attribuuttia valuuttana. (Tranek 2021, 4.6.1.)