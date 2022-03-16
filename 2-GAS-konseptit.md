

Tässä osiossa käydään läpi GAS:n yleisimmät konseptit. Kun GAS:ia käyttää, tulee nämä konseptit olemaan kokoajan toiminnassa mukana ja siksi on hyvä ymmärtää ennen ohjelmointia, mitä ne ovat ja mitä ne tekevät. Tavoitteena osiossa on saada ymmärrys käsiteltävistä konsepteista ja miten ne liittyvät GAS:n käyttöön. Osio on vain tietoperusta ja ohjelmoidessa kannattaa palata kertaamaan ja tarkistamaan tätä osioita, jos aiheet ja nimitykset tuntuvat epäselviltä.

## 2.1	Ability System Component
Ability System Component (ASC eli kykyjärjestelmäkomponentti) on “UActor-Component”, jonka kautta kaikki integraatiot GAS-järjestelmässä tapahtuvat. Tämä komponentti on perusta koko GAS:lle. Jokaisella ”Actor (toimijalla)”, joka haluaa käyttää kykyjä, hyödyntää attribuutteja ja niihin liittyviä efektejä, on oltava ASC. Ohjelmoijan kannattaa luoda ASC:sta aliluokka. (Tranek 2021, 4.1.)

Actor-luokkaan, johon on yhdistetty ASC, kutsutaan nimellä ASC:n ”OwnerActor (Omistaja-Actor)”. ASC:n fyysistä representaatio Actor-luokkaa kutsutaan nimellä ”AvatarActor (Avatar-Actor)”. Omistaja ja Avatar-Actor voivat viitata samaan luokkaan, mutta moninpelissa on suositeltavaa, että Omistaja-Actor on pelihahmon PlayerState-luokka ja Avatar-Actor on pelihahmon ”Character”-luokka. Tällä tavoin pystytään helposti hallitsemaan hahmossa olevia efektejä ja attribuutteja sen synnyttyä.
Olipa Omistaja-Actor ja Avatar-Actor erillinen tai sama luokka, pitää kummankin niiden periä C++-luokka ” IAbilitySystemInterface”. (Tranek 2021, 4.1.)

## 2.2 Gameplay Tags (Tunnisteet)
GAS:ia käyttäessä huomaa monessa tilanteessa välttävän Boolean-muuttujien käyttämistä.  Boolean-muuttujalla useasti tarkistetaan, mitä kohtaa koodista pitää toteuttaa, GAS:ia käyttäessä useat toteutettavat ominaisuudet tarkastetaan tunnisteilla. Tunnisteet ovat hierarkkisia nimilistoja ”FGameplayTags”. Tunnisteet ovat muodossa ”Vanhempi. Lapsi. Lapsenlapsi…” ja niillä on todella helppo luokitella ja kuvailla objektien tilaa. (Tranek 2021, 4.2.)

Seuraavassa kuvassa (kuva 2) on tunniste ”Element.Fire. Burning”. Tässä tapauksessa kyseinen tunniste voisi tulla pelaajalle, jos hahmo osuu palavaan esineeseen. Vanhempi on ”Elementti”, lapsi on ”Tuli” ja lapsenlapsi on ”Palaminen”. Jos hahmo osuu veteen, voisi se saada Tagin ”Elementti.Vesi. Sammuminen”. Jos tulelle ja vedelle ei tule olemaan muita ominaisuuksia kuin palaminen ja sammuminen, voisi tunnisteet olla myös vain ”Element.Fire” ja ”Element.Water”.

 ![Kuva5](https://user-images.githubusercontent.com/55107172/144235336-d6cdd82b-abb4-41f9-a6ab-5cef8b55d2a3.png)

*Kuva 2. Hahmolle tai asialle annetaan tällainen tunniste, kun se on tulessa.*

Kun tunniste annetaan objektille, se menee säilytettäväksi objektin ASC:hen. ASC perii C++-luokan ”IGameplayTagAssetInterface”, jolloin GAS:in funktiot pääsevät käsiksi objektin omistamiin tunnisteisiin. (Tranek 2021, 4.2.)


## 2.3	Attributes
Attribuutit ovat numeroarvoja, jotka viittaavat yleisimmissä roolipeleissä ainakin hahmojen elämäpisteisiin ja manapisteisiin. Jos pelissä on pelimekaniikkoihin liittyvä numeroarvo, esimerkiksi valuutta, kannattaa aina miettiä olisiko sekin hyvä toteuttaa GAS-attribuuttina. (Tranek 2021, 4.2.)

Minun demooni voisi tulla seuraavanlaisia attribuutteja:
-	Health (elämäpisteet).
-	Mana (käytettävä iskut kuluttavat tätä).
-	Erilaisia vahinkomääritteitä (physical, fire, chaos damage).
-	Hahmon taso (nousee kun päihittää vihollisia).

Päätapa muuttaa attribuuttien arvoja on aina GAS:n ”GameplayEffect”.  (Tranek 2021, 4.3.1.)

### 2.3.1	BaseValue ja CurrentValue
Attribuutit koostuvat kahdesta arvosta, ”BaseValue (perusarvo)” ja ”CurrentValue (nykyarvo)”. Perusarvo on alkuperäinen arvo attribuutille, joka sille on annettu, esimerkiksi elämäpisteen perusarvo voisi olla sata. Nykyarvo on alkuperäinen arvo, johon lisätään jonkin efektin seurauksena plus- tai miinusarvoinen luku. Jos perusarvo on elämäpisteissä sata, eikä pelihahmo ole vahingoittunut, on myös nykyarvo sata. Jos pelihahmo vahingoittuu, hahmo ottaa -25 vahinkoa viholliselta, jonka jälkeen perusarvo edelleen on sata, mutta nykyarvoon lisätään vahingon määrä ja nyt nykyarvo on 75, koska lisätty summa oli miinusmerkkinen. (Tranek 2021, 4.3.2.)

### 2.3.2	Attribute set
Attribuutit luodaan ”UAttributeSet”-luokkaan, eli attribuuttikokoelmaan. Ohjelmoijan kannattaa tehdä UAttributeSet-luokasta aliluokka (kuva 3). AttributeSet luodaan Omistaja-Actorin konstruktorissa ja se automaattisesti rekisteröityy sen ASC:hen. Tämä on tehtävä hyödyntäen C++-ohjelmointikieltä. (Tranek 2021, 4.4.1.)

![Kuva1](https://user-images.githubusercontent.com/55107172/144233815-6b11a395-39d6-49b5-9e72-511e780bac9f.png)

*Kuva 3. AttributeSet C++-luokasta kannattaa tehdä aliluokka.*

Pelissä kaikilla hahmoilla voi olla käytössä yksi yhteinen attribuuttikokoelma tai vaihtoehtoisesti esimerkkinä vihollisilla voi olla oma ja pelaajalla oma kokoelma. Muistin kannalta tällä ei ole suurta merkitystä, mutta useampi kokoelma voi selkeyttää toimintaa editorissa.
ASC:lla voi olla käytössä useampi attribuuttikokoelma ja ohjelmoija voi itse määrän päättää. Saman luokan kokoelmaa ei kuitenkaan kannata olla kuin yksi ASC:lla. Jos saman luokan kokoelmia on useampi, ASC valitsee niistä vain yhden käyttöön satunnaisesti. (Tranek 2021, 4.4.2)

## 2.4	Gameplay Effects
Olen aiemmissa osioissa puhunut efekteistä, joilla vaikutetaan attribuutteihin ja pelihahmon ominaisuuksiin. Viittasin niillä GAS:n konseptiin: ”Gameplay Effects (GE tai efekti)”. Efekti on "UGameplayEffect" niminen C++-luokka. Ohjelmoija tekee siitä usein aliluokan ja useita lapsiluokkia eri käyttötarkoituksia varten.

Efektejä käytetään attribuuttien ja GameplayTagien muuttamiseen, sekä ”GameplayCue” lisäämiseen ja käynnistämiseen. Esimerkkinä voisi olla tilanne, jossa vihollinen vahingoittaa pelaajaa. Vihollinen osuu pelaajaan ja efekti aiheuttaa vahinkoa pelaajan elämäpisteisiin, eli vähentää tietyn määrän pelaajan attribuutista ”CurrentHealth (Nykyiset elämäpisteet)”. Efektit muuttavat attribuutteja ”Modifiers (muunnin)” ja ”Executions (toteutuksien)” kautta. (Tranek 2021, 4.5.1.)

Efekteillä on kolme eri pituusmäärettä: ”Instant (välitön)”, ”Duration (kestoaika)” ja ”Infinite (loputon)” (kuva 4).

-	Välitöntä efektiä käytetään välittömiin attribuuttien muutoksiin. Esimerkkinä kyseisestä efektistä voisi olla hahmon vahingon ottaminen
-	Kestoaika efektiä voisi käyttää esimerkiksi kyvyissä tai juomissa, jotka nostavat hahmon voimia tai nopeutta väliaikaisesti.
-	Loputtomat efektit poistuvat vain viittaamalla hahmon ASC:hen ja poistamalla ne manuaalisesti. (Tranek 2021, 4.5.1.)

![Kuva2](https://user-images.githubusercontent.com/55107172/144234712-20afa191-a24b-4791-9d57-d5d7843c07ee.png)

*Kuva 4. Tässä on välitön efekti, jolla määritetään pelihahmon täydet elämäpisteet MaxHealth-attribuutin arvoksi kymmenentuhatta.*

### 2.4.1	Gameplay Efektin asettaminen
Efektejä pystyy asettamaan monella tapaa ja yleensä kaikkiin liittyy funktio ”ApplyGameplayEffectToSelf” tai ”ApplyGameplayEffectToTarget”. Tämä funktio ottaa parametrinä viittauksen ASC:hen ja lisää valitun efektin siihen (kuva 5). (Tranek, 2021, 4.5.2.)

![Kuva3](https://user-images.githubusercontent.com/55107172/144234848-65c36122-5a55-4b8d-8898-e6556d24c295.png)

*Kuva 5. Kuvassa on tilanne isku, jossa ammus on osunut kohteeseen, kohteesta on otettu dataa, data kertoo meille mihin osuimme ja nyt kohteeseen pystyy lisäämään halutun efektin.*

## 5.5	Gameplay Ability
Kohdassa ”4 Iskut ja kyvyt” käytiin läpi, millaisia kyvyt ja iskut voisi olla ja millaisia niiden ei välttämättä kannata olla. Tässä luvussa tarkastellaan tarkemmin, miten yksinkertainen kyky luodaan, miten kyky annetaan ja miten se aktivoidaan.

Kun ASC:lla on hallussa jokin kyky, sen peruselinkaari on tämä (kuva 6): 
 > - 1.	Pystyykö kykyä aktivoimaan? Aktivoijan pitää tietää, onko kyky valmis suoritettavaksi, ilman sen suorittamista. Esimerkkinä, kyvyn kuvake voidaan  > - ottaa pois käytöstä silloin kun se ei ole käytettävissä.
 > - 2.	Kutsutaan kyvyn aktivointi eventtiä ”ActivateAbility”, jonka ohjelmoija yli kirjoittaa.
 > - 2.1	Kyvyt käynnistävät AbilityTaskeja aktivoinnin aikana, jotka hoitavat suurimman osan kykyjen suorittamisesta. ”Tick” funktiota ei käytetä  > - kyvyissä niin kuin useimmissa Actoreissa ja komponenteissa. 
 > - 2.2	Onko resursseja aktivoida Ability? CommitAbility tarkastaa onko aktivoijalla esimerkiksi riittävästi manaa. 
 > - 3.	Aktivoidaan GameplayEvent/AnimationMontage tai Gameplay Effect (tai vaikka nämä kaikki).
 > - 4.	Lopeta kyky funktiolla (EndAbility). (Epic Games, 2004–2021.)

![Kuva6](https://user-images.githubusercontent.com/55107172/144236180-6bc90c01-571d-4e05-96d1-d0e6e9627887.png)

*Kuva 6. Tässä on yksinkertaisen kyvyn elinkaari, joka toistaa animaation ja asettaa efektin kyvyn aktivoijaan. Elinkaaren vaiheet ovat kommentoitu eri väreillä.*
