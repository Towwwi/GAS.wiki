Tässä osiossa luodaan ensimmäinen kyky ja tarkastellaan sen toimintaperiaatteita sekä mitä kyky pitää sisällään. Tavoitteena on luoda pelihahmolle kyky joka aktivoituu valitun näppäimen painamisesta.

## 5.1 Ensimmäinen kyky

GameplayAbilityBase-luokasta kannattaa luoda Blueprint. Blueprinttiin lisätään ensimmäinen funktio jolla otetaan muistiin kyvyn omistaja (kuva 51).

![51](https://user-images.githubusercontent.com/55107172/147260728-580a1c6c-ee65-4509-be60-64d5eb494bca.PNG)

*Kuva 51. BP_GameplayAbilityBase // GameplayAbilityBase-Blueprinttiin voi lisätä omia funktioita, mitä tarvitaan useammassa kyvyssä.*

Tällä hetkellä GameplayAbilityBase-luokka on riittävä käytettäväksi ja nyt täytyy luoda luokka kyvylle, joka periytyy GameplayAbilityBase-luokasta. 
Ensimmäinen kyky on nimeltään HealthRegen. Kyky lisää käyttäjälleen valitunmäärän elämäpisteitä, tekee animaation ja luo halutun partikkeli-efektin visualisoimaan kykyä.
Kyky koostuu viidestä luokasta, GameplayAblityBase-luokka, kolme GameplayEffect-luokkaa sekä GameplayCue-luokka. Luokat kannattaa selkeyden vuoksi nimetä kuvaavaksi. Itse nimeän GameplayAbility-luokat näin: GA_KyvynNimi. GameplayEffect-luokat ja GameplayCue-luokat nimetään samaa periaatetta käyttäen: GE_EfektinNimi, GE_EfektinNimiCost, CUE_HealthRegen.

> - GA = GameplayAbility

> - GE = GameplayEffect

> - CUE = GameplayCue

1. Aluksi luodaan kyky-luokka (GA_HealthRegen) ja kyvylle efekti-luokka (GE_HealthRegen).

2. Kyvyissä on aina kaksi valmista Event-funktiota käytettävänä. ActivateAbility-funktioon määritellään mitä tapahtuu kun kyky aktivoidaan ja OnEndAbility-funktiossa voi määritellä mitä tapahtuu kun kyky lähtee pois käytöstä tai loppuu. Kyvyn alussa voi kutsua äsken luotua GetPlayerCharacter-funktiota ja tarkistaa CommitAbility-funktiolla voiko kykyä käynnistää, jos ei niin kyky on lopetettava (kuva 52). Tässä kyvyssä voi kuitenkin GetPlayerCharacter-funktion jättää kutsumatta.

![U54](https://user-images.githubusercontent.com/55107172/148220537-a237a638-c219-413c-bf4b-62f176a56193.PNG)

*Kuva 52. GA_HealthRegen*

3. Seuraavaksi määritellään minkä animaation kyvyn käyttäjä toteuttaa. PlayMontageAndWait-funktiolla toteutetaan animaation käynnistys ja siinnä myös määrittellään mitä sen jälkeen tapahtuu. Kykyjen käyttämisessä on tärkeä tietää milloin kyky lopetetaan ja millon sitä ei saa vielä lopettaa. Kyky ei saa jäädä missään tapauksessa elämään, vaan sen on aina sammuttava jos sitä haluaa käyttää uusiksi. Suurimmissa osissa tämä tarkoittaa että kaikki PlayMontageAndWait-funktion OnTapahtuma-funktiot päätetään EndAbility-funktioon (kuva 53). Tässä vaiheessa kannattaa luoda AnimationMontage-luokka jonka voi väliaikaisesti laittaa käyttöön kyvyille. Jos animaatiota ei ole asetettu ei myöskään voi määritellä sen OnTapahtuma-funktioita.

![U55](https://user-images.githubusercontent.com/55107172/148221054-f69e35c6-5ce0-4cff-945e-9c0da0affbf2.PNG)

*Kuva 53. GA_HeathRegen*

4. Kyvyn omistajalle lisätään efekti, joka lisää omistajan elämäpisteitä ja sitten kyky lopetetaan. Jos haluaa nähdä elämäpistemäärän muuttuvan, voi tehdä kuvan mukaisen PrintString-funktion (kuva 54). ApplyGameplayEffectToOwner-funktioon määritellään GameplayEffect-luokka, joka on luotu GE_HealthRegen luokka.
 
![U56](https://user-images.githubusercontent.com/55107172/148222130-a3cb6890-f3d8-4c53-aeee-ceb8f55bbaf8.PNG)

*Kuva 54. GA_HealthRegen*

5. ClassDefaults-valikossa valitaan myös kyvylle sopiva kyky-ID ja Input-ID, sekä lisätään kykyä kuvaava AbilityTag-tunniste (kuva 55).

![U57](https://user-images.githubusercontent.com/55107172/148222384-950e5dbc-18ca-40a3-9d9b-d13bf3081a3f.PNG)

*Kuva 55. GA_HealthRegen*

6. GE_HealthRegen-luokassa määritetään mitä attribuuttia halutaan muokata ja miten. Tässä kyvyssä lisätään Health-attribuuttiin kaksikymmentä (kuva 56).

![U58](https://user-images.githubusercontent.com/55107172/148222939-7956dd8b-569d-496c-a22f-3d687c91b810.PNG)
*Kuva 56. GE_HealthRegen*

7. GameplayEffectAssetTag kohtaan "Added" voi lisätä efektiä kuvaavan tunnisteen (kuva 57).

![ylim1](https://user-images.githubusercontent.com/55107172/148233040-ffa3245a-5f97-46a5-b0f4-7af0e669f32c.PNG)

*Kuva 57. GE_HealthRegen*

8. Luodaan kaksi uutta GameplayEffect-luokkaa, GE_HealthRegenCost ja GE_HealthRegenCD(Cooldown). Cost-luokassa määritetään paljonko pelaajan manaa kyky maksaa ja CD-luokassa määritellään miten usein kyvyn voi käynnistää tietyssä ajassa.

9. GE_HealthRegenCost-luokassa lisätään Mana-attribuuttiin -20 (kuva 58) ja annetaan sille oma GameplayEffectAssetTag (kuva 59).

![U59](https://user-images.githubusercontent.com/55107172/148224415-de6f6f80-fac5-466a-a207-084f99279a19.PNG)

*Kuva 58. GE_HealthRegenCost*

![U60](https://user-images.githubusercontent.com/55107172/148224438-9cdb0f74-ccf5-426a-a5a0-e0131b61ae5e.PNG)

*Kuva 59. GE_HealthRegenCost*

10. GE_HealthRegenCD-luokassa lisätään Duration-efekti jonka arvoksi voi määritellä haluamansa ajan sekunteina. Kykyä ei pysty käyttämään uudestaan ennen kuin tämä aika on kulunut (kuva 60). HealthRegenCD-luokalle annetaan myös oma tunnisteensa ja tunniste myös laitetaan GrantedTag-tunnisteisiin lisättäväksi. GrantedTag-tunnisteet annetaan Actor-luokalle, jolle efekti annetaan. Eli pelihahmo saa tässä tapauksessa Skill.HealthRegen.CD-tunnisteen kahdeksaksi sekunniksi (kuva 61).

![U61](https://user-images.githubusercontent.com/55107172/148225109-13e6eee8-d78e-40a7-b675-88117bfa0df6.PNG)

*Kuva 60. GE_HealthRegenCD*

![U62](https://user-images.githubusercontent.com/55107172/148225077-3caa20b9-77a0-45e0-8576-460a83d78de0.PNG)

*Kuva 61. GE_healthRegenCD*

11. Tämä on toimintatapa, joka koskee lähes kaikkia kykyjä, jotka tarvitsevat maksun että ne voivat käynnistyä ja "Cooldown"-toiminnon. Viimeiseksi täytyy vielä ottaa Cost-efekti ja CD-efekti käyttöön kyky-luokassa. GA_HealthRegen-luokassa on valmiiksi luodut kohdat "Cost" ja "Cooldown", jonne määritellään luodut efekti-luokat (kuva 62).

![U63](https://user-images.githubusercontent.com/55107172/148226488-dc4d25b4-d0f8-438d-b91b-2d904d5a73d0.PNG)

*Kuva 62. GA_HealthRegen*

Nyt kyky maksaa valitun määrän Mana-attribuuttia ja sitä ei voi käyttää peräkkäin. Jos kyky ei toimi halutusti, kannattaa lukea dokumentaatiosta kohta [Debuggaus](https://github.com/Towwwi/GAS/wiki/8-Debuggaus)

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

## 5.2 Vaativampi kyky

Seuraava kyky on nimeltään tulipallo(GA_Fireball). Kyky periytyy GameplayAbilityBase-luokasta ja sen elinkaari on tämä:

- Tarkistetaan kyvyn omistaja.
- Tarkistetaan että kyky voi käynnistyä.
- Käynnistetään valittu animaatio.
- Luodaan tulipallolle projektiili.
- Tarkastetaan mihin projektiili osuu ja hävitetään se.

Tällä hetkellä projektiili ei kuitenkaan vielä tuota vahinkoa.

1. Otetaan kyvyn omistaja muistiin ja tarkistetaan pystyykö kykyä aktivoimaan (Kuva 68).

![53](https://user-images.githubusercontent.com/55107172/147578006-6401a886-7273-4e72-85a0-76947365f4c8.PNG)
Kuva 68. GA_Fireball

2. Toistetaan animaatio ja määritellään kyky loppumaan On-tapahtumissa (Kuva 69).

3. Tässä kyvyssä synnytetään projektiili, joka on erillinen luokkansa. Projektiili luodaan SpawnActorFromClass-funktiolla. Funktiossa määritellään luotava luokka, miten päin se syntyy maailmaan, törmäys-asetuksia sekä omistaja ja Instigator-luokka. Projektiili luodaan kohdassa neljä, joten Class-funktion voi vielä jättää tyhjäksi. Omistaja ja Instigator-luokka on GetPlayerCharacter-funktiolla saatu HeroCharacter-luokka. HeroCharacter-luokasta voi myös ottaa GetActorTransform-funktiolla arvon projektiilin SpawnTransform-muuttujaan (Kuva 69).

![54](https://user-images.githubusercontent.com/55107172/147578028-d36d6210-e65a-4428-a4ac-ef7f9afdc99a.PNG)
Kuva 69. GA_Fireball // Toistetaan animaatio ja synnytetään projektiili.

4. Nyt on hyvä aika luoda alustava projektiili-Blueprint. Tarkoituksena projektiililla on lentää määritelty matka ja tarkastaa mihin se osuu. Osuttuaan se lähettää tapahtuman EvenTag-muodossa projektiilin Instigator-luokalle, eli tässä tapauksessa HeroCharacter-luokalle. Luodaan siis uusi Actor-Blueprint, esimerkiksi PROJ_Fireball (PROJ=projectile). Myöhemmin luodaan vielä ProjectileBase-Blueprint, josta kaikki projektiilit periytyvät. Projektiilille luodaan Sphere-muoto, Box/SphereCollision-törmäysmuoto ja ProjectileMovement-komponentti (Kuva 70). 
Projektiili-luokka on nyt olemassa, joten sen pystyy laittamaan nyt kohdassa viisi määriteltyyn funktioon synnytettäväksi luokaksi GA_Fireball-luokan sisällä.

![59](https://user-images.githubusercontent.com/55107172/147578239-0f09d576-95b6-4b65-8dce-41087a87bde9.PNG)
Kuva 70. PROJ_Fireball

5. Määritellään BeginPlay-tapahtumassa miten pitkään projektiili kuuluu lentää ilmassa, ennen kuin se katoaa (Kuva 71).

![60](https://user-images.githubusercontent.com/55107172/147578260-66106176-80b6-4734-b88a-93cf839927f6.PNG)
Kuva 71. PROJ_Fireball // Projektiilin lentomatka määrittely

6. Tarkistetaan mihin Collision-komponentti osuu OverLap-funktiolla. Nyt haluan että projektiili reagoi vain luomaani BP_TestEnemyCharacter-Blueprinttiin, joka on vain HeroCharacter-aliluokka erivärisenä. Jatkossa luodaan EnemyCharacterBase-luokka josta kaikki viholliset periytyvät ja osumaa voi tarkastella niihin. Kannattaa myös huomioida että ensimmäisenä Collision-komponentti luultavasti osuu projektiilin luojaan ja pitääkö sen tuhoutua jos se osuu vaikka seinään. Tällä hetkellä riittää kuitenkin että se reagoi vain yhteen haluttuun kohteeseen (Kuva 72).

![61](https://user-images.githubusercontent.com/55107172/147580266-b6e1e234-c8c9-42e3-89c1-6ebe4bd058f5.PNG)
Kuva 72.  PROJ_Fireball

7. Jos projektiili osuu oikeaan kohteeseen siitä kannattaa ottaa ylös tietoa jota voi hyödyntää. Tähän tarvitaan osutun kohteen ASC, jonka saa helposti GetAbilitySystemComponent-funktiolla. Kun ASC on muistissa, siitä voi luoda GameplayEventData-rakenteen. Rakenteeseen kannattaa tässä tapauksessa lisätä Target-viittaus, joka on osuttu Actor-luokka ja valinnaiseksi objektiksi voi laittaa sen ASC:n.
Nyt kyvyn Instigator-luokalle on ilmoitettava että kyky on osunut kohteeseen. Tämä tehdään SendGameplayEventToActor-funktiolla johon luodaan uusi Event-tunniste. Tunniste kannattaa olla tapahtumaa kuvaava ja sen tyyli on sama kuin kaikissa GAS:n tunnisteissa, esimerkiksi Projectile.DamageActivation. Funktioon liitetään myös Payload-rakenteeseen äsken luotu GameplayEventData-rakenne sekä Actor-määrittelyyn GetInstigator-funktiolla projektiilin Instigator-luokka. Viimeisenä tuhotaan projektiili DestroyActor-funktiolla (Kuva 73).

![62](https://user-images.githubusercontent.com/55107172/147582889-6eb92f39-f812-438b-bc8c-9ca8b7a85a86.PNG)
Kuva 73. PROJ_Fireball

10. Viimeseinä kyvyn sisällä pitää ottaa vastaan kohdassa yhdeksän luotu Projectile.DamageActivation-tapahtumatunniste. Kun projektiili on synnytetty kyvyn sisällä, pitää kyvyn odottaa tapahtumaa ja määrittää mitä sitten tapahtuu. Tämä onnistuu WaitGameplayEvent-funktiolla. Funktiossa valitaan mitä tapahtumaa odotetaan ja se määritetään tunnisteella. Tunniste on projektiili-luokassa lähetetty Projectile.DamageAction-tunniste. Seuraavaksi määritellään mitä tapahtuu kun tunniste on saatu ja tällä hetkellä riittää että tiedämme että kyky on saanut Event-tunnisteen onnistuneesti. Viimeiseki lopetetaan ability EndAbility-funktiolla (Kuva 74).

![57](https://user-images.githubusercontent.com/55107172/147583522-0548a539-a22f-445f-85b1-42d4c4785613.PNG)
Kuva 74. GA_Fireball

Kyky nyt on toiminnassa ja se toimii halutulla tavalla. Tällä hetkellä se ei kuitenkaan ole kovin näyttävä eikä se tuota vielä vahinkoa. Kyky toimii myös moninpelissä, mutta se ei ole sille optimaalinen. Moninpelissä olisi suositeltavaa että vain serveri luo projektiilin ja kukaan muu ei sitä näe. Muille näkyisi vain visuaalinen esitys joka kuvaa projektiilia mutta ei sisällä mitään peliin vaikuttavia toimintoja. Jos kyky ei kuitenkaan toimi halutulla tavalla, kannattaa katsoa dokumentaatiosta kohta Debug.

![63](https://user-images.githubusercontent.com/55107172/147585316-c4b1e933-0edc-4a0b-8f3a-cbcb58739f55.PNG)
Kuva 75. Luodun GameplayAbility-luokan idea.

![64](https://user-images.githubusercontent.com/55107172/147585322-7f0965e9-5d24-401b-a80b-99b4ae68b5fb.PNG)
Kuva 76. Luodun Projectile-luokan idea.

## 5.3 Vahingon tuottaminen

Vahingon tuottamiseen GAS:lla käytetään yleensä luokkaa, jossa määritellään miten attribuutit toimivat keskenään ja vaikuttavat vahingon tuottamiseen. Logiikka tähän tehdään GameplayEffectExecution-luokassa. Luokassa haetaan vahingon aiheuttajan sekä vahingon vastaanottajan ASC:t, tarkastetaan niiden tunnisteet ja attribuutit sekä laskelmoidaan miten ne vaikuutaa muokkaamattomaan Damage-attribuuttiin. Tämän jälkeen tieto lähetetään vastaanottajan ASC:lle.

1. Aluksi luodaan GameplayEffectExecution-C++ luokka ja sille konstruktori ja ylikirjoitetaan Execute-funktio.
```c++
	// Constructor and overrides
	UDefaultDamageExecutionCalc();
	virtual void Execute_Implementation(const FGameplayEffectCustomExecutionParameters& ExecutionParams, OUT FGameplayEffectCustomExecutionOutput& 
        OutExecutionOutput) const override;
```

2. Cpp-tiedostossa luodaan rakenne jossa määrittellään mitä attribuutteja vahingon laskemisessa otetaan huomioon. Huomioon otetaan ainakin muokkaamaton Damage-attribuutti, Suojaus/Panssari-attribuutti ja attribuutti joka mahdollistaa vahingon tehostamisen.
```c++

struct DefaultDamageStatics
{
	DECLARE_ATTRIBUTE_CAPTUREDEF(DefensePower);
	DECLARE_ATTRIBUTE_CAPTUREDEF(AttackPower);
	DECLARE_ATTRIBUTE_CAPTUREDEF(Damage);

	DefaultDamageStatics()
	{
		// Capture the Target's DefensePower attribute. Do not snapshot it, because we want to use the health value at the moment we apply the 
                execution.
		DEFINE_ATTRIBUTE_CAPTUREDEF(UAttributeSetBase, DefensePower, Target, false);

		// Capture the Source's AttackPower. We do want to snapshot this at the moment we create the GameplayEffectSpec that will execute the 
                damage.
		// (imagine we fire a projectile: we create the GE Spec when the projectile is fired. When it hits the target, we want to use the 
                AttackPower at the moment
		// the projectile was launched, not when it hits).
		DEFINE_ATTRIBUTE_CAPTUREDEF(UAttributeSetBase, AttackPower, Source, true);

		// Also capture the source's raw Damage, which is normally passed in directly via the execution
		DEFINE_ATTRIBUTE_CAPTUREDEF(UAttributeSetBase, Damage, Source, true);
	}

        static const DefaultDamageStatics& DamageStatics()
        {
	static DefaultDamageStatics DStatics;
	return DStatics;
        }


};

```
3. Konstruktorissa lisätään attribuutit taulukkoon joka on valmiiksi luotu DefaultDamageExecutionCalc-luokkaan.
```c++

UDefaultDamageExecutionCalc::UDefaultDamageExecutionCalc()
{
	RelevantAttributesToCapture.Add(DamageStatics().AttackPowerDef);
	RelevantAttributesToCapture.Add(DamageStatics().DefensePowerDef);
	RelevantAttributesToCapture.Add(DamageStatics().DamageDef);
}


```

4. Execute-funktiototeutuksessa haetaan tarvittavat komponentit kohteelle sekä aiheuttajalle, joita hyödynnetään vahingon lähettämiseen.
```c++

	UAbilitySystemComponent* TargetAbilitySystemComponent = ExecutionParams.GetTargetAbilitySystemComponent();
	UAbilitySystemComponent* SourceAbilitySystemComponent = ExecutionParams.GetSourceAbilitySystemComponent();

	AActor* SourceActor = SourceAbilitySystemComponent ? SourceAbilitySystemComponent->GetAvatarActor() : nullptr;
	AActor* TargetActor = TargetAbilitySystemComponent ? TargetAbilitySystemComponent->GetAvatarActor() : nullptr;

	const FGameplayEffectSpec& Spec = ExecutionParams.GetOwningSpec();

	// Gather the tags from the source and target as that can affect which buffs should be used
	const FGameplayTagContainer* SourceTags = Spec.CapturedSourceTags.GetAggregatedTags();
	const FGameplayTagContainer* TargetTags = Spec.CapturedTargetTags.GetAggregatedTags();

	FAggregatorEvaluateParameters EvaluationParameters;
	EvaluationParameters.SourceTags = SourceTags;
	EvaluationParameters.TargetTags = TargetTags;

```
5. Execute-funktiototeutuksessa myös määritellään miten vahinko laskelmoidaan. Vahingolla on toteutuksessa kaksi float-attribuuttia, UnmitigatedDamage ja MitigatedDamage. UnmitigatedDamage on vahinkoa johon kilvet tai muut suojaukset ei vaikuta ja MitigatedDamage laskelmoidaan halutulla tavalla. Pelistä riippuen, kannattaa miettiä miten vahinkoa pystyy tuottamaan sekä lisätä vahingon laskutoimituksiin uusia arvoja ja attribuutteja.
 
```c++
	float Armor = 0.0f;
	ExecutionParams.AttemptCalculateCapturedAttributeMagnitude(DamageStatics().DefensePowerDef, EvaluationParameters, Armor);
	Armor = FMath::Max<float>(Armor, 0.0f);

	float Damage = 0.0f;
	// Capture optional damage value set on the damage GE as a CalculationModifier under the ExecutionCalculation
	ExecutionParams.AttemptCalculateCapturedAttributeMagnitude(DamageStatics().DamageDef, EvaluationParameters, Damage);
	// Add SetByCaller damage if it exists
	Damage += FMath::Max<float>(Spec.GetSetByCallerMagnitude(FGameplayTag::RequestGameplayTag(FName("Data.Damage")), false, -1.0f), 0.0f);

	float UnmitigatedDamage = Damage; // Can multiply any damage boosters here

	float MitigatedDamage = (UnmitigatedDamage) * (100 / (100 + Armor));

	if (MitigatedDamage > 0.f)
	{
		// Set the Target's damage meta attribute
		OutExecutionOutput.AddOutputModifier(FGameplayModifierEvaluatedData(DamageStatics().DamageProperty, EGameplayModOp::Additive, 
                MitigatedDamage));
	}

```
6. Vastaanottajan ASC:lle täytyy vielä kertoa että sen täytyy ottaa vahinkoa. ReceiveDamage-funktiota ei ole vielä olemassa, joten se tehdään ASCBase-luokkaan kohdassa seitsemän.

```c++
	// Broadcast damages to Target ASC
	UASCBase* TargetASC = Cast<UASCBase>(TargetAbilitySystemComponent);
	if (TargetASC)
	{
		UASCBase* SourceASC = Cast<UASCBase>(SourceAbilitySystemComponent);
		TargetASC->ReceiveDamage(SourceASC, UnmitigatedDamage, MitigatedDamage);
	}

```

7. ASC:n Header-tiedostossa lisätään aluksi luokan toteutuksen yläpuolelle parametrejä, julkinen ReceivedDamage-rakenne ja ReceiveDamage-funktio. CPP-tiedostossa tehdään ReceiveDamage-funktion toteutus, joka on hyvin yksinkertainen.

```c++
DECLARE_DYNAMIC_MULTICAST_DELEGATE_ThreeParams(FReceivedDamageDelegate, UASCBase*, SourceASC, float, UnmitigatedDamage, float, MitigatedDamage);
```

```c++
	FReceivedDamageDelegate ReceivedDamage;

	//Called from DamageExecution. Broadcasts on ReceivedDamage whenever this ASC receives damage.
	virtual void ReceiveDamage(UASCBase* SourceASC, float UnmitigatedDamage, float MitigatedDamage);
```

```c++
void UASCBase::ReceiveDamage(UASCBase* SourceASC, float UnmitigatedDamage, float MitigatedDamage)
{
		ReceivedDamage.Broadcast(SourceASC, UnmitigatedDamage, MitigatedDamage);
}

```
Nyt DamageEffectExecutionCalculation-luokka on valmis. 

1. Seuraavaksi määritellään mitä tapahtuu attribuuttien puolella. AttributeSetBase-luokassa on tyhjä PostGameplayEffectExecute-funktio. Funktiossa tehdään muutoksia attribuutteihin sen jälkeen kun niitä on muokattu efektillä. Päätarkoituksena on käsitelle vahinko, vastaanottajan reagoiminen kyvyn osuttua ja attribuutti arvojen rajaamiseen. Aluksi otetaan kuitenkin muistiin kyvyn aiheuttaja ja vastaanottaja.

```c++
	Super::PostGameplayEffectExecute(Data);
	//UE_LOG(LogClass, Log, TEXT("PostGameplayEffectExecute"));
	FGameplayEffectContextHandle Context = Data.EffectSpec.GetContext();
	UAbilitySystemComponent* Source = Context.GetOriginalInstigatorAbilitySystemComponent();
	const FGameplayTagContainer& SourceTags = *Data.EffectSpec.CapturedSourceTags.GetAggregatedTags();
	FGameplayTagContainer SpecAssetTags;
	Data.EffectSpec.GetAllAssetTags(SpecAssetTags);

	// Get the Target actor, which should be our owner
	AActor* TargetActor = nullptr;
	AController* TargetController = nullptr;
	ACharacterBase* TargetCharacter = nullptr;
	if (Data.Target.AbilityActorInfo.IsValid() && Data.Target.AbilityActorInfo->AvatarActor.IsValid())
	{
		TargetActor = Data.Target.AbilityActorInfo->AvatarActor.Get();
		TargetController = Data.Target.AbilityActorInfo->PlayerController.Get();
		TargetCharacter = Cast<ACharacterBase>(TargetActor);
		UE_LOG(LogClass, Log, TEXT("Target Actor %s"), *TargetActor->GetName());
	}

	// Get the Source actor
	AActor* SourceActor = nullptr;
	AController* SourceController = nullptr;
	ACharacterBase* SourceCharacter = nullptr;
	if (Source && Source->AbilityActorInfo.IsValid() && Source->AbilityActorInfo->AvatarActor.IsValid())
	{
		SourceActor = Source->AbilityActorInfo->AvatarActor.Get();
		SourceController = Source->AbilityActorInfo->PlayerController.Get();
		if (SourceController == nullptr && SourceActor != nullptr)
		{
			if (APawn* Pawn = Cast<APawn>(SourceActor))
			{
				SourceController = Pawn->GetController();
			}
		}

		// Use the controller to find the source pawn
		if (SourceController)
		{
			SourceCharacter = Cast<ACharacterBase>(SourceController->GetPawn());
		}
		else
		{
			SourceCharacter = Cast<ACharacterBase>(SourceActor);
		}

		// Set the causer actor based on context if it's set
		if (Context.GetEffectCauser())
		{
			SourceActor = Context.GetEffectCauser();
		}
	}
```
2.  Funktio seuraavaksi yrittää purkaa HitResult-rakenteen. HitResult-rakenne pitää sisällään tietoa mihin, miten ja milloin kyky on osunut. Funktio tarkistaa että vahinkoa ei voi tuottaa kuin haluttuun viholliseen ja käsitellään vahingon tuottaminen. Tässä funktiossa myös tarkistetaan että elämäpisteiden ja manan arvot eivät mene niiden maksimiarvojen ylitse ja määritellään FHitResult-rakenne jossa voi toistaa esimerkiksi kuolemisen animaatiot.

```c++
if (Data.EvaluatedData.Attribute == GetDamageAttribute())
	{
		// Try to extract a hit result
		FHitResult HitResult;
		if (Context.GetHitResult())
		{
			HitResult = *Context.GetHitResult();
		}

		// Store a local copy of the amount of damage done and clear the damage attribute
		const float LocalDamageDone = GetDamage();
		SetDamage(0.f);

		if (LocalDamageDone > 0.0f)
		{
			// If character was alive before damage is added, handle damage
			// This prevents damage being added to dead things and replaying death animations
			bool WasAlive = true;

			if (TargetCharacter)
			{
				WasAlive = TargetCharacter->IsAlive();
			}

			if (!TargetCharacter->IsAlive())
			{
				UE_LOG(LogTemp, Warning, TEXT("%s() %s is NOT alive when receiving damage"), TEXT(__FUNCTION__), *TargetCharacter->GetName());
			}

			// Apply the health change and then clamp it
			const float NewHealth = GetHealth() - LocalDamageDone;
			SetHealth(FMath::Clamp(NewHealth, 0.0f, GetMaxHealth()));

			if (TargetCharacter && WasAlive)
			{
				// Damage received LOG
				//UE_LOG(LogTemp, Log, TEXT("%s() %s Damage Received: %f"), TEXT(__FUNCTION__), *GetOwningActor()->GetName(), 
                                LocalDamageDone);

				// Play HitReact animation and sound with a multicast RPC.
				const FHitResult* Hit = Data.EffectSpec.GetContext().GetHitResult();

	
			}
		}
	}

	// Damage
	else if (Data.EvaluatedData.Attribute == GetHealthAttribute())
	{
		// Handle other health changes.
		// Health loss should go through Damage.
		SetHealth(FMath::Clamp(GetHealth(), 0.0f, GetMaxHealth()));
	} // Health

	else if (Data.EvaluatedData.Attribute == GetManaAttribute())
	{
		// Handle mana changes.
		SetMana(FMath::Clamp(GetMana(), 0.0f, GetMaxMana()));
	} // Mana
```

3. Kyvylle voi luoda nyt vaikka erillisen vahinko-efektin. Kyky on välitön ja siinnä valitaan DamageExecution-luokka käyttöön. Samalla voi lisätä perus vahinkomäärän kyvylle (kuva 90). Kannattaa tarkistaa että DamageExecution-luokassa on valittu Damage-attribuutti. 

![dmg](https://user-images.githubusercontent.com/55107172/150536740-2d0da7a4-0d59-417b-9358-3d4b0d447c3d.PNG)
Kuva 90. GE_FireBallDmg

4. Viimeiseksi kyvyn Ability-luokassa pitää luoda vahingon aiheuttaminen kun WaitGameplayEvent-funktio on saanut DamageActivation-tunnisteen. WaitGameplayEvent-funktiossa on myös sisällä GameplayeventData joka pitää purkaa. Nyt kohteesta voi ottaa dataa muistiin ja se otetaan käyttöön ApplyGameplayEffectToTarget-funktiolla, samassa funktiossa myös määritellään vahinkoefekti-luokka ja efektin taso (kuva 92).

![dmgaplly2](https://user-images.githubusercontent.com/55107172/150540198-400747a1-af6c-47cb-b98f-7f287b383022.PNG)
Kuva 92. GA_Fireball

Kyky nyt tuottaa halutun määrän vahinkoa osuessaan. Kaikissa kyvyissä vahingon tuottaminen toimii samalla idealla.

```c++

```