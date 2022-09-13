Tässä osiossa tuotetaan demo. Tavoitteena on saada luotua edellisessä osiossa kuvaama demo-projekti valmiiksi. Osiosta voi ottaa mallia omien toimintojen tekemiseen tai toteuttaa samanlainen projekti esimerkkejä seuraten.

## 7.1 Käyttöliittymä

Tässä osiossa toteutan yksinkertaisen käyttöliittymän. Käyttöliittymän idea on vain näyttää visuaalisesti, milloin kykyjä pystyy käyttämään ja milloin ei. Käyttöliittymästä näkee myös Mana-attribuutin sekä Health-attribuutin. Käyttöliittymä ei ole projektin idea, joten käyn sen läpi nopeasti ja koodi on täysin sama kuin Tranekin GAS-dokumentaatiossa, mutta kerron kaikkien funktioiden toiminnot selveyden vuoksi.

1. Ensiksi luodaan C++-luokka UserWidget. Luokkaan lisätään käyttöliittymässä käytettävien attribuuttejen Setter-funktiot max,- current ja prosentti-attribuuteille.

```c++

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetMaxHealth(float MaxHealth);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetCurrentHealth(float CurrentHealth);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetHealthPercentage(float HealthPercentage);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetHealthRegenRate(float HealthRegenRate);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetMaxMana(float MaxMana);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetCurrentMana(float CurrentMana);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetManaPercentage(float ManaPercentage);

```
2. Käyttöliittymä tarkastelee attribuuttien arvoja ASyncTask-funktiolla. Luodaan BlueprintAsyncActionBase C++-luokka ja sen funktiot ja paramentrit. Näitä funktiota ei yleensä tarvtise muokata ja on tehty Epic Gamesin mallilla.

```c++
DECLARE_DYNAMIC_MULTICAST_DELEGATE_ThreeParams(FOnAttributeChanged, FGameplayAttribute, Attribute, float, NewValue, float, OldValue);
```

```c++
public:

	UPROPERTY(BlueprintAssignable)
	FOnAttributeChanged OnAttributeChanged;

	// Listens for an attribute changing.
	UFUNCTION(BlueprintCallable, meta = (BlueprintInternalUseOnly = "true"))
	static UAsyncTaskAttributeChanged* ListenForAttributeChange(UAbilitySystemComponent* AbilitySystemComponent, FGameplayAttribute Attribute);

	// Listens for an attribute changing.
	// Version that takes in an array of Attributes. Check the Attribute output for which Attribute changed.
	UFUNCTION(BlueprintCallable, meta = (BlueprintInternalUseOnly = "true"))
	static UAsyncTaskAttributeChanged* ListenForAttributesChange(UAbilitySystemComponent* AbilitySystemComponent, TArray<FGameplayAttribute> Attributes);

	// You must call this function manually when you want the AsyncTask to end.
	// For UMG Widgets, you would call it in the Widget's Destruct event.
	UFUNCTION(BlueprintCallable)
	void EndTask();

protected:

	UPROPERTY()
	UAbilitySystemComponent* ASC;
	
	FGameplayAttribute AttributeToListenFor;
	TArray<FGameplayAttribute> AttributesToListenFor;

	void AttributeChanged(const FOnAttributeChangeData& Data);

```
```c++
UAsyncTaskAttributeChanged* UAsyncTaskAttributeChanged::ListenForAttributeChange(UAbilitySystemComponent* AbilitySystemComponent, FGameplayAttribute Attribute)
{
	UAsyncTaskAttributeChanged* WaitForAttributeChangedTask = NewObject<UAsyncTaskAttributeChanged>();
	WaitForAttributeChangedTask->ASC = AbilitySystemComponent;
	WaitForAttributeChangedTask->AttributeToListenFor = Attribute;

	if (!IsValid(AbilitySystemComponent) || !Attribute.IsValid())
	{
		WaitForAttributeChangedTask->RemoveFromRoot();
		return nullptr;
	}

	AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(Attribute).AddUObject(WaitForAttributeChangedTask, &UAsyncTaskAttributeChanged::AttributeChanged);

	return WaitForAttributeChangedTask;
}

UAsyncTaskAttributeChanged* UAsyncTaskAttributeChanged::ListenForAttributesChange(UAbilitySystemComponent* AbilitySystemComponent, TArray<FGameplayAttribute> Attributes)
{
	UAsyncTaskAttributeChanged* WaitForAttributeChangedTask = NewObject<UAsyncTaskAttributeChanged>();
	WaitForAttributeChangedTask->ASC = AbilitySystemComponent;
	WaitForAttributeChangedTask->AttributesToListenFor = Attributes;

	if (!IsValid(AbilitySystemComponent) || Attributes.Num() < 1)
	{
		WaitForAttributeChangedTask->RemoveFromRoot();
		return nullptr;
	}

	for (FGameplayAttribute Attribute : Attributes)
	{
		AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(Attribute).AddUObject(WaitForAttributeChangedTask, &UAsyncTaskAttributeChanged::AttributeChanged);
	}

	return WaitForAttributeChangedTask;
}

void UAsyncTaskAttributeChanged::EndTask()
{
	if (IsValid(ASC))
	{
		ASC->GetGameplayAttributeValueChangeDelegate(AttributeToListenFor).RemoveAll(this);

		for (FGameplayAttribute Attribute : AttributesToListenFor)
		{
			ASC->GetGameplayAttributeValueChangeDelegate(Attribute).RemoveAll(this);
		}
	}

	SetReadyToDestroy();
	MarkPendingKill();
}

void UAsyncTaskAttributeChanged::AttributeChanged(const FOnAttributeChangeData& Data)
{
	OnAttributeChanged.Broadcast(Data.Attribute, Data.NewValue, Data.OldValue);
}
```
ListenForAttributeChange-funktiot odottaa valittujen attribuuttien muuttumista ja käyttöliittymää päivitetään muutoksien mukaan. Funktioita on kaksi, toinen yhdelle attribuutille ja toinen attribuutti-taulukolle. EndTask-funktiota kutsutaan manuaalisesti käyttöliittymässä, ettei AsyncTask-funktio jää elämään ikuisesti.

3. Cooldown-efektin visualisoimiseksi luon myös UBlueprintAsyncActionBase C++-luokan ja annan sille tarvittavat parametrit ja funktiot. 

```c++
DECLARE_DYNAMIC_MULTICAST_DELEGATE_ThreeParams(FOnCooldownChanged, FGameplayTag, CooldownTag, float, TimeRemaining, float, Duration);
```


```c++
public:
	UPROPERTY(BlueprintAssignable)
	FOnCooldownChanged OnCooldownBegin;

	UPROPERTY(BlueprintAssignable)
	FOnCooldownChanged OnCooldownEnd;

	// Listens for changes (Begin and End) to cooldown GameplayEffects based on the cooldown tag.
	// UseServerCooldown determines if the Sever's cooldown is returned in addition to the local predicted cooldown.
	// If using ServerCooldown, TimeRemaining and Duration will return -1 to signal local predicted cooldown has begun.
	UFUNCTION(BlueprintCallable, meta = (BlueprintInternalUseOnly = "true"))
	static UAsyncTaskCooldownChanged* ListenForCooldownChange(UAbilitySystemComponent* AbilitySystemComponent, FGameplayTagContainer CooldownTags, bool UseServerCooldown);

	// You must call this function manually when you want the AsyncTask to end.
	// For UMG Widgets, you would call it in the Widget's Destruct event.
	UFUNCTION(BlueprintCallable)
	void EndTask();

protected:
	UPROPERTY()
	UAbilitySystemComponent* ASC;

	FGameplayTagContainer CooldownTags;

	bool UseServerCooldown;

	virtual void OnActiveGameplayEffectAddedCallback(UAbilitySystemComponent* Target, const FGameplayEffectSpec& SpecApplied, FActiveGameplayEffectHandle ActiveHandle);
	virtual void CooldownTagChanged(const FGameplayTag CooldownTag, int32 NewCount);

	bool GetCooldownRemainingForTag(FGameplayTagContainer CooldownTags, float& TimeRemaining, float& CooldownDuration);

```

```c++
UAsyncTaskCooldownChanged * UAsyncTaskCooldownChanged::ListenForCooldownChange(UAbilitySystemComponent * AbilitySystemComponent, FGameplayTagContainer InCooldownTags, bool InUseServerCooldown)
{
	UAsyncTaskCooldownChanged* ListenForCooldownChange = NewObject<UAsyncTaskCooldownChanged>();
	ListenForCooldownChange->ASC = AbilitySystemComponent;
	ListenForCooldownChange->CooldownTags = InCooldownTags;
	ListenForCooldownChange->UseServerCooldown = InUseServerCooldown;

	if (!IsValid(AbilitySystemComponent) || InCooldownTags.Num() < 1)
	{
		ListenForCooldownChange->EndTask();
		return nullptr;
	}

	AbilitySystemComponent->OnActiveGameplayEffectAddedDelegateToSelf.AddUObject(ListenForCooldownChange, &UAsyncTaskCooldownChanged::OnActiveGameplayEffectAddedCallback);

	TArray<FGameplayTag> CooldownTagArray;
	InCooldownTags.GetGameplayTagArray(CooldownTagArray);
	
	for (FGameplayTag CooldownTag : CooldownTagArray)
	{
		AbilitySystemComponent->RegisterGameplayTagEvent(CooldownTag, EGameplayTagEventType::NewOrRemoved).AddUObject(ListenForCooldownChange, &UAsyncTaskCooldownChanged::CooldownTagChanged);
	}

	return ListenForCooldownChange;
}

void UAsyncTaskCooldownChanged::EndTask()
{
	if (IsValid(ASC))
	{
		ASC->OnActiveGameplayEffectAddedDelegateToSelf.RemoveAll(this);

		TArray<FGameplayTag> CooldownTagArray;
		CooldownTags.GetGameplayTagArray(CooldownTagArray);

		for (FGameplayTag CooldownTag : CooldownTagArray)
		{
			ASC->RegisterGameplayTagEvent(CooldownTag, EGameplayTagEventType::NewOrRemoved).RemoveAll(this);
		}
	}

	SetReadyToDestroy();
	MarkPendingKill();
}

void UAsyncTaskCooldownChanged::OnActiveGameplayEffectAddedCallback(UAbilitySystemComponent * Target, const FGameplayEffectSpec & SpecApplied, FActiveGameplayEffectHandle ActiveHandle)
{
	FGameplayTagContainer AssetTags;
	SpecApplied.GetAllAssetTags(AssetTags);
	
	FGameplayTagContainer GrantedTags;
	SpecApplied.GetAllGrantedTags(GrantedTags);

	TArray<FGameplayTag> CooldownTagArray;
	CooldownTags.GetGameplayTagArray(CooldownTagArray);

	for (FGameplayTag CooldownTag : CooldownTagArray)
	{
		if (AssetTags.HasTagExact(CooldownTag) || GrantedTags.HasTagExact(CooldownTag))
		{
			float TimeRemaining = 0.0f;
			float Duration = 0.0f;
			// Expecting cooldown tag to always be first tag
			FGameplayTagContainer CooldownTagContainer(GrantedTags.GetByIndex(0));
			GetCooldownRemainingForTag(CooldownTagContainer, TimeRemaining, Duration);

			if (ASC->GetOwnerRole() == ROLE_Authority)
			{
				// Player is Server
				OnCooldownBegin.Broadcast(CooldownTag, TimeRemaining, Duration);
			}
			else if (!UseServerCooldown && SpecApplied.GetContext().GetAbilityInstance_NotReplicated())
			{
				// Client using predicted cooldown
				OnCooldownBegin.Broadcast(CooldownTag, TimeRemaining, Duration);
			}
			else if (UseServerCooldown && SpecApplied.GetContext().GetAbilityInstance_NotReplicated() == nullptr)
			{
				// Client using Server's cooldown. This is Server's corrective cooldown GE.
				OnCooldownBegin.Broadcast(CooldownTag, TimeRemaining, Duration);
			}
			else if (UseServerCooldown && SpecApplied.GetContext().GetAbilityInstance_NotReplicated())
			{
				// Client using Server's cooldown but this is predicted cooldown GE.
				// This can be useful to gray out abilities until Server's cooldown comes in.
				OnCooldownBegin.Broadcast(CooldownTag, -1.0f, -1.0f);
			}
		}
	}
}

void UAsyncTaskCooldownChanged::CooldownTagChanged(const FGameplayTag CooldownTag, int32 NewCount)
{
	if (NewCount == 0)
	{
		OnCooldownEnd.Broadcast(CooldownTag, -1.0f, -1.0f);
	}
}

bool UAsyncTaskCooldownChanged::GetCooldownRemainingForTag(FGameplayTagContainer InCooldownTags, float & TimeRemaining, float & CooldownDuration)
{
	if (IsValid(ASC) && InCooldownTags.Num() > 0)
	{
		TimeRemaining = 0.f;
		CooldownDuration = 0.f;

		FGameplayEffectQuery const Query = FGameplayEffectQuery::MakeQuery_MatchAnyOwningTags(InCooldownTags);
		TArray< TPair<float, float> > DurationAndTimeRemaining = ASC->GetActiveEffectsTimeRemainingAndDuration(Query);
		if (DurationAndTimeRemaining.Num() > 0)
		{
			int32 BestIdx = 0;
			float LongestTime = DurationAndTimeRemaining[0].Key;
			for (int32 Idx = 1; Idx < DurationAndTimeRemaining.Num(); ++Idx)
			{
				if (DurationAndTimeRemaining[Idx].Key > LongestTime)
				{
					LongestTime = DurationAndTimeRemaining[Idx].Key;
					BestIdx = Idx;
				}
			}

			TimeRemaining = DurationAndTimeRemaining[BestIdx].Key;
			CooldownDuration = DurationAndTimeRemaining[BestIdx].Value;

			return true;
		}
	}

	return false;
}

```
Funktiot tarkastelee kykyjen Cooldown-tunnisteen tilaa ja sen perusteella voi muokata käyttöliittymän ikoneja. 

4. Luodusta UserWidget C++-luokasta tehdään Blueprint, joka sisältää Canvas-paneelin, manalle ja elämäpisteille ProgressBar-palkit ja kuva kykyjen ikonien kehikolle (Kuva 79).

![65](https://user-images.githubusercontent.com/55107172/148731024-a210e9f5-3091-4f9f-9a2f-932c96539b0c.PNG)

Kuva 79. UI_HeroCharacter // Pelatessa näkyvä käyttöliittymä.

6. Käyttöliittymä-blueprint tarvitsee Current,- ja Max,- Float-muuttujat elämäpisteille. UserWidget C++-luokassa luodut Set-funktiot kutsutaan Käyttöliittymän Blueprintissä, ja muuttujien arvot asetetaan niiden kautta (Kuva 80). Blueprintille luodaan myös kaksi funktiota, SetHealth ja SetMana (Kuva 81).

![66](https://user-images.githubusercontent.com/55107172/148733198-3ebfa7d5-3208-4be8-8b36-c4d07394550b.PNG)

Kuva 80. UI_HeroCharacter

![67](https://user-images.githubusercontent.com/55107172/148733320-5e36ce49-ac12-4a99-b916-5647fd6a6115.PNG)

Kuva 81. UI_HeroCharacter

7. Attribuuttien muutoksien kuuntelemiseen tarvitsee aluksi ASC:n, joka haetaan käyttöliittymän omistajalta (Kuva 82). Haluan kuunnella Health,- ja Mana-attribuuttia joten kutsun luotua ASyncListenForAttributesChange-funktiota ja luon sille taulukon joka pitää sisällään halutut attribuutit (Kuva 83). Seuraavaksi tarkistetaan kumpaa attribuuttia muutetaan ja asetetaan sen perusteella CurrentHealth-attribuutin tai CurrentMana-attribuutin arvo (Kuva 84).

![68](https://user-images.githubusercontent.com/55107172/148734387-091b8265-4b5c-4ce3-a5ea-71a6ecede03d.PNG)

Kuva 82. UI_HeroCharacter

![69](https://user-images.githubusercontent.com/55107172/148734397-302d841f-1f0e-488d-8035-9b46c67bb0c7.PNG)

Kuva 83. UI_HeroCharacter

![70](https://user-images.githubusercontent.com/55107172/148734407-fded8a3c-a143-4171-accd-28e8971f006b.PNG)

Kuva 84. UI_HeroCharacter

8. Viimeisenä luodaan pelihahmon Controller-luokasta Blueprint ja laitetaan käyttöliittymä näkymään pelaajalle (Kuva 85).

![71](https://user-images.githubusercontent.com/55107172/148734699-4a7bc663-5ebd-41e0-b1ed-41f5f5ab41e7.PNG)

Kuva 85. BP_HeroPlayerController

### 7.1.1 Kykyjen visualisointi käyttöliittymässä

Kyvyt täytyy olla merkitty käyttöliittymään selkeyden ja pelaajan auttamisen vuoksi. Kyvyt kovakoodataan projektissa niiden omille paikoilleen ja niiden visualisoimiseen käytetään nopeasti itsetehtyjä ikoneja. Kunnollisen käyttöliittymän suunnittelu vaatii työtä ja aikaa, joten tässä vaiheessa kykyjen ikonien ja Cooldown-efektin näyttäminen ikoneissa riittää. Toteutus luodaan mahdollisimman yksinkertaisesti.

1. Aluksi tarvitaan kehikko mihin kykyjen ikonit sijoitetaan. Ikonien päälle voi halutessa myös lisätä teksti-laatikolla kirjaimen, joka kuvastaa mistä näppäimestä kyky aktivoidaan (kuva 86).

![hud1](https://user-images.githubusercontent.com/55107172/149519420-5221f221-2a5a-4353-8ab2-522094c420a6.PNG)

Kuva 86. UI_HeroCharacter

2. ListenForAttributesChange-funktiosta jatketaan liittämällä Exec-pinni ListenForCooldownChange-funktioon. Funktioon liitetään PlayerState-luokasta saatu ASC ja luodaan taulukko käsitellyistä tunnisteista. Tällä hetkellä minulla on kaksi kykyä ja niillä kummallakin on Cooldown-efektille tunnisteet. UseServerCooldown-boolean muuttuja laitetaan myös todeksi (kuva 87).

![hud2](https://user-images.githubusercontent.com/55107172/149519464-c02490ad-6ade-4818-be5c-0658b59a679f.PNG)

Kuva 87. UI_HeroCharacter

3. ListenForCooldownChange-funktiossa on määritelty kaksi funktiota, OnCooldownBegin ja OnCooldownEnd. Molemmissa tarkistetaan aluksi minkä kyvyn tunniste on kyseessä. OnCooldownEnd-funktiossa laitetaan vain kuvien läpikuultamattomuus arvolle yksi. OnCooldownBegin-funktiossa voidaan tarkistaa paljon aikaa on jälellä ja asettaa kuville sen perusteella läpikuultamattomuus arvo (kuva 88).

![Hud4](https://user-images.githubusercontent.com/55107172/149519693-3d134673-eaba-4468-9a18-c95f5b76a29b.PNG)

kuva 88. UI_HeroCharacter

Nyt kun ASC:lla on Cooldown-tunniste, ikonit muuttuvat läpikuultaviksi. Kun Cooldown-tunniste lähtee, ikonit muuttuvat normaaliksi.


## 7.2 Viholliset

Viholliset oletettavasti ovat keskeinen osa roolipeliä, jossa taistellaan. Vihollisille kannattaa luoda oma pääluokka. Viholliset omistavat myös attribuutteja ja käyttävät kykyjä, joten niillä pitää olla myös ASC.

### 7.2.1 EnemyCharacterBase-luokka

1. Aluksi luodaan uusi C++-luokka, joka perityy CharacterBase-luokasta. Tämä on pääluokka kaikille vihollisille ja siitä luodaan myös Blueprint. Luokalle annetaan osoittimet ASC:en ja AttributeSetBase-luokkaan, BeginPlay-funktio, FDelegateHandle-rakenne ja HealthChanged-funktio.

```c++
UCLASS()
class AEnemyCharacterBase : public ACharacterBase
{
	GENERATED_BODY()

public:
	AEnemyCharacterBase();

protected:

	// Actual hard pointer to AbilitySystemComponent
	UPROPERTY()
	class UASCBase* HardRefAbilitySystemComponent;

	// Actual hard pointer to AttributeSetBase
	UPROPERTY()
	class UAttributeSetBase* HardRefAttributeSetBase;

	virtual void BeginPlay() override;
	
	FDelegateHandle HealthChangedDelegateHandle;

	// Attribute changed callbacks
	virtual void HealthChanged(const FOnAttributeChangeData& Data);

};


```
Konstruktorissa luodaan ASC-komponentti ja annetaan sille replikaatio-asetuksia sekä AttributeSet-komponentti. Asetetan myös kameran sivuttamaan Capsule-komponentin. Ilman tätä pelaajan kamera voi jumia vihollisten Capsule-komponentin takana.

```c++

AEnemyCharacterBase::AEnemyCharacterBase()
{
	// Create ability system component, and set it to be explicitly replicated
	HardRefAbilitySystemComponent = CreateDefaultSubobject<UASCBase>(TEXT("ASC"));
	HardRefAbilitySystemComponent->SetIsReplicated(true);

	// Minimal Mode means that no GameplayEffects will replicate. They will only live on the Server. Attributes, GameplayTags, and GameplayCues will 
        still replicate to us.
	HardRefAbilitySystemComponent->SetReplicationMode(EGameplayEffectReplicationMode::Minimal);

	// Set our parent's TWeakObjectPtr
	AbilitySystemComponent = HardRefAbilitySystemComponent;

	// Create the attribute set, this replicates by default
	// Adding it as a subobject of the owning actor of an AbilitySystemComponent
	// automatically registers the AttributeSet with the AbilitySystemComponent
	HardRefAttributeSetBase = CreateDefaultSubobject<UAttributeSetBase>(TEXT("AttributeSet"));

	// Set our parent's TWeakObjectPtr
	AttributeSetBase = HardRefAttributeSetBase;

	GetCapsuleComponent()->SetCollisionResponseToChannel(ECollisionChannel::ECC_Camera, ECollisionResponse::ECR_Ignore);


}

```
BeginPlay-funktiossa annetaan vihollisen ASC:lle attribuutit ja kyvyt sekä tarkastellaan Health-attribuutin muuttumista.

```c++
void AEnemyCharacterBase::BeginPlay()
{
	Super::BeginPlay();

	if (AbilitySystemComponent.IsValid())
	{
		AbilitySystemComponent->InitAbilityActorInfo(this, this);
		InitializeAttributes();
		AddCharacterAbilities();

		// Attribute change callbacks
		HealthChangedDelegateHandle = AbilitySystemComponent->GetGameplayAttributeValueChangeDelegate(AttributeSetBase->GetHealthAttribute()).AddUObject(this, &AEnemyCharacterBase::HealthChanged);

		// Tag change callbacks
		//AbilitySystemComponent->RegisterGameplayTagEvent(FGameplayTag::RequestGameplayTag(FName("State.Debuff.Stun")), EGameplayTagEventType::NewOrRemoved).AddUObject(this, &AEnemyCharacterBase::StunTagChanged);
	}
}

```
Viimeiseksi määritellään HealthChanged-funktio.

```c++
void AEnemyCharacterBase::HealthChanged(const FOnAttributeChangeData& Data)
{
	float Health = Data.NewValue;

}

```
Nyt pääluokka on valmis ja siitä voi luoda Blueprintin.

### 7.2.2 Vihollisten tekoäly

Vihollisilla on tarkoitus pystyä muutamaan asiaan demossa:

- liikkua
- hyökätä
- käyttää eri kykyjä
- taistella

Tekoälyn ei ole tarkoitus olla viisas tai erityisen hieno mutta se antaa hyvän esimerkin GAS:n käyttämisestä taistelusysteemiin.

1. Nyt kannattaa viimeistään luoda EnemyCharacterBase-luokasta Blueprint. Blueprintin sisällä on tuttu Details-näkymä, joka pitää sisällään samanlaisen tavan lisätä AttributeSet-luokka efektillä ja uusia kykyjä kuin HeroCharacter-luokassa on lisätty. Details-näkymässä voi myös määritellä AIController-luokan joka tehdään seuraavaksi. Aluksi teen viholliselle vain liikkumis-ominaisuuden johon tarvitaan AIController-luokka, Blackboard-luokka, BehaviorTree-luokka ja BTTask-luokka (kuva 89). 

![ai1r](https://user-images.githubusercontent.com/55107172/149536025-cb6d4c95-33c7-4844-a017-928747358a4e.PNG)

Kuva 89. Tekoälyyn tarvittavat luokat

2. Otetaan luotu BehaviorTree-luokka sekä BlackBoard-luokka käyttöön(kuva 90).

![ai2](https://user-images.githubusercontent.com/55107172/149536098-eac86e3b-cd77-4fac-8fce-4fdd8f69fd9a.PNG)

Kuva 90. AIC_EnemyBase

3. BlackBoard-luokassa lisätään kaksi avainta, MoveToLocation-vektori ja Target-objekti (kuva 91).

![ai3](https://user-images.githubusercontent.com/55107172/149536133-24b3da28-5e50-4363-911c-9367ee4a93da.PNG)

Kuva 91. BB_EnemyBase

#### 7.2.2.1 Liikkuminen

1. Nyt on luotava BTTaskBlueprint-luokka joka etsii hahmolle paikan minne vaeltaa (kuva 92, kuva 93). Aseteaan Blackboard-arvo GetRandomReachablePointInRadius-funktion avulla saadulla vektorilla. Viimeiseksi kutsutaan FinishExecute-funktiota joka lopettaa Taskin.

![ai4](https://user-images.githubusercontent.com/55107172/149536290-0f310169-f48d-4524-9db2-6a80decf266b.PNG)

Kuva 92. BTTask_FindRoamingLocation

![ai5](https://user-images.githubusercontent.com/55107172/149536354-f2fae6de-f094-4c6b-a4e6-061236f22fe3.PNG)

Kuva 93. BTTask_FindRoamingLocation

2. Hahmon BehaviorTree-luokassa tarkistetaan onko Target-objekti asetettu. Jos Target-objekti ei ole asetettu, etsitään uusi paikka minne vaeltaa. Hahmo seuraavaksi liikkuu valittuun kohteeseen ja odottaa hetken. Tämän jälkeen aloitetaan alusta(kuva 94).

![image](https://user-images.githubusercontent.com/55107172/155842910-7541d6e2-aa4e-47ac-abad-955d481a5309.png)

Kuva 94. BT_EnemyBase

#### 7.2.2.2 Kykyjen käyttäminen

Taistelut vaihtelee pelistä riippuen ja hauskalta tuntuva taistelu nykypäivänä vaatii monimutkaisen tekoälyn. Demo-projektissa käytetään vain yksinkertaista pelaajan havaitsemista, Decorator- ja Task-funktioita taistelun luomiseen. Funktiot tarkastaa esimerkiksi pelaajan etäisyyden ja aktivoi kykyjä tekoälyhahmoille. 

Taisteleminen on liitetty edellisessä osiossa luotuun Behavior-tree luokkaan ja ladattavassa demossa on esimerkkejä parista funktiosta mitä hyödyntää niiden kanssa(kaavio 1).

![image](https://user-images.githubusercontent.com/55107172/189915958-948574e5-e446-448c-9499-1c263de6e210.png)
Kaavio 1. Vihollisen kyvyn aktivoiminen

## 7.3 Vahinkonumero ja elämäpistepalkki

Peli tarvitsee tavan näyttää viholliseen tehty vahinkomäärä ja niiden elämäpisteet. Vihollisilla on oltava myös jonkinlainen elämäpistepalkki josta pelaaja voi hahmottaa, paljon vihollisella on elämäpisteitä jäljellä. Kun pelaaja vahingoittaa vihollista, elämäpistepalkki menee harmaammaksi ja taivaalle ilmestyy tuotettu vahinkomäärä. 

### 7.3.1 Elämäpistepalkki

1. Luodaan C++-luokka elämäpistepalkille. Palkki on UserWidget-luokka.

2. Annetaan luokalle kolme funktiota jotai käytetään Blueprintissä. Funktiot asettaa arvon haluttaville rakenteille ja attribuuteille jotka näkyvät vihollisen päällä pelattaessa.

```c++
public:
	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetHealthPercentage(float HealthPercentage);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetManaPercentage(float ManaPercentage);

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetCharacterName(const FText& NewName);

```
3. C++-luokasta tehdään Blueprint, johon lisätään ProgressBar- sekä Text-rakenne (kuva 95).

![EnemyBar1](https://user-images.githubusercontent.com/55107172/150975025-f38ce231-850f-4f8a-b356-479d739acba1.PNG)

Kuva 95. UI_EnemyBar

4. Luokassa myös kutsutaan C++-luokassa tehtyjä funktiota ja niiden kohteeksi annetaan luotu ProgressBar ja Text-rakenne (kuva 96).

![enemybar2](https://user-images.githubusercontent.com/55107172/150976007-a24b2c6f-5f92-4617-a95d-f477ac8c3655.PNG)

Kuva 96. UI_EnemyBar

5. EnemyCharacterBase-C++ luokkaan lisätään SubClass-luokka vihollisen elämäpistepalkin C++-luokasta ja kaksi osoitinta
```c++

	UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = "HealthBar")
	TSubclassOf<class UEnemyBar> EnemyBarClass;

	UPROPERTY()
	class UEnemyBar* EnemyBar;

	UPROPERTY(BlueprintReadOnly, VisibleAnywhere, Category = "HealthBar")
	class UWidgetComponent* EnemyBarComponent;

```
6. Luodaan elämäpistepalkki-komponentti konstruktorissa


```c++
	EnemyBarComponent = CreateDefaultSubobject<UWidgetComponent>(FName("EnemyBarComponent"));
	EnemyBarComponent->SetupAttachment(RootComponent);
	EnemyBarComponent->SetRelativeLocation(FVector(0, 0, 120));
	EnemyBarComponent->SetWidgetSpace(EWidgetSpace::Screen);
	EnemyBarComponent->SetDrawSize(FVector2D(500, 500));

	EnemyBarClass = StaticLoadClass(UObject::StaticClass(), nullptr, TEXT("/Game/Blueprints/UI/UI_EnemyBar.UI_EnemyBar_C"));
	if (!EnemyBarClass)
	{
		UE_LOG(LogTemp, Error, TEXT("%s() Failed to find Enemybar. If it was moved, please update the reference location in C++."), 
                *FString(__FUNCTION__));
	}

```
7. Asetetaan elämäpistepalkki näkymään pelaajille BeginPlay-funktiossa.

```c++

		APlayerController* PC = UGameplayStatics::GetPlayerController(GetWorld(), 0);
		if (PC && PC->IsLocalPlayerController())
		{
			if (EnemyBarClass)
			{
				EnemyBar = CreateWidget<UEnemyBar>(PC, EnemyBarClass);
				if (EnemyBar && EnemyBarComponent)
				{
					EnemyBarComponent->SetWidget(EnemyBar);

					// Setup the floating status bar
					EnemyBar->SetHealthPercentage(GetHealth() / GetMaxHealth());

					EnemyBar->SetCharacterName(CharacterName);
				}
			}
		}
```
8. HealthChanged-funktiossa päivitetään elämäpistepalkin arvoja.

```c++
	if (EnemyBar)
	{
		EnemyBar->SetHealthPercentage(Health / GetMaxHealth());
	}
```
9. EnemyCharacterBase- ja vihollis-luokkien Blueprinteissä pystyy nyt valitsemaan halutun elämäpistepalkki luokan käyttöön ja asettamaan vihollisille halutun nimen.

### 7.3.2 Vahinkonumero

1. Luodaan vahinkonumeroille uusi WidgetComponent-C++-luokka.

2. Luokkaan ei tule kuin yksi Blueprintissä käytettävä funktio. Lukasta luodaan Blueprint.
```c++

	UFUNCTION(BlueprintImplementableEvent, BlueprintCallable)
	void SetDamageText(float Damage);

```
3. ASCBase-luokkaan lisätään uusi funktio jota kutsutaan DamageExecution-luokasta. Funktion idea on ilmoittaa DamageExecution-funktiosta saatu vahinkomäärä.

```c++
	virtual void ReceiveDamage(UASCBase* SourceASC, float UnmitigatedDamage, float MitigatedDamage);

```

```c++
	void UASCBase::ReceiveDamage(UASCBase* SourceASC, float UnmitigatedDamage, float MitigatedDamage)
{
	ReceivedDamage.Broadcast(SourceASC, UnmitigatedDamage, MitigatedDamage);
}

```
4. DamageExecution-luokan Execution-funktioon lisätään kutsu kohdassa 3. luotuun funtioon. Tämä pitää olla funktiossa viimeisenä, että vahinkomäärä on oikea, kun se lähetetään ASC:lle.

```c++
	
	UASCBase* TargetASC = Cast<UASCBase>(TargetAbilitySystemComponent);
	if (TargetASC)
	{
		UASCBase* SourceASC = Cast<UASCBase>(SourceAbilitySystemComponent);
		TargetASC->ReceiveDamage(SourceASC, UnmitigatedDamage, MitigatedDamage);
	}
```

5. Tässä välissä on hyvä valmistella Blueprint-luokat vahinkomäärän näyttämiseen. Luodaan uusi Widget-Blueprint joka pitää sisällään kaiken visuaalisen vahinkomäärään liittyen. Luokassa pitää olla ainakin RetainerBox ja TextBlock (kuva 97). Luokassa myös määritellään mahdollinen toistettava animaatio ja tehdään uusi CustomEvent-funktio, joka muuttaa vahinkomäärä-tekstin arvoa (kuva 98).

![dmgnum1](https://user-images.githubusercontent.com/55107172/150982917-3e66419e-f608-4cf8-ab6c-4a4254f0a9ce.PNG)

Kuva 97. UI_DamageNumber 

![dmgnum2](https://user-images.githubusercontent.com/55107172/150983051-cf886d30-682f-44dd-8d96-ef9bbe2e0f1d.PNG)

Kuva 98. UI_DamageNumber

6. Kohdassa kaksi luodussa Blueprintissä kutsutaan C++-luokassa sijaitsevaa SetDamageText-funktiota ja äsken luotua CustomEvent-funktiota ja määritellään sen Text-arvo SetDamageText-funktiosta saadulla Float-attribuutilla (kuva 99).


![dmgnum3](https://user-images.githubusercontent.com/55107172/150984573-da41955f-4061-4540-967c-fc0bd986966e.PNG)

Kuva 99. UI_DamageText


7. PlayerControllerBase-luokassa luodaan funktiot vahinkonumeroiden näyttämiseen.

```c++
	UPROPERTY(EditAnywhere, Category = "UI")
	TSubclassOf<class UDamageTextWidget> DamageNumberClass;

	UFUNCTION(Client, Reliable, WithValidation)
	void ShowDamageNumber(float DamageAmount, ACharacterBase* TargetCharacter);
	void ShowDamageNumber_Implementation(float DamageAmount, ACharacterBase* TargetCharacter);
	bool ShowDamageNumber_Validate(float DamageAmount, ACharacterBase* TargetCharacter);
```

8. Luokan CreateHud-funktiossa määritellään käytettävä vahinkonumeron-luokka. DamageText-luokan sijainti täytyy olla täsmälleen oikein määritelty.

```c++
	DamageNumberClass = StaticLoadClass(UObject::StaticClass(), nullptr, TEXT("/Game/HUD/WC_DamageText.WC_DamageText_C"));
	if (!DamageNumberClass)
	{
		UE_LOG(LogTemp, Warning, TEXT("DamageNumberClass is null at playercontroller"));
		return;
	}
```
9. Funktiossa määritellään miten vahinkomäärä ilmaantuu pelaajalle.

void APlayerControllerBase::ShowDamageNumber_Implementation(float DamageAmount, ACharacterBase* TargetCharacter)
{
	if (TargetCharacter)
	{
		UDamageTextWidget* DamageText = NewObject<UDamageTextWidget>(TargetCharacter, DamageNumberClass);
		DamageText->RegisterComponent();
		DamageText->AttachToComponent(TargetCharacter->GetRootComponent(), FAttachmentTransformRules::KeepRelativeTransform);
		DamageText->SetDamageText(DamageAmount);

		if (DamageText == nullptr)
		{
			UE_LOG(LogTemp, Warning, TEXT("DamageText == nullptr"));

			return;
		}
	}
	else if (TargetCharacter == nullptr)
	{
		UE_LOG(LogTemp, Warning, TEXT("TargetCharacter == nullptr"));
		return;
	}
}

bool APlayerControllerBase::ShowDamageNumber_Validate(float DamageAmount, ACharacterBase* TargetCharacter)
{
	return true;
}


10. AttributeSetBase-luokassa PostGamePlayEffectExecute-funktiossa määritetään milloin vahinkomäärä näytetään pelaajalle. Määritys tehdään vain jos kohde on elossa ja käytettävissä.

```c++
if (TargetCharacter && WasAlive)
			{
				// This is the log statement for damage received. Turned off for live games.
				//UE_LOG(LogTemp, Log, TEXT("%s() %s Damage Received: %f"), TEXT(__FUNCTION__), *GetOwningActor()->GetName(), LocalDamageDone);

				// Play HitReact animation and sound with a multicast RPC.
				const FHitResult* Hit = Data.EffectSpec.GetContext().GetHitResult();

				//VAHINKOMÄÄRÄN NÄYTTÄMINEN

				// Show damage number for the Source player unless it was self damage
				if (SourceActor != TargetActor)
				{
					APlayerControllerBase* PC = Cast<APlayerControllerBase>(SourceController);
					if (PC)
					{
						PC->ShowDamageNumber(LocalDamageDone, TargetCharacter);
					}
				}
				else if (!TargetCharacter)
				{
					UE_LOG(LogTemp, Warning, TEXT("!TargetCharacter"));
					return;
				}
				else if (!WasAlive)
				{
					UE_LOG(LogTemp, Warning, TEXT("!WasAlive"));
					UE_LOG(LogTemp, Warning, TEXT("!WasAlive"));
					return;
				}
				if (!TargetCharacter->IsAlive())
				{
					// TargetCharacter was alive before this damage and now is not alive, give XP and Gold bounties to Source.
					// Don't give bounty to self.
					if (SourceController != TargetController)
					{
						UE_LOG(LogTemp, Warning, TEXT("Some warning message"));
						return;
					}
				}
			}
```
## 7.4 Videoiden kyvyt
Tässä osiossa näytetään kuvilla projektin videoilla esiintyvät kyvyt.

### 7.4.1 Miekkailu

Kun demossa poimii miekan, saa käyttöönsä SwordSlash-kyvyn. Kyky tarkastaa pelaajan tai aseen luokasta mihin se osuu ja lähettää tunnisteen HeroCharacter-luokalle. Videolla tähän on käytetty CombatComponents-liitännäistä mutta samalla idealla pystyy hahmolle lisäämään vain BoxCollision-komponentin, joka menee päälle ja pois miekalla lyödessä. Itse käytän CombatComponents-liitännäistä koska se on suoraan tehty moninpeleihin ja siinnä pystyy valita eri Collision-kohtia pelihahmoista (kuva 100, kuva 101). HeroCharacter-luokassa on myös neljä funktiota, jotka lähettää tunnisteita kertomaan itselleen, missä vaiheessa kykyä ollaan menossa (kuva 102).

![image](https://user-images.githubusercontent.com/55107172/158516797-50506576-7acb-4da5-8342-bf54734fa199.png)

Kuva 100. BP_HeroCharacter

![image](https://user-images.githubusercontent.com/55107172/158516866-0e5003aa-728e-4de0-ab7a-db1e0812c384.png)

Kuva 101. BP_HeroCharacter

![image](https://user-images.githubusercontent.com/55107172/158518369-acb19b08-e0a2-419f-8259-076053ef290a.png)

Kuva 102. BP_HeroCharacter

Collision-komponentin aktivoiminen sekä nämä neljä funktiota kutsutaan kyvyn animaatioista. Hahmon AnimationBlueprint-luokassa luodaan kuusi AnimationNotify-funktiota (kuva 103, kuva 104).

![image](https://user-images.githubusercontent.com/55107172/158518768-565cfc93-3688-49ff-87a6-24e6c0d3d50f.png)

Kuva 103. Hahmon AnimationBlueprint-luokka

![image](https://user-images.githubusercontent.com/55107172/158518984-d11d8bfd-d8f7-4598-b529-a7df27aaae87.png)

Kuva 104. Hahmon AnimationBlueprint-luokka

Kyvyn AnimationMontage-luokissa kutsutaan luotuja AnimationNotify-funktioita vastaavalla tavalla (kuva 105).

![image](https://user-images.githubusercontent.com/55107172/158517701-36242031-e948-4054-9d22-b4665691c804.png)

Kuva 105. AM_EnsimmainenIsku

Kun hahmo lyömiekalla, se liikkuu eteenpäin. Liikkuminen on toteutettu yksinkertaisella funktiolla AbilityBase-luokassa(kuva 106).

Kuva 106. BP_GameplayAbilityBase

Itse kyky aloitetaan normaalisti kutsumalla GetCharacterInfo-funtkiota sekä CommitAbility-funktiota. Ensiksi toistetaan ensimmäinen animaatio ja liikutetaan hahmoa (kuva 107). Kuvassa näkyvillä Boolean-muuttujilla tarkastellaan mikä lyönti on seuraavaksi. Seuraavaksi kyky jää odottamaan DamageActivation-tunnistetta taustalle.

![image](https://user-images.githubusercontent.com/55107172/158519454-cca1f8fd-9481-4fcb-9a3c-2308013abb36.png)

Kuva 107. GA_SwordSlash

Aina kun kyky saa DamageActivation-tunnisteen se tarkistaa mikä efekti kohteelle asetetaan. Kyvyllä on kolme efektiä koska lyöntejä on kolme. Efektit tuottavat vain erimäärän vahinkoa (kuva 108, kuva 109).

![image](https://user-images.githubusercontent.com/55107172/158520223-3e7deaab-02ae-4570-ae8e-eb1855199c91.png)

Kuva 108. GA_SwordSlash

![image](https://user-images.githubusercontent.com/55107172/158520299-6f4f4602-3df6-47fb-9c23-178c23ef7479.png)

Kuva 109. GA_SwordSlash

WaitGameplayEvent-funktiosta siirrytään seuraavaan WaitGamplayEvent-funktioon. Jos ASC saa tunnisteen DefaultMeleeCombo.Start, se jää odottamaan hetkeksi näppäimen painamista. Jos näppäintä ei paineta, kyky loppuu. Näppäintä painaessa toistetaan seuraava animaatio ja liikutetaan hahmoa. Jos lyönti osuu, se aktivoi aiemmin määritellyn DamageActivation-tapahtuman, mutta tällä kertaa aktivoi toisen efektin kohteelle (kuva 110). Kolmas lyönti tapahtuu täysin samalla tavalla, mutta käyttäen toisia tunnisteita.

![image](https://user-images.githubusercontent.com/55107172/158521272-c9d143fc-e23e-4470-b9ba-e1bb7a5f5645.png)

Kuva 110. GA_SwordSlash

## 7.5 Esineet

Roolipeleistä yleensä löytyy myös esineitä. Esineet pystyvät antamaan pelaajalle mahdollisesti uusia kykyjä tai ominaisuuksia. Tässä osiossa luon pääluokan esineille, aseille ja luon aseesta käytettävän Blueprintin. Pelaaja voi nostaa kyvyllä aseen maasta ja ase antaa pelaajalle uuden kyvyn.

### 7.5.1 ItemBase- ja WeaponBase-luokka

Luodaan uusi C++-Actor-luokka. Kaikki pelin esineet perityvät tästä luokasta.

1. Esineelle lisätään Sphere-luokka ja Component-luokka.

```c++
	UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Collision")
	class USphereComponent* CollisionVolume;

	/** mesh component*/
	UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Mesh")
	class UStaticMeshComponent* Mesh;
```

2. Esineen pitää myös tarkkailla osuuko se pelaajaan kahdella funktiolla

```c++
	UFUNCTION()
	virtual void OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 
        OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);

	UFUNCTION()
	virtual void OnOverlapEnd(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex);
```

3. Konstruktorissa luodaan komponentit.

```c++
AItemBase::AItemBase()
{
	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

	CollisionVolume = CreateDefaultSubobject<USphereComponent>(TEXT("CollisionVolume"));
	RootComponent = CollisionVolume;

	Mesh = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("Mesh"));
	Mesh->SetupAttachment(GetRootComponent());
}
```
4. Funktioiden toteutus, joilla tarkastellaan osuuko pelaaja esineeseen.

```c++
void AItemBase::OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)
{
	UE_LOG(LogTemp, Warning, TEXT("OnOverLapbegin on Pickup"));
}

void AItemBase::OnOverlapEnd(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex)
{
	UE_LOG(LogTemp, Warning, TEXT("OnOverLapEnd on Pickup"));
}
```


5. BeginPlay-funktiossa yhdistetään Collision-komponentti Overlap-funktioihin.

```c++
void AItemBase::BeginPlay()
{
	Super::BeginPlay();

	CollisionVolume->OnComponentBeginOverlap.AddDynamic(this, &AItemBase::OnOverlapBegin);
	CollisionVolume->OnComponentEndOverlap.AddDynamic(this, &AItemBase::OnOverlapEnd);
}
```

### 7.5.2 Ensimmäinen esine


1. Luodaan uusi Blueprint-luokka, joka periytyy ItemBase-luokasta.

2. Luokassa tarkastellaan kuka seisoo kolikon päällä ja otetaan sen ASC muistiin. ASC:lle annetaan sen jälkeen efekti joka nostaa kerran tietyn määrän haluttua attribuuttia. Kolikko esimerkiksi lisäisi oletettavasti pelaajan kultakolikkomäärää, jolla voisi esimerkiksi ostaa jotain (kuva 111).

![gold](https://user-images.githubusercontent.com/55107172/155842484-24b6b3c8-8b67-4a0c-b195-d984a61417eb.PNG)

Kuva 111. BP_GoldCoin

### 7.5.3 Aseet
6. Seraavaksi luodaan uusi C++-luokka aseille, joka periytyy ItemBase-luokasta.

7. Luokan alkuun lisätään enumeraatio-luokka, jossa määritellään aseen tila.

```c++
UENUM(BlueprintType)
enum class EWeaponState : uint8
{
	EWS_Pickup UMETA(DisplayName = "Pickup"),
	EWS_Equipped UMETA(DisplayName = "Equipped"),
	EWS_Max UMETA(DisplayName = "DefaultMAX")
};
```

8.  Enumeraatiolle luodaan Getter- ja Setter-funktiot. 

```c++
	UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Item")
	EWeaponState WeaponState;

	FORCEINLINE void SetWeaponState(EWeaponState) { WeaponState = WeaponState; }

	FORCEINLINE EWeaponState GetWeaponState() { return WeaponState; }

```
9.  Ylikirjoitetaan ItemBase-luokan OverlapBegin ja OverlapEnd funktiot. Aseiden luokille tulee myös Collision-komponentti, joilla tarkastetaan mihin ase osuu lyödessä sekä funktiot Collision-komponenttien aktivoimiseen ja sammuttamiseen.

```c++
	virtual void OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult) override;

	virtual void OnOverlapEnd(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex) override;


	UFUNCTION(BlueprintCallable)
	void CombatOnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult);

	UFUNCTION(BlueprintCallable)
	void CombatOnOverlapEnd(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex);

	UFUNCTION(BlueprintCallable)
	void ActivateCollision();

	UFUNCTION(BlueprintCallable)
	void DeActivateCollision();

```
10. Luokkaan myös lisätään osoittimet tarvittaviin komponentteihin ja funktio aseen poimimiseen sekä GetLifetimeReplicatedProps-funktio.

```c++
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Item // Combat")
	class UBoxComponent* CombatCollision;

	UPROPERTY(EditAnywhere, BlueprintReadOnly, Category = "Item // Particles")
	bool bWeaponParticles;

	UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "skeletal mesh")
	class USkeletalMeshComponent* SkeletalMesh;

	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Item // Sound ")
	class USoundCue* EquipWeaponSound;

	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Item // Sound ")
	USoundCue* SwingSound;

	UPROPERTY(BlueprintReadOnly, Replicated, Category = "Character")
	AHeroCharacter* OwningCharacter;


	// Required network scaffolding
	void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override;


	UFUNCTION(BlueprintCallable)
	void Equip(class AHeroCharacter* character);

```

11. Aseet pystyy antamaan pelaajalle kykyjä.

```c++
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Abilities")
	TArray<TSubclassOf<UGameplayAbilityBase>> Abilities;

	UFUNCTION(BlueprintCallable)
	TArray<TSubclassOf<UGameplayAbilityBase>> GetAbilities();

	UPROPERTY(BlueprintReadOnly, Category = "Abilities")
	TArray<FGameplayAbilitySpecHandle> AbilitySpecHandles;

	virtual int32 GetAbilityLevel(EAbilityInputID AbilityID);

```
12. Konstruktorissa luodaan komponentit ja asetetaan replikaatio todeksi.

```c++
AWeaponBase::AWeaponBase()
{
	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;
	SkeletalMesh = CreateDefaultSubobject<USkeletalMeshComponent>(TEXT("Skeletal mesh"));
	SkeletalMesh->SetupAttachment(GetRootComponent());

	CombatCollision = CreateDefaultSubobject<UBoxComponent>(TEXT("Combat collision"));
	CombatCollision->SetupAttachment(GetRootComponent());

	bReplicates = true;


}
```
13.  Yksinkertaisimmillaan Equip-funktiossa kiinnitetään ase haluttuun socket-kohtaan hahmon luurangossa. Itsellä ase asettuu WeaponSocket nimiseen kohtaan, joka on lisätty pelaajahahmon luurangon oikeaan käyteen.

```c++
void AWeaponBase::Equip(class AHeroCharacter* character)
{

	SkeletalMesh->SetCollisionResponseToChannel(ECollisionChannel::ECC_Camera, ECollisionResponse::ECR_Ignore);
	SkeletalMesh->SetCollisionResponseToChannel(ECollisionChannel::ECC_Pawn, ECollisionResponse::ECR_Ignore);
	SkeletalMesh->SetSimulatePhysics(false);

                // WeaponSocket
		const USkeletalMeshSocket* RightHandSocket = character->GetMesh()->GetSocketByName("WeaponSocket");
		if (RightHandSocket)
		{
			RightHandSocket->AttachActor(this, character->GetMesh());


			//character->GetEquippedWeapon()->Destroy();
			character->SetEquippedWeapon(this);
			character->SetActiveOverlappingItem(nullptr);


		}
		else
		{
			UE_LOG(LogTemp, Warning, TEXT("righthandsocket null"));
		}
	}

}

```
14.  Kun pelaaja kävelee aseen päälle, sen tila pitää tarkistaa. HeroCharacter-luokalle asetetaan seuraavaksi tieto, minkä päällä se seisoo. Kun hahmo liikkuu aseen päältä pois, tieto asetetaan arvolle "NULL". Kohdassa 16 lisätään HeroCharacter-luokkaan käytettävät funtkiot.

```c++
void AWeaponBase::OnOverlapBegin(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)
{
	Super::OnOverlapBegin(OverlappedComponent, OtherActor, OtherComp, OtherBodyIndex, bFromSweep, SweepResult);
	if (WeaponState == EWeaponState::EWS_Pickup && OtherActor)
	{
		AHeroCharacter* Main = Cast<AHeroCharacter>(OtherActor);
		if (Main)
		{
			Main->SetActiveOverlappingItem(this);
		}
	}
}

void AWeaponBase::OnOverlapEnd(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex)
{
	Super::OnOverlapEnd(OverlappedComponent, OtherActor, OtherComp, OtherBodyIndex);
	if (OtherActor)
	{
		AHeroCharacter* Main = Cast<AHeroCharacter>(OtherActor);
		if (Main)
		{
			Main->SetActiveOverlappingItem(nullptr); // if endoverlap with weapon, set overlappeditem to nullpointer
		}
	}
}
```
15. GetAbilities-ja GetAbilityLevel-funktiot palauttaa vain halutut arvot. Muihin funktiohin riittää vain tyhjä runko, että se menee kääntäjästä läpi.

```c++
int32 AWeaponBase::GetAbilityLevel(EAbilityInputID AbilityID)
{
	// All abilities for now are level 1
	return 1;
}


TArray<TSubclassOf<UGameplayAbilityBase>> AWeaponBase::GetAbilities()
{
	return Abilities;
}

```
16. HeroCharacter-C++-luokassa viimeistellään aseiden käyttöönottaminen.

```c++
public:

	void SetEquippedWeapon(AWeaponBase* WeaponToset);
	FORCEINLINE AWeaponBase* GetEquippedWeapon() { return EquippedWeapon; }
	FORCEINLINE void SetActiveOverlappingItem(AItemBase* Pickup) { ActiveOverlappingItem = Pickup; }

	// ITEMS AND WEAPONS
	UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Items")
	class AWeaponBase* EquippedWeapon;

	UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Items")
	class AItemBase* ActiveOverlappingItem;

```
17.  C++-tiedostoon lisätään vielä SetEquippedWeapon-funktion toteutus. Funktio tarkistaa onko pelaajalla jo valmiiksi asetta käytössä ja tuhoaa sen. Seuraavaksi asetetaan uusi ase käytettäväksi.

```c++

void AHeroCharacter::SetEquippedWeapon(AWeaponBase* WeaponToset)
{
	if (EquippedWeapon)
	{
		EquippedWeapon->Destroy();
	}
	EquippedWeapon = WeaponToset;
}

```

### 7.5.2 Kyvyn antaminen esineellä

Aseen pystyy nyt nostamaan käteen, mutta se ei vielä oikeastaan tee mitään. Haluan että ase lisää pelaajalle kyvyn, kun se nostetaan.

1. Lisätään CharacterBase-C++-luokkaan uusi funktio, jolla lisätään uusia kykyjä hahmolle

```c++
	UFUNCTION(BlueprintCallable, Category = "Abilities")
	virtual void AddNewAbilities(TArray<TSubclassOf<UGameplayAbilityBase>> NewAbilities);
```

```c++
//Give new abilities to character
void ACharacterBase::AddNewAbilities(TArray<TSubclassOf<UGameplayAbilityBase>> NewAbilities)
{


	for (TSubclassOf<UGameplayAbilityBase> AbilityItem : NewAbilities)
	{
	AddNewAbility(AbilityItem);
	}

}
```

### 7.5.3 Kyky esineen poimimiselle

Esineiden poimiminen on toteutettu vain demo-mielessä eikä se oli optimaalinen tapa totettaa sitä. Projektissa ei ole oikeaa "Inventory-systeemiä", jonka vuoksi en halunnut käyttää aikaa esineitten nostamiseen ja pudottamiseen. Esineitä nostaessa saattaa siksi ilmetä ongelmia ja ohjelmoijan kannattaa toteuttaa poimiminen eritavalla, käyttäen peliprojektin inventory-systeemiä.

1. Luodaan uusi kyky esineiden poimimiselle.

2. Kyky aluksi ottaa hahmon tiedot ja tarkastataa Actor-luokat, minkä päällä seisoo. Actor-luokista valitaan yksi satunnaisesti (kuva 112).

![pickup1](https://user-images.githubusercontent.com/55107172/155841705-87e22e56-d457-4f01-8c6c-47a8a5f7ad08.PNG)

Kuva 112. GA_PickUp

3. Projektissa ei ole minkäänlaista varastoa tai tilaa esineille, joten tarkistamme mistä luokasta esine periytyy ja toiminnot tapahtuu sen perusteella. Jos esine on WeaponBase-luokka, kutsutaan sen Equip-funktiota ja GetAbilities-funktiota (kuva 113).

![Capture](https://user-images.githubusercontent.com/55107172/155841944-7b7b36a9-9349-48b4-a6f7-018aa119aef8.PNG)

Kuva 113. GA_PickUp

4. GetAbilities-funktiosta saamme kaikki kyvyt jotka haluamme antaa hahmolle. Jokaisen aseen Blueprint-luokassa voi määritellä erikseen uudet kyvyt aseelle. Viimeisenä kutsutaan CharacterBase-luokan AddNewAbilities-funktiota. Funktiossa kohde on HeroCharacter-luokka joka saadaan GetCharacterInfo-funktiolla ja WeaponBase-luokan GetAbilities-funktiolla määritellään uuden kyvyt (kuva 114).

![p3](https://user-images.githubusercontent.com/55107172/155842012-e9a44012-a8ef-46d7-afd0-a2ceedfc4a41.PNG)

Kuva 114. GA_PickUp

## 7.6 Kuoleminen

Kun pelihahmon tai vihollisten elämäpisteet menee nollaan, hahmo kuolee. Vihollisen menehtyminen nostattaa pelaajan tasoa.

1. Luodaan CharacterBase-C++-luokkaan kaksi uutta funktiota ja MulticastDelegate-rakenne kuolemiselle.

```c++
DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FDyingDelegate, ACharacterBase*, Character);

```

```c++

	UPROPERTY(BlueprintAssignable, Category = "GASDocumentation|GDCharacter")
	FDyingDelegate OnCharacterDied;

	virtual void Die();

	UFUNCTION(BlueprintCallable, Category = "GASDocumentation|GDCharacter")
	virtual void FinishDying();

```
2. Hahmo tarvitsee myös kaksi uutta tunnistetta. Toinen tunniste ilmoittaa hahmon kuolleen ja toista käytetään hyväksi poistamaan efektejä hahmolta sen kuoltua. DeathMontage on animaatio joka toistetaan hahmon kuoltua.

```c++
	UPROPERTY(BlueprintReadWrite, EditAnywhere, Category = "Visuals")
	UAnimMontage* DeathMontage;
	FGameplayTag DeadTag;
	FGameplayTag EffectRemoveOnDeathTag;
```

3. Kuoleman yhteydessä asetetaan uudet törmäys-asetukset, lopetetaan kykyjen käyttäminen, poistetaan halutut efektit ja lisätään LooseGameplayTag-tunniste joka merkkaa hahmon kuolleeksi. Viimeiseksi toistetaan kuolemis-animaatio ja  tuhotaan hahmo.

```c++
// Run on Server and all clients
void ACharacterBase::Die()
{
	UE_LOG(LogTemp, Warning, TEXT("DYING"));

	GetCapsuleComponent()->SetCollisionEnabled(ECollisionEnabled::NoCollision);
	GetCharacterMovement()->GravityScale = 0;
	GetCharacterMovement()->Velocity = FVector(0);

	OnCharacterDied.Broadcast(this);

	if (AbilitySystemComponent.IsValid())
	{
		AbilitySystemComponent->CancelAllAbilities();

		FGameplayTagContainer EffectTagsToRemove;
		EffectTagsToRemove.AddTag(EffectRemoveOnDeathTag);
		int32 NumEffectsRemoved = AbilitySystemComponent->RemoveActiveEffectsWithTags(EffectTagsToRemove);

		AbilitySystemComponent->AddLooseGameplayTag(DeadTag);
	}

	if (DeathMontage)
	{
		PlayAnimMontage(DeathMontage);
	}
	else
	{
		FinishDying();
	}
	FinishDying();
}

void ACharacterBase::FinishDying()
{
	UE_LOG(LogTemp, Warning, TEXT("DESTROY"));
	Destroy();
}
```
4. Kuolemis-funktiota kutsutaan hahmon HealthChanged-funktiossa. Tässä vaiheessa haluan vain että AI-hahmot pystyvät kuolemaan, joten lisään funktio kutsun vain EnemyCharacterBase-luokkaan.

```c++
void AEnemyCharacterBase::HealthChanged(const FOnAttributeChangeData& Data)
{
	float Health = Data.NewValue;

	// Update floating status bar
	if (EnemyBar)
	{
		EnemyBar->SetHealthPercentage(Health / GetMaxHealth());
	}

	// Death
	if (!IsAlive() && !AbilitySystemComponent->HasMatchingGameplayTag(DeadTag))
	{
		Die();
	}
}
```

5. Vihollisen Blueprint-luokkaan voi lisätä valmiin Event-funktion joka hahmon tuhoutuessa luo uuden Actor-luokan. Tässä tapauksessa haluan että vihollinen luo kolikon tuhoutuessaan (kuva 115). 

![dfdfdfde](https://user-images.githubusercontent.com/55107172/155840974-ed649308-208d-4a42-88c7-4bc116221ecb.PNG)

Kuva 115. Vihollinen pudottaa kolikon jonka voi nostaa.

6. PickUp-kykyyn pitää vielä lisätä mitä tapahtuu kun kolikon nostaa (kuva 116).

![image](https://user-images.githubusercontent.com/55107172/155842671-7480d87e-9018-416e-9815-f6647105e724.png)

Kuva 116. GA_PickUp // Jos poimittava esine ei ole miekka, kutsutaan AddGoldToTarget-funktiota.
