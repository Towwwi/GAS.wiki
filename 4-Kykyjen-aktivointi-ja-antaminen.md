Tässä osiossa käydään läpi miten luodaan yksinkertainen kyky ja miten se annetaan pelihahmon käyttöön. Tavoitteena on luoda kyky joka lentää ilmassa ja tekee vahinkoa osuttuaan. Kyvyllä on myös rauhoittumisaika (Cooldown)-efekti, tunniste, vahinko määrä ja visuaalinen toteutus.

### 4.1 Pelihahmon kykyjen aktivoiminen

Kyvyistä ja iskuista ei ole paljoa iloa, jos niitä ei pysty aktivoimaan. Demossa kyvyt tullaan aktivoimaan näppäimistön sekä hiiren painikkeilla.

1. Luodaan GameplayAbilityBase niminen C++-luokka, joka periytyy GameplayAbility-luokasta. Tähän luokkaan lisätään tarvittavia enumeraatioita, ominaisuuksia ja tunnisteita. C++-luokasta tehdään Blueprint, josta kaikki pelin kyvyt periytyvät.

2. Kaikilla Unreal Engine projekteilla on Header-tiedosto nimeltä ProjektinNimi.h. Header-tiedostoon luodaan enumeraatio-luokka. Kaikki kyvyt tullaan lisäämään Input-asetuksiin Unreal Enginessä ja siellä niille valitaan sopiva näppäin. Header-tiedostoon lisättyjen enumeraatioiden nimet täytyy olla samat kuin Unreal Enginen Input-asetuksissa (Kuva 47, 48). 

![45](https://user-images.githubusercontent.com/55107172/146435077-d70fb21b-2c2b-4c38-9a17-9e5bb2a4b0d1.PNG)
Kuva 47. ProjektinNimi.h // Enumeraatio-luokka

![46](https://user-images.githubusercontent.com/55107172/146435086-cc3063b0-458b-4089-88a8-948042dfbd0b.PNG)
Kuva 48. Unreal enginessä lisätyt Input-asetukset.

Confirm ja Cancel-enumeraatiot ovat kykyjä varten, missä esimerkiksi täytyy valita iskun tippumispaikka tai peruuttaa sen valitsemisen. None-enumeraatio on kyvyille joita pelaajan ei tarvitse käynnistää näppäimellä.

3. Jokaiselle abilitylle tulee olemaan oma näppäimensä joten se pitää saada helposti määriteltyä, tämä tapahtuu GameplayAbilityBase-luokassa. AbilityBase-luokka tarvitsee konstruktorin sekä kaksi enumeraatiota, joidenka arvon voi valita Unreal Enginessä. !!!! SELITÄ TÄHÄN MITÄ ENUMERAATIOT TEKEE !!!!!!!!!!!!. Luokkaan kannattaa myös lisätä boolean-attribuutti joka määrittelee, pitääkö kyvyn aktivoitua heti kun pelihahmo saa sen käyttöönsä(Kuva 49).

![47](https://user-images.githubusercontent.com/55107172/146437760-b29f78db-4ef3-434c-91a5-ffb17e11a8a3.PNG)
Kuva 49. GameplayAbilityBase.h

4. Konstruktorin sisällä voi määritelle tunnisteita jotka ovat jokaiselle kyvyille vakioita. Jos pelihahmo on kuollut tai taintunut, se voisi saada kuvanmukaiset tunnisteet (Kuva 50). Konstruktorissa määritellään myös kyvyn ilmentymäkäytäntö.

![49](https://user-images.githubusercontent.com/55107172/146438359-928171e3-2ca7-4621-82e5-688337459c89.PNG)
Kuva 50. GameplayAbilityBase.cpp

5. HeroCharacter-luokkaan lisätään vielä funktio joka kytkee pelihahmolle ASC:n syötteet päälle. Tätä funktiota kutsutaan HeroCharacter-luokan OnPosessed-funktiossa sekä varmistamiseksi myös OnRep-funktiossa.

```c++
void BindASCInput();
```

```c++

void AHeroCharacter::BindASCInput()
{
if (!bASCInputBound && AbilitySystemComponent.IsValid() && IsValid(InputComponent))
{
	AbilitySystemComponent->BindAbilityActivationToInputComponent(InputComponent, FGameplayAbilityInputBinds(FString("ConfirmTarget"),
	FString("CancelTarget"), FString("EAbilityInputID"), static_cast<int32>(EAbilityInputID::Confirm), static_cast<int32>(EAbilityInputID::Cancel)));

        bASCInputBound = true;
}
}

```

### 4.2 Kykyjen antaminen hahmolle

Jotta pelihahmo pystyy käyttämään kykyjä, pitää kyvyt ensiksi antaa hahmolle. Olipa kyseessä pelaajan hahmo tai tekoälyhahmo, ne eivät pysty kykyjä käynnistämään ilman että ne omistavat kyvyn. Koska tekoäly sekä pelaajan hahmot tarvitsevat kummatkin kykyjä, CharacterBase-luokassa täytyy olla funktio jolla kyky annetaan.

1. Ensiksi lisätään ASCBase-luokkaan kaksi boolean-muuttujaa. Muuttujilla tarkistetaan onko hahmo saanut jo syntyessä annettavat kyvyt sekä mahdolliset syntyessä tapahtuvat efektit.

```c++
	bool CharacterAbilitiesGiven = false;
	bool StartupEffectsApplied = false;
```

2. Luodaan CharacterBase-luokkaan taulukko joka sisältää GameplayAbilityBase-luokan kykyjä.

```c++
UPROPERTY(BlueprintReadOnly, EditAnywhere, Category = "Abilities")
TArray<TSubclassOf<class UGameplayAbilityBase>> CharacterAbilities;
```
3. Tässä vaiheessa voidaan myös määrittää kyvyille taso. Tällä hetkellä määritän sen arvoksi aina yksi.

```c++
UFUNCTION(BlueprintCallable, Category = "Abilities")
virtual int32 GetAbilityLevel(EAbilityInputID AbilityID) const;
```

```c++
int32 ACharacterBase::GetAbilityLevel(EAbilityInputID AbilityID) const
{
	return 1;
}
```

4. Luodaan funktio joka käy läpi luodun CharacterAbilities-taulukon ja antaa kyvyn hahmon ASC:lle.

```c++
UPROPERTY(BlueprintReadOnly, EditAnywhere, Category = "Abilities")
TArray<TSubclassOf<class UGameplayAbilityBase>> CharacterAbilities;
```
```c++
virtual void AddCharacterAbilities();
```

```c++
// Grant abilities on server
void ACharacterBase::AddCharacterAbilities()
{

	if (GetLocalRole() != ROLE_Authority || !AbilitySystemComponent.IsValid() || AbilitySystemComponent->CharacterAbilitiesGiven)
	{
		return;
	}

	for (TSubclassOf<UGameplayAbilityBase>& StartupAbility : CharacterAbilities)
	{
		AbilitySystemComponent->GiveAbility(
		FGameplayAbilitySpec(StartupAbility, GetAbilityLevel(StartupAbility.GetDefaultObject()->AbilityID), static_cast<int32>(StartupAbility.GetDefaultObject()-			>AbilityInputID), this));
	}

	AbilitySystemComponent->CharacterAbilitiesGiven = true;
}

```
5. Nyt HeroCharacter-Blueprintissä pystyy määrittelemään, mitkä kyvyt hahmolle annetaan syntyessä (Kuva 51). Tällä hetkellä ei kuitenkaan vielä ole luotu kykyä, minkä hahmo pystyisi aktivoimaan.

![50](https://user-images.githubusercontent.com/55107172/146950827-27043110-9c36-4648-997c-e4294dc79711.PNG)
Kuva 51. BP_HeroCharacter // Kykyjen lisääminen hahmolle Blueprintissä

6. HeroCharacter-luokan PosessedBy-funktiossa kutsutaan luotua AddCharacterAbilities-funktiota (Kuva 52).

![52](https://user-images.githubusercontent.com/55107172/147260740-ec0fc574-2064-4c59-953f-2b8834435c3f.PNG)
Kuva 52. HeroCharacter.cpp // AddCharacterAbilities


### 4.3 Ensimmäinen kyky