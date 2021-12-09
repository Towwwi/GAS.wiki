GAS ei automaattisesti ole käytössä pelimoottorissa. Se on ollut jo pitkään pelimoottorin koodeissa mutta siitä tehtiin erillinen liitännäinen vasta jälkeenpäin. Liitännäinen pitää laittaa päälle käyttääkseen GAS-ominaisuuksia.
UE4 yläpalkissa kohta Settings -> Plugins -> etsi kohta ”Gameplay Abilities” (kuva 7).

![Kuva7](https://user-images.githubusercontent.com/55107172/144236545-bc8432e4-e717-449d-9bac-d0a2d5e0af92.png)
Kuva 7. Aktivoitu GAS liitännäinen.

Käynnistä nyt UE4 uudestaan ja näin GAS on aktivoitu käytettäväksi projektiin. (Epic Games, 2004–2021.)

### 3.1	Pakollinen C++ osuus

Seuraavaksi on tehtävä muokkauksia C++:n sisällä. Tämä toteutus on tehty ”Tranek’s GAS (2021)” dokumentaation kohdan ”3. Setting Up a Project Using GAS” ja ”4.1.2. Setup and Initialization” tavalla.

Jokaisella Unreal Engine-projektilla on ”ProjektinNimi.Build.cd” tyyppinen tie-dosto. GAS käyttöä varten sinne on lisättävä kolme ”string(merkkijono)”-arvoa (DependencyModule) (kuva 8). (Tranek, 2021, 3.)

![Kuva8](https://user-images.githubusercontent.com/55107172/144236763-1a2b7448-9c1a-4e7b-be60-5782bade995d.png)
Kuva 8. ”Private Dependency Modules”

### 3.1	ASC-komponentin alustaminen

Seuraavaksi pelihahmolle on annettava AbilitySystemComponent (ASC)-komponentti. Komponentin kuvaus ja idea lukee kohdassa ”6.1 Ability System Component” ja tässä osioissa asennamme sen vain valmiiksi käyttöön.
Ensiksi tarvitaan PlayerCharacter ja PlayerState C++-luokat joihin ASC voi-daan asettaa. Seuraavaksi luodaan myös uusi C++-luokka ASC:lle (kuva 9). UE4 saattaa ilmoittaa tässä vaiheessa ongelmasta, eikä ASC näy luokissa. Tämä ilmenee vanhemmilla UE4 versioilla ja korjaantuu seuraavan vaiheen jälkeen.

![luokat](https://user-images.githubusercontent.com/55107172/145399226-cfc1cc9e-8e4b-41ea-855e-e54f7ab7b7e4.PNG)
Kuva 9. Esimerkkejä C++-luokista, jotka luon yleensä suoraan projektin alussa.

Koska demossa luodaan moninpeli ratkaisua, kohdassa ”5.1 Ability System Component” mainittu Omistaja-Actor on pelihahmon PlayerState-luokka ja Avatar-Actor on pelihahmon Character-luokka. Tämä tarkoittaa, että ASC tulee elämään pelihahmon PlayerState-luokassa.

1. Ensiksi peritään CharacterBase-luokkassa AbilitySystemInterface-luokka ja luomme konstruktorin (kuva 10).

![save](https://user-images.githubusercontent.com/55107172/145400699-bb908646-742e-4ef6-a804-9a86bc5c2a50.PNG)
Kuva 10. CharacterBase.h.

2. Seuraavaksi implementoidaan IAbilitySystemInterface ja luodaan TweakObj-osoitin luotuun ASC-komponenttiin (kuva 11).

![characterbase2](https://user-images.githubusercontent.com/55107172/145400974-1455baab-6d8f-489a-b742-ad3b29136d03.PNG)
Kuva 11. CharacterBase.h // Osoitin ja implementointi ASC_lle.

2. Seuraavaksi tehdään samanlainen lisäys PlayerState-luokassa, eli peritään ”AbilitySystemInterface”-luokka ja luodaan konstruktori (kuva 12).

![1playerstate](https://user-images.githubusercontent.com/55107172/145387751-e4ca2528-0087-4e58-aeb8-9c14d1c70e30.PNG)
Kuva 12. PlayerStateBase.h


3. Seuraavaksi implementoidaan IAbilitySystemInterface ja luodaan osoitin luotuun ASC-komponenttiin (kuva 13).


![implementpointertoasc](https://user-images.githubusercontent.com/55107172/145388255-ae01f366-30ad-45bf-a535-6337183d0232.PNG)
Kuva 13. PlayerStateBase.h

3. Koska ASC on komponentti, pitää se luoda konstruktorissa.
ASC luodaan normaalisti Omistaja-Actorin luokassa, joka tässä tapauksessa on PlayerState-luokka (kuva 14). (Tranek 2021, 4.1.2.)


![asckonstruktor](https://user-images.githubusercontent.com/55107172/145398710-2ad035f1-3249-4a3c-8505-07d210dfabf1.PNG)
Kuva 14. PlayerStateBase.h // Nyt kun PlayerState-luokka syntyy, se luo ASC:n ja laittaa sen replikoitavaksi moninpelia varten.


4. Seuraavaksi PlayerState-luokan konstruktorissa määritellään vielä Replikaatiotapa ja verkonpäivitystaajuus moninpelia varten.
PlayerState-luokassa päivitystaajuus on huomattavasti pienempi, joten nostamme sen samaan kuin Character-luokassa (kuva 15). (Tranek 2021, 4.1.2.)


![Kuva15](https://user-images.githubusercontent.com/55107172/144237179-76637502-0a34-4ead-bdcf-095e91f1d711.png)
Kuva 15. PlayerStateBase.cpp


5. ASC pitää alustaa Omistaja-Actorissa, eli tässä tapauksessa PlayerState-luokassa, kuin myös Avatar-Actorissa eli tässä tapauksessa pelihahmon Character-luokassa serverillä sekä asiakalla (Server and Client). Serverin alustus tehdään, kun pelihahmo saa käyttöön PlayerController-luokan (kuva 16).
Asiakkaan alustus tehdään pelihahmon ”OnRep_PlayerState”-funktiossa (tämän voi jättää välistä yksinpeleissä) (kuva 17). (Tranek 2021, 4.1.2.)

![image](https://user-images.githubusercontent.com/55107172/145403255-2a423e29-69eb-4ee1-b3c0-a7306d755f26.png)
Kuva 16. HeroCharacter.cpp // Serverin alustus tehdään PossessedBy-funktiossa.

![Kuva17](https://user-images.githubusercontent.com/55107172/144237125-227ec8ef-bce9-4238-94ec-1dce7953bbfd.png)
Kuva 17. HeroCharacter.cpp // Character-luokassa suoritettava ASC:n alustus OnRep_PlayerState-funktiossa.


Nyt pelihahmolla on käytössä ASC ja se on valmis GAS:n työkalujen käyttöön.


