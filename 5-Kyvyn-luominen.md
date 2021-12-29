Tässä osiossa luodaan ensimmäinen kyky ja tarkastellaan sen toimintaperiaatteita sekä mitä kyky pitää sisällään. Tavoitteena on luoda pelihahmolle kyky joka aktivoituu valitun näppäimen painamisesta.

### 5.1 Ensimmäinen kyky

Kyky on nimeltään tulipallo(GA_Fireball). Kyky periytyy GameplayAbilityBase-luokasta ja sen elinkaari on tämä:

- Tarkistetaan kyvyn omistaja.
- Tarkistetaan että kyky voi käynnistyä.
- Käynnistetään valittu animaatio.
- Luodaan tulipallolle projektiili.
- Tarkastetaan mihin projektiili osuu ja hävitetään se.

Tällä hetkellä projektiili ei kuitenkaan vielä tuota vahinkoa.

1. GameplayAbilityBase-luokasta kannattaa luoda Blueprint. Blueprinttiin lisätään ensimmäinen funktio jolla otetaan muistiin kyvyn omistaja (Kuva 53).

![51](https://user-images.githubusercontent.com/55107172/147260728-580a1c6c-ee65-4509-be60-64d5eb494bca.PNG)
Kuva 53. BP_GameplayAbilityBase // GameplayAbilityBase-Blueprinttiin voi lisätä omia funktioita, mitä tarvitaan useammassa kyvyssä.


2. Tällä hetkellä GameplayAbilityBase-luokka on riittävä käytettäväksi ja nyt täytyy luoda luokka kyvylle, joka periytyy GameplayAbilityBase-luokasta. Kyvyt nimetään yleensä tyylillä "GA_KyvynNimi" ja efektit "GE_EfektinNimi". GA tarkoittaa GameplayAbility ja GE GameplayEffect.

3. Kyvyissä on aina kaksi valmista Event-funktiota käytettävänä. ActivateAbility-funktioon määritellään mitä tapahtuu kun kyky aktivoidaan ja OnEndAbility-funktiossa voi määritellä mitä tapahtuu kun kyky lähtee pois käytöstä tai loppuu. Kyvyn alussa voi kutsua äsken luomaamme GetPlayerCharacter-funktiota ja tarkistaa CommitAbility-funktiolla voiko kykyä käynnistää, jos ei niin kyky on lopetettava (Kuva 54).

![53](https://user-images.githubusercontent.com/55107172/147578006-6401a886-7273-4e72-85a0-76947365f4c8.PNG)
Kuva 54. GA_Fireball

4. Seuraavaksi määritellään minkä animaation kyvyn käyttäjä toteuttaa. PlayMontageAndWait-funktiolla toteutetaan animaation käynnistys ja siinnä myös määrittellään mitä sen jälkeen tapahtuu. Kykyjen käyttämisessä on tärkeä tietää milloin kyky lopetetaan ja millon sitä ei saa vielä lopettaa. Kyky ei saa jäädä missään tapauksessa elämään, vaan sen on aina sammuttava jos sitä haluaa käyttää uusiksi. Suurimmissa osissa tämä tarkoittaa että kaikki PlayMontageAndWait-funktion OnTapahtuma-funktiot päätetään EndAbility-funktioon (Kuva 55). Tässä vaiheessa kannattaa luoda AnimationMontage-luokka jonka voi väliaikaisesti laittaa käyttöön kyvyille. Jos animaatiota ei ole asetettu ei myöskään voi määritellä sen OnTapahtuma-funktioita.

5. Tässä kyvyssä synnytetään projektiili, joka on erillinen luokkansa. Projektiili luodaan SpawnActorFromClass-funktiolla. Funktiossa määritellään luotava luokka, miten päin se syntyy maailmaan, törmäys-asetuksia sekä omistaja ja Instigator-luokka. Projektiili luodaan kohdassa kuusi joten Class-funktion voi vielä jättää tyhjäksi. Omistaja ja Instigator-luokka on GetPlayerCharacter-funktiolla saatu HeroCharacter-luokka. HeroCharacter-luokasta voi myös ottaa GetActorTransform-funktiolla arvon projektiilin SpawnTransform-muuttujaan (Kuva 55).

![54](https://user-images.githubusercontent.com/55107172/147578028-d36d6210-e65a-4428-a4ac-ef7f9afdc99a.PNG)
Kuva 55. GA_Fireball // Toistetaan animaatio ja synnytetään projektiili.

6. Nyt on hyvä aika luoda alustava projektiili-Blueprint. Tarkoituksena projektiililla on lentää määritelty matka ja tarkastaa mihin se osuu. Osuttuaan se lähettää tapahtuman EvenTag-muodossa projektiilin Instigator-luokalle, eli tässä tapauksessa HeroCharacter-luokalle. Luodaan siis uusi Actor-Blueprint, esimerkiksi PROJ_Fireball. Myöhemmin luodaan vielä ProjectileBase-Blueprint, josta kaikki projektiilit periytyvät. Projektiilille luodaan Sphere-muoto, Box/SphereCollision-törmäysmuoto ja ProjectileMovement-komponentti (Kuva 56). 
Projektiili-luokka on nyt olemassa, joten sen pystyy laittamaan nyt kohdassa viisi määriteltyyn funktioon synnytettäväksi luokaksi GA_Fireball-luokan sisällä.

![59](https://user-images.githubusercontent.com/55107172/147578239-0f09d576-95b6-4b65-8dce-41087a87bde9.PNG)
Kuva 56. PROJ_Fireball


7. Määritellään BeginPlay-tapahtumassa miten pitkään projektiili kuuluu lentää ilmassa, ennen kuin se katoaa (Kuva 57).

![60](https://user-images.githubusercontent.com/55107172/147578260-66106176-80b6-4734-b88a-93cf839927f6.PNG)
Kuva 57. PROJ_Fireball // Projektiilin lentomatka määritetään näin.

8. Tarkistetaan mihin Collision-komponentti osuu OverLap-funktiolla. Nyt haluan että projektiili reagoi vain luomaani BP_TestEnemyCharacter-Blueprinttiin, joka on vain HeroCharacter-aliluokka erivärisenä. Jatkossa luodaan EnemyCharacterBase-luokka josta kaikki viholliset periytyvät ja osumaa voi tarkastella niihin. Kannattaa myös huomioida että ensimmäisenä Collision-komponentti luultavasti osuu projektiilin luojaan ja pitääkö sen tuhoutua jos se osuu vaikka seinään. Tällä hetkellä riittää kuitenkin että se reagoi vain yhteen haluttuun kohteeseen (Kuva 58).

![61](https://user-images.githubusercontent.com/55107172/147580266-b6e1e234-c8c9-42e3-89c1-6ebe4bd058f5.PNG)
Kuva 58.  PROJ_Fireball

9. Jos projektiili osuu oikeaan kohteeseen siitä kannattaa ottaa ylös tietoa jota voi hyödyntää. Tähän tarvitaan osutun kohteen ASC jonka saa helposti GetAbilitySystemComponent-funktiolla. Kun ASC on muistissa, siitä voi luoda GameplayEventData-rakenteen. Rakenteeseen kannattaa tässä tapauksessa lisätä Target-viittaus joka on osuttu Actor-luokka ja valinnaiseksi objektiksi voi laittaa sen ASC:n.
Nyt kyvyn Instigator-luokalle on ilmoitettava että kyky on osunut kohteeseen. Tämä tehdään SendGameplayEventToActor-funktiolla johon luodaan uusi Event-tunniste. Tunniste kannattaa olla tapahtumaa kuvaava ja sen tyyli on sama kuin kaikissa GAS:n tunnisteissa, esimerkiksi Projectile.DamageActivation. Funktioon liitetään myös Payload-rakenteeseen äsken luotu GameplayEventData-rakenne sekä Actor-määrittelyyn GetInstigator-funktiolla projektiilin Instigator-luokka. Viimeisenä tuhotaan projektiili DestroyActor-funktiolla (Kuva 59).

![62](https://user-images.githubusercontent.com/55107172/147582889-6eb92f39-f812-438b-bc8c-9ca8b7a85a86.PNG)
Kuva 59. PROJ_Fireball

10. Viimeseinä kyvyn sisällä pitää ottaa vastaan kohdassa yhdeksän luotu Projectile.DamageActivation-tapahtumatunniste. Kun projektiili on synnytetty kyvyn sisällä, pitää kyvyn odottaa tapahtumaa ja määrittää mitä sitten tapahtuu. Tämä onnistuu WaitGameplayEvent-funktiolla. Funktiossa valitaan mitä tapahtumaa odotetaan ja se määritetään tunnisteella. Tunniste on projektiili-luokassa lähetetty Projectile.DamageAction-tunniste. Seuraavaksi määritellään mitä tapahtuu kun tunniste on saatu ja tällä hetkellä riittää että tiedämme että kyky on saanut Event-tunnisteen onnistuneesti. Viimeiseki lopetetaan ability EndAbility-funktiolla (Kuva 60).

![57](https://user-images.githubusercontent.com/55107172/147583522-0548a539-a22f-445f-85b1-42d4c4785613.PNG)
Kuva 60. GA_Fireball

Kyky nyt on toiminnassa ja se toimii halutulla tavalla. Tällä hetkellä se ei kuitenkaan ole kovin näyttävä eikä se tuota vielä vahinkoa. Kyky toimii myös moninpelissä, mutta se ei ole sille optimaalinen. Moninpelissä olisi suositeltavaa että vain serveri luo projektiilin ja kukaan muu ei sitä näe. Muille näkyisi vain visuaalinen esitys joka kuvaa projektiilia mutta ei sisällä mitään peliin vaikuttavia toimintoja. Jos kyky ei kuitenkaan toimi halutulla tavalla, kannattaa katsoa dokumentaatiosta kohta Debug.

![63](https://user-images.githubusercontent.com/55107172/147585316-c4b1e933-0edc-4a0b-8f3a-cbcb58739f55.PNG)
Kuva 61. Luodun GameplayAbility-luokan idea.

![64](https://user-images.githubusercontent.com/55107172/147585322-7f0965e9-5d24-401b-a80b-99b4ae68b5fb.PNG)
Kuva 62. Luodun Projectile-luokan idea.
