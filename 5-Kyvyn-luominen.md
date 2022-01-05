Tässä osiossa luodaan ensimmäinen kyky ja tarkastellaan sen toimintaperiaatteita sekä mitä kyky pitää sisällään. Tavoitteena on luoda pelihahmolle kyky joka aktivoituu valitun näppäimen painamisesta.

### Oikeasti ensimmäinen kyky

Ensimmäinen kyky on nimeltään HealthRegen. Kyky lisää käyttäjälleen valitunmäärän elämäpisteitä, tekee animaation ja luo halutun partikkeli-efektin visualisoimaan kykyä.
Kyky koostuu viidestä luokasta, GameplayAblityBase-luokka, kolme GameplayEffect-luokkaa sekä GameplayCue-luokka. Luokat kannattaa selkeyden vuoksi nimetä kuvaavaksi. Itse nimeän GameplayAbility-luokat näin: GA_KyvynNimi. GameplayEffect-luokat ja GameplayCue-luokat nimetään samaa periaatetta käyttäen: GE_EfektinNimi, GE_EfektinNimiCost, CUE_HealthRegen.

1. Aluksi luodaan kyky-luokka (GA_HealthRegen) ja kyvylle efekti-luokka (GE_HealthRegen).

2. Kyvyissä on aina kaksi valmista Event-funktiota käytettävänä. ActivateAbility-funktioon määritellään mitä tapahtuu kun kyky aktivoidaan ja OnEndAbility-funktiossa voi määritellä mitä tapahtuu kun kyky lähtee pois käytöstä tai loppuu. Kyvyn alussa voi kutsua äsken luotua GetPlayerCharacter-funktiota ja tarkistaa CommitAbility-funktiolla voiko kykyä käynnistää, jos ei niin kyky on lopetettava (Kuva 54). Tässä kyvyssä voi kuitenkin GetPlayerCharacter-funktion jättää kutsumatta.

![U54](https://user-images.githubusercontent.com/55107172/148220537-a237a638-c219-413c-bf4b-62f176a56193.PNG)
Kuva 54. GA_HealthRegen

3. Seuraavaksi määritellään minkä animaation kyvyn käyttäjä toteuttaa. PlayMontageAndWait-funktiolla toteutetaan animaation käynnistys ja siinnä myös määrittellään mitä sen jälkeen tapahtuu. Kykyjen käyttämisessä on tärkeä tietää milloin kyky lopetetaan ja millon sitä ei saa vielä lopettaa. Kyky ei saa jäädä missään tapauksessa elämään, vaan sen on aina sammuttava jos sitä haluaa käyttää uusiksi. Suurimmissa osissa tämä tarkoittaa että kaikki PlayMontageAndWait-funktion OnTapahtuma-funktiot päätetään EndAbility-funktioon (Kuva 55).

![U55](https://user-images.githubusercontent.com/55107172/148221054-f69e35c6-5ce0-4cff-945e-9c0da0affbf2.PNG)
Kuva 55. GA_HeathRegen

4. Kyvyn omistajalle lisätään efekti, joka lisää omistajan elämäpisteitä ja sitten kyky lopetetaan. Jos haluaa nähdä elämäpistemäärän muuttuvan, voi tehdä kuvan mukaisen PrintString-funktion (Kuva 56). ApplyGameplayEffectToOwner-funktioon määritellään GameplayEffect-luokka, joka on luotu GE_HealthRegen luokka.
 
![U56](https://user-images.githubusercontent.com/55107172/148222130-a3cb6890-f3d8-4c53-aeee-ceb8f55bbaf8.PNG)
Kuva 56. GA_HealthRegen

5. ClassDefaults-valikossa valitaan myös kyvylle sopiva kyky-ID ja Input-ID, sekä lisätään kykyä kuvaava AbilityTag-tunniste (Kuva 57).

![U57](https://user-images.githubusercontent.com/55107172/148222384-950e5dbc-18ca-40a3-9d9b-d13bf3081a3f.PNG)
Kuva 57. GA_HealthRegen

6. GE_HealthRegen-luokassa määritetään mitä attribuuttia halutaan muokata ja miten. Tässä kyvyssä lisätään Health-attribuuttiin kaksikymmentä (Kuva 58).

![U58](https://user-images.githubusercontent.com/55107172/148222939-7956dd8b-569d-496c-a22f-3d687c91b810.PNG)
Kuva 58. GE_HealthRegen

7. GameplayEffectAssetTag kohtaan "Added" voi lisätä efektiä kuvaavan tunnisteen (Kuva 59).

![ylim1](https://user-images.githubusercontent.com/55107172/148233040-ffa3245a-5f97-46a5-b0f4-7af0e669f32c.PNG)
Kuva 59.

8. Luodaan kaksi uutta GameplayEffect-luokkaa, GE_HealthRegenCost ja GE_HealthRegenCD(Cooldown). Cost-luokassa määritetään paljonko pelaajan manaa kyky maksaa ja CD-luokassa määritellään miten usein kyvyn voi käynnistää tietyssä ajassa.

9. GE_HealthRegenCost-luokassa lisätään Mana-attribuuttiin -20 (Kuva 60) ja annetaan sille oma GameplayEffectAssetTag (Kuva 61).

![U59](https://user-images.githubusercontent.com/55107172/148224415-de6f6f80-fac5-466a-a207-084f99279a19.PNG)
Kuva 60. GE_HealthRegenCost

![U60](https://user-images.githubusercontent.com/55107172/148224438-9cdb0f74-ccf5-426a-a5a0-e0131b61ae5e.PNG)
Kuva 61. GE_HealthRegenCost

10. GE_HealthRegenCD-luokassa lisätään Duration-efekti jonka arvoksi voi määritellä haluamansa ajan sekunteina. Kykyä ei pysty käyttämään uudestaan ennen kuin tämä aika on kulunut (Kuva 62). HealthRegenCD-luokalle annetaan myös oma tunnisteensa ja tunniste myös laitetaan GrantedTag-tunnisteisiin lisättäväksi. GrantedTag-tunnisteet annetaan Actor-luokalle, jolle efekti annetaan. Eli pelihahmo saa tässä tapauksessa Skill.HealthRegen.CD-tunnisteen kahdeksaksi sekunniksi (Kuva 63).

![U61](https://user-images.githubusercontent.com/55107172/148225109-13e6eee8-d78e-40a7-b675-88117bfa0df6.PNG)
Kuva 62. GE_HealthRegenCD

![U62](https://user-images.githubusercontent.com/55107172/148225077-3caa20b9-77a0-45e0-8576-460a83d78de0.PNG)
Kuva 63. GE_healthRegenCD

11. Tämä on toimintatapa, joka koskee lähes kaikkia kykyjä, jotka tarvitsevat maksun että ne voivat käynnistyä ja "Cooldown"-toiminnon. Viimeiseksi täytyy vielä ottaa Cost-efekti ja CD-efekti käyttöön kyky-luokassa. GA_HealthRegen-luokassa on valmiiksi luodut kohdat "Cost" ja "Cooldown", jonne määritellään luodut efekti-luokat (Kuva 64).

![U63](https://user-images.githubusercontent.com/55107172/148226488-dc4d25b4-d0f8-438d-b91b-2d904d5a73d0.PNG)
Kuva 64. GA_HealthRegen

Nyt kyky maksaa valitun määrän Mana-attribuuttia ja sitä ei voi käyttää peräkkäin. Jos kyky ei toimi halutusti, kannattaa lukea dokumentaatiosta kohta "Debug".

12. Kykyyn voi halutessaan luoda vielä visuaalisen-efektin. Visuaaliset asiat hoidetaan yleensä GameplayCue-luokilla. CUE-luokka replikoituu automaattisesti kaikille pelaajille eikä niiden replikointi ole niin raskasta serverille. Optimaalisessa moninpelissä kaikki kykyjen toiminnot pitäisi tapahtua vain serverillä, ja mitä pelaajille näkyy on vain visuaalinen esitys siitä. Visuaalinen esitys yleensä on CUE-luokassa tehty partikkeli ja ääni. GameplayCueNotify_Static on luokka jota HealthRegen-kyky käyttää.

13. CUE-luokassa on valmiita funktiota jotka voi ylikirjoittaa. HealthRegen-kyvyssä tarvitaan niistä vain OnExecute-funktiota. Kun CUE-luokka käynnistyy se luo partikkelin. Partikkeli jää elämään loputtomiin jos sitä ei ole määritetty loppumaan. Demossa partikkeli on määritetty syntymään vain kerran ParticleSystem-luokassa (Kuva 65).

![U65](https://user-images.githubusercontent.com/55107172/148232267-a9e07a66-1eab-4902-bb98-58533b9ea414.PNG)
Kuva 65. CUE_HealthRegen

14. ClassDefaults-valikossa pystyy lisäämään myös GameplayCue-luokalle tunnisteen. Kun GE_HealthRegen-efekti aktivoituu se aktivoi myös GameplayCue-luokan tunnisteen perusteella (Kuva 66).

![U64](https://user-images.githubusercontent.com/55107172/148232378-882b198d-11ad-4468-9209-90c73c23aeb3.PNG)
Kuva 66. CUE_HealthRegen

15. GE_HealthRegen-luokassa ClassDefaults-valikossa on kohta "Display", johon lisätään GameplayCueTag-tunniste (Kuva 67).

![U66](https://user-images.githubusercontent.com/55107172/148232944-8d912e9c-b992-46ca-b5ee-2eff1dcf5be7.PNG)
Kuva 67. GE_HealthRegen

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
