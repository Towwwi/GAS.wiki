Tässä osiossa on tarkoitus toteuttaa pakollinen c++-ohjelmointi osuus. Tavoitteena on luoda perusluokat ohjelmointia varten, ottaa käyttöön ASC-komponentti ja AttributeSet-luokka pelihahmolle. Tämän osuuden sisältö ei useasti poikkea paljoa projektista riippumatta ja on pakollinen attribuuttien ja iskujen käyttöön. Koodi on aluksi näytetty kuvilla, koska itse opin parhaiten kirjoittamalla koodia, en kopioi/liitä tyyliä käyttäen. Myöhemmin dokumentaatiossa käytetään koodilaatikoita.


GAS ei automaattisesti ole käytössä pelimoottorissa. Se on ollut jo pitkään pelimoottorin koodeissa mutta siitä tehtiin erillinen liitännäinen vasta jälkeenpäin. Liitännäinen pitää laittaa päälle käyttääkseen GAS-ominaisuuksia.
UE4 yläpalkissa kohta:
> Settings -> Plugins -> etsi kohta ”Gameplay Abilities”> (kuva 7).

![Kuva7](https://user-images.githubusercontent.com/55107172/144236545-bc8432e4-e717-449d-9bac-d0a2d5e0af92.png)

*Kuva 7. Aktivoitu GAS liitännäinen.*

Käynnistä nyt UE4 uudestaan ja näin GAS on aktivoitu käytettäväksi projektiin. (Epic Games, 2004–2021.)

## 3.1	ASC-komponentin luominen

Seuraavaksi on tehtävä muokkauksia C++:n sisällä. Tämä toteutus on tehty ”Tranek’s GAS (2021)” dokumentaation kohdan ”3. Setting Up a Project Using GAS” ja ”4.1.2. Setup and Initialization” tavalla. Tapa on yksinkertaisempi kuin Epic Gamesin toteutus ja toimii projektin tarkoituksiin. Tämä toteutustyyli on tarkoitettu soveltuvan valmiinpelin toteuttamiseen.

Jokaisella Unreal Engine-projektilla on ”ProjektinNimi.Build.cd” tyyppinen tiedosto. GAS käyttöä varten sinne on lisättävä kolme ”string(merkkijono)”-arvoa (DependencyModule) (kuva 8). (Tranek, 2021, 3.)

![Kuva8](https://user-images.githubusercontent.com/55107172/144236763-1a2b7448-9c1a-4e7b-be60-5782bade995d.png)

*Kuva 8. ”Private Dependency Modules”*

## 3.2	ASC-komponentin alustaminen

Seuraavaksi pelihahmolle on annettava AbilitySystemComponent (ASC)-komponentti. Komponentin kuvaus ja idea lukee kohdassa ”6.1 Ability System Component” ja tässä osioissa asennamme sen vain valmiiksi käyttöön.
Ensiksi tarvitaan PlayerCharacter ja PlayerState C++-luokat joihin ASC voidaan asettaa. Seuraavaksi luodaan myös uusi C++-luokka ASC:lle (kuva 9). UE4 saattaa ilmoittaa tässä vaiheessa ongelmasta, eikä ASC näy luokissa. Tämä ilmenee vanhemmilla UE4 versioilla ja korjaantuu seuraavan vaiheen jälkeen.

![luokat](https://user-images.githubusercontent.com/55107172/145399226-cfc1cc9e-8e4b-41ea-855e-e54f7ab7b7e4.PNG)

*Kuva 9. Esimerkkejä C++-luokista, jotka luon yleensä suoraan projektin alussa.*

Koska demossa luodaan moninpeli ratkaisua, kohdassa ”5.1 Ability System Component” mainittu Omistaja-Actor on pelihahmon PlayerState-luokka ja Avatar-Actor on pelihahmon Character-luokka. Tämä tarkoittaa, että ASC tulee elämään pelihahmon PlayerState-luokassa.

1. Ensiksi peritään CharacterBase-luokkassa AbilitySystemInterface-luokka ja luodaan konstruktorin (kuva 10).

![save](https://user-images.githubusercontent.com/55107172/145400699-bb908646-742e-4ef6-a804-9a86bc5c2a50.PNG)

*Kuva 10. CharacterBase.h*

2. Seuraavaksi implementoidaan IAbilitySystemInterface ja luodaan TweakObj-osoitin luotuun ASC-komponenttiin (kuva 11).

![characterbase2](https://user-images.githubusercontent.com/55107172/145400974-1455baab-6d8f-489a-b742-ad3b29136d03.PNG)

*Kuva 11. CharacterBase.h // Osoitin ja implementointi ASC_lle.*

3. Tehdään samanlainen lisäys PlayerState-luokassa, eli peritään ”AbilitySystemInterface”-luokka ja luodaan konstruktori (kuva 12).

![1playerstate](https://user-images.githubusercontent.com/55107172/145387751-e4ca2528-0087-4e58-aeb8-9c14d1c70e30.PNG)

*Kuva 12. PlayerStateBase.h*


4. Implementoidaan IAbilitySystemInterface ja luodaan osoitin luotuun ASC-komponenttiin (kuva 13).


![implementpointertoasc](https://user-images.githubusercontent.com/55107172/145388255-ae01f366-30ad-45bf-a535-6337183d0232.PNG)

*Kuva 13. PlayerStateBase.h*

5. Koska ASC on komponentti, pitää se luoda konstruktorissa.
ASC luodaan normaalisti Omistaja-Actorin luokassa, joka tässä tapauksessa on PlayerState-luokka (kuva 14). (Tranek 2021, 4.1.2.)


![asckonstruktor](https://user-images.githubusercontent.com/55107172/145398710-2ad035f1-3249-4a3c-8505-07d210dfabf1.PNG)

*Kuva 14. PlayerStateBase.h // Nyt kun PlayerState-luokka syntyy, se luo ASC:n ja laittaa sen replikoitavaksi moninpelia varten.*


6. Seuraavaksi PlayerState-luokan konstruktorissa määritellään vielä Replikaatiotapa ja verkonpäivitystaajuus moninpelia varten.
PlayerState-luokassa päivitystaajuus on huomattavasti pienempi, joten se nostetaan samaan kuin Character-luokassa (kuva 15). (Tranek 2021, 4.1.2.)


![Kuva15](https://user-images.githubusercontent.com/55107172/144237179-76637502-0a34-4ead-bdcf-095e91f1d711.png)

*Kuva 15. PlayerStateBase.cpp*


7. ASC pitää alustaa Omistaja-Actorissa, eli tässä tapauksessa PlayerState-luokassa, kuin myös Avatar-Actorissa eli tässä tapauksessa pelihahmon Character-luokassa serverillä sekä asiakalla (Server and Client). Serverin alustus tehdään, kun pelihahmo saa käyttöön PlayerController-luokan (kuva 16).
Asiakkaan alustus tehdään pelihahmon OnRep_PlayerState-funktiossa (tämän voi jättää välistä yksinpeleissä) (kuva 17). (Tranek 2021, 4.1.2.)

![image](https://user-images.githubusercontent.com/55107172/145403255-2a423e29-69eb-4ee1-b3c0-a7306d755f26.png)

*Kuva 16. HeroCharacter.cpp // Serverin alustus tehdään PossessedBy-funktiossa.*

![Kuva17](https://user-images.githubusercontent.com/55107172/144237125-227ec8ef-bce9-4238-94ec-1dce7953bbfd.png)

*Kuva 17. HeroCharacter.cpp // Character-luokassa suoritettava ASC:n alustus OnRep_PlayerState-funktiossa.*

Nyt pelihahmolla on käytössä ASC ja se on valmis GAS:n työkalujen käyttöön.

## 3.3	Attribuuttien luominen

Haluamme aluksi hahmoille käyttöön ainakin manan ja elämäpisteet. Tämä tarkoittaa että hahmot tarvitsevat sen nimiset attribuutit ja attribuutit sijaitsevat AttributeSet-luokassa. Luodaan ensimmäisenä AttributeSet C++-luokka (kuva18). Lisäksi kannattaa luoda attribuutti vahingon tuottamiselle, esimerkiksi Damage(vahinko).

![attr1](https://user-images.githubusercontent.com/55107172/144851867-a03b46d7-13fb-4711-ad9e-72ab1f67c1ad.JPG)

*Kuva 18. Luodaan uusi AttributeSet C++-luokka.*

1. AttributeSettiin kannattaa aluksi määritellä pari valmista macroa (kuva 19). Tämä automaattisesti luo "Getter" ja "Setter"-functiot attribuuteille.

![attribtemacro](https://user-images.githubusercontent.com/55107172/145461516-ec3d3d81-2a28-4baf-9a5b-49767926c87e.PNG)

*Kuva 19.  AttributeSetBase.h // Macrot*

2. Seuraavaksi ylikirjoitetaan kolme funktiota (kuva 20):

> PreAttributeChange
> PostGameplayEffectExecute
> GetLifetimeReplicatedProps

![attributeoverride](https://user-images.githubusercontent.com/55107172/145462890-57bf06b6-d6bb-4900-b0f8-adfff752c000.PNG)

*Kuva 20. AttributeSetBase.h // Ylikirjoitetaan funktiot joita AttributeSet hyödyntää.*

3. Nyt luodaan ensimmäinen attribuutti: Health(elämäpisteet) sekä sille maksimi arvo jota pystyy myös muokkaamaan efekteillä, eli MaxHealth(Maksimielämäpisteet) (kuva 21). Moninpeliä luodessa attribuuteille pitää tehdä myös OnRep-funktiot (kuva 22). Jokainen attribuutti luodaan samalla tyylillä, ohjelmoijan pitää vain miettiä kuvaavat nimet attribuuteille, tarvitseeko ne maksimi arvoa ja pitääkö ne replikoida. Damage attribuutilla demossa ei ole maksimi arvoa ja se on olemassa vain serverillä, joten sitä ei tarvitse replikoida. Damage-attribuutti luodaan siksi tässä tapauksessa yksinkertaisemmin kuin toiset attribuutit (kuva 23).

![heathlandmaxhp](https://user-images.githubusercontent.com/55107172/145462935-b4757a3f-41f2-4847-b732-59546f63f61d.PNG)

*Kuva 21. AttributeSetBase.h // Health ja MaxHealth attribuutit.*

![hponreps](https://user-images.githubusercontent.com/55107172/145462953-e0c0a30a-dd47-4792-8397-97963e7a89c9.PNG)

*Kuva 22. AttributeSetBase.h // OnRep-funktiot.*

![damageattribute](https://user-images.githubusercontent.com/55107172/145462972-9324945a-b8d7-455c-9cf3-7b9677fd2c1b.PNG)

*Kuva 23. AttributeSetBase.h // Damage-attribuutti.*

4. AttributeSetBase.h-tiedostosta löytyy nyt tarvittavat funktiot. Seuraavaksi AttributeSetBase.cpp tiedostossa pitää määritellä, mitä funktiot tekevät. Tällä hetkellä täytyy vain lisätä luodut attribuutit GetLifetimeReplicatedProps-funktion sisään (kuva 24) sekä täyttää OnRep-funtiot hyödyntäen luotua macroa (kuva 25). Nämä kummatkin funktiot liittyvät moninpeliominaisuuksiin, joten käytän jokaisessa attribuutissa samoja määreitä. Tavoitellun demon kannalta ei ole tarvetta käyttää muita määreitä.

![16](https://user-images.githubusercontent.com/55107172/145827361-65c9d7a6-940c-495d-a351-d00f392f28a8.PNG)

*Kuva 24. AttributeSetBase.cpp // Jokainen replikoitava attribuutti täytyy lisätä tähän funktioon.*

![17](https://user-images.githubusercontent.com/55107172/145827374-f33294d7-4e5f-4027-9e93-91e3b9f01be7.PNG)

*Kuva 25. AttributeSetBase.cpp // Jokainen replikoitava attribuutti tarvitsee samanlaisen funktion.*

## 3.4 AttributeSet-luokan alustaminen

AttributeSet on luotu ja se sisältää attribuutteja. Attribuutteja ei voi vielä käyttää koska ei ole yhtään hahmoa, jolla AttributeSet olisi käytössä. Attribuutit lisätään InstantGameplayEffect-efektillä, Epic Gamesin suosittelemalla toteutuksella (kuva 26).

![20](https://user-images.githubusercontent.com/55107172/145834686-c434ee9d-4262-4035-b109-24f27df104ec.PNG)

*Kuva 26. Myöhemmin luotava efekti AttributeSet-luokan lisäykseen.*

1. Luodaan PlayerStateBase-luokkaan osoitin ja Getter-funktio samalla tavalla kuin ASC:lle (kuva 27).

![21](https://user-images.githubusercontent.com/55107172/145834699-dc40b5b1-2761-4457-a9e8-0b0aaa48e0fa.PNG)

*Kuva 27. PlayerStateBase.h*

2. Useasti muuttuville attribuuteille kannattaa luoda myös Getter-funktiot PlayerState-luokkaan esimerkiksi, "float GetHealth() const;" (kuva 28). Tätä käytetään yleensä virheidenkorjaamiseen.

![22](https://user-images.githubusercontent.com/55107172/145835476-5372ecf5-d91a-4b92-a1a6-bc612565d4e6.PNG)

*Kuva 28. PlayerStateBase.cpp // Getter-funktioiden toteutus*

3. AttributeSet:stä kannattaa tehdä myös SubObject PlayerState-luokan konstruktorissa (kuva 29).

![23](https://user-images.githubusercontent.com/55107172/145836165-a32e3e82-e1d1-4a69-90a7-001944c31761.PNG)

*Kuva 29. PlayerState.cpp // Konstruktorissa luotu AttributeSet-SubObject.*

4. InitializeAttributes-funktio luodaan CharacterBase-luokkaan. Maailman demossa kaikki liikkuvat olennot periytyvät Character-Base-luokasta ja nekin tarvitsevat attribuutteja, mahdollisesti kokonaan uuden AttributeSet luokan. CharacterBase-luokkaan tulee myös TweakObjectPtr-osoitin AttributeSetBase-luokkaan, SubClass-UGameplayEffect-luokasta ja Setter-funktiot elämäpisteille ja manalle. Setter-funktioita käytetään vain hahmon syntyessä (kuva 30). CharacterBase-luokkaan luodaan myös Getter-funktiot(kuva 31), joita aliluokat hyödyntävä esimerkiksi, "float GetHealth() const;".

![image](https://user-images.githubusercontent.com/55107172/145840690-1ddc63d3-76e5-4fc6-841c-67f6b4722bc3.png)

*Kuva 30. CharacterBase.h // Tarvittavat lisäykset CharacterBase-luokkaan.*


![26](https://user-images.githubusercontent.com/55107172/145849618-208a8afd-aedc-475b-84e7-449aa5dbd118.PNG)

*Kuva 31. CharacterBase.cpp // Getterit.*

5. InitializeAttributes-funktiossa tarkistetaan onko Character-luokalla käytössä toimiva ASC-komponentti ja DefaultAttributes-luokka. Jos DefaultAttributes-luokka on käytössä, attribuutit voidaan asettaa (kuva 32).

![24](https://user-images.githubusercontent.com/55107172/145841608-904877b7-cb1d-48e7-8489-5322de2db754.PNG)

*Kuva 32. CharacterBase.cpp // Attribuuttien asettaminen.*

6. HeroCharacter-luokassa sijaitsevassa PosessedBy-funktion toteutuksessa, määritellään AttributeSet, kutsutaan InitializeAttributes-funktiota sekä laitetaan HeroCharacter-luokan elämäpisteet blueprintissä määriteltävään maksimielämäpiste määrään (kuva 33). 

![27](https://user-images.githubusercontent.com/55107172/145852433-6e5cb2ac-45a4-4431-baa8-45a4b5a7dc28.PNG)
*Kuva 33. HeroCharacter.cpp // Lisätään PosessedBy-funktioon tarvittavat muutokset.*

7. AttributeSetin c++-ohjelmointi osuus on nyt valmis ja tässä vaiheessa voi luoda pelihahmon C++-luokasta ja GameMode-luokasta blueprintit ja pelihahmo projektiin käytettäväksi. Kun HeroCharacter-luokasta on tehty blueprint, sille pitää antaa efekti joka ottaa AttributeSetin käyttöön ja antaa attribuuttien maksimi arvot (kuva 34). Henkilökohtaisesti nimeän kaikki efektit tyylillä, GE_EfektinNimi, koska kyvyn käyttöön liittyy useita eri luokkia joilla on eri merkitykset.

![18](https://user-images.githubusercontent.com/55107172/146144991-17b2445b-9bdc-487b-9084-ff47b41ee037.PNG)

*Kuva 34. GE_HeroAttributes.*

8. Efektin sisällä lisätään kaksi muunninta, jotka ovat välittömiä. Nämä muuntimet ylikirjoittaa elämäpisteiden ja manan maksimiarvot (kuva 35). HeroCharacter C++-luokassa OnPosessed-funktio laittaa attribuutit maksimiarvoon.

![28](https://user-images.githubusercontent.com/55107172/146146339-4e32d6ec-2840-4155-86c9-822a28b8cacf.PNG)

*Kuva 35. GE_HeroAttributes // Instant-modifiers.*

9. Viimeiseksi HeroCharacter-blueprintissä valitaan käyttöön luotu efekti (kuva 36).

![29](https://user-images.githubusercontent.com/55107172/146146941-bf22882e-c5e6-44d2-ac87-08e19ad0253f.PNG)

*Kuva 36. BP_HeroCharacter.*

Nyt pelin käynnistäessä voi kirjoittaa konsoliin "showdebug abilitysystem", jolloin näkee pelihahmon attribuutit ja niiden arvot. Esimerkki toteutuksessa elämäpisteet, mana ja niiden maksimimäärät ovat sata. Damage-attribuutti on nolla, koska sille ei ole määritelty mitään arvoa (Kuva 37).

![30](https://user-images.githubusercontent.com/55107172/146147822-3c03155e-6978-46e6-80b2-b9b5c3ea0cb9.PNG)

*Kuva 37. Pelinsisäinen GAS-debugger.*

## 3.5 Attribuuttien muuttaminen pelin sisällä

Tällä hetkellä projektissa on käytössä attribuutteja, mutta mikään ei muuta niitä. Tavoitteena on luoda alusta, jossa seistäessä pelihahmo ottaa vahinkoa joka sekunti. Actor-tyyppinen Blueprint on sopivat tälläiselle alustalle. Actor tarvitsee myös BoxCollision-alueen, joka tarkistaa mitä alustaan osuu sekä Plane-muodon visualisoimaan aluetta.

Luodaan myös uusi GameplayEffect-Blueprint, GE_DamageTileDamage. Tässä efektissä määritellään mitä muokkauksia attribuutteihin tulee.

1. Vahingon pitää tapahtua joka sekuntti serverillä (kuva 38).

![40](https://user-images.githubusercontent.com/55107172/146164170-5a54dae2-8d6e-4fed-9faf-a345b3b62ec6.PNG)

*Kuva 38. BP_DamageTile*

2. Tarkistetaan osuuko alueeseen HeroCharacter (kuva 39).

![41](https://user-images.githubusercontent.com/55107172/146164236-759c2788-052f-4550-a322-187d423d28c7.PNG)

*Kuva 39. BP_DamageTile*

3. Tarkistetaan että ASC on käytössä ja tehdään siitä muuttuja selkeyden vuoksi (kuva 40).

![42](https://user-images.githubusercontent.com/55107172/146164337-758c578f-fb07-4392-835e-0dfc42c5c484.PNG)
*Kuva 40. BP_DamageTile*

4. Luodaan ja annetaan ASC:lle DamageTile.Damage-tunniste (kuva 41).

![tiledamagetag](https://user-images.githubusercontent.com/55107172/146164812-81352f4c-5cff-4f70-93eb-cde13425bc62.PNG)

*Kuva 41. BP_DamageTIle*

5. Otetaan muistiin tietoa ASC:sta sekä valitaan haluttu efekti-luokka (kuva 42).

![43](https://user-images.githubusercontent.com/55107172/146164944-a77d2d6e-2c5b-40ee-96ea-85518456f9e9.PNG)

*Kuva 42. BP_DamageTile*

6. Asetetaan efektin määrittely ASC:en, kutsutaan CharacterBase-luokan GetHealth-funktiota ja tulostetaan sen arvo näytölle (kuva 43).

![44](https://user-images.githubusercontent.com/55107172/146164978-86af925f-cd25-46cb-a2bb-d8dbaf2d9992.PNG)

*Kuva 43. BP_DamageTile*

7. GE_DamageTileDamage-Blueprintissä lisätään Health-attribuuttiin negatiivinen numero, koska valikossa ei ole vähennystä (kuva 44).

![damage](https://user-images.githubusercontent.com/55107172/146166102-ef1f9f6e-22bc-4ba5-8896-8bc466ca9924.PNG)

*Kuva 44. GE_DamageTileDamage*

Nyt pelihahmon attribuutti vähenee joka sekuntti, jos se on alueella (kuva 45). Pelihahmolle ei tällä hetkellä ole määritelty minimiarvoa attribuuteille, joten elämäpisteet menevät negatiivisen puolelle ja jatkuu loputtomiin.

![hp](https://user-images.githubusercontent.com/55107172/146166370-e9fa02aa-9c22-4bfe-bf40-da8afb76e2f2.PNG)

*Kuva 45. Laatta tekee kymmenen vahinkoa pelaajaan joka sekunti.*