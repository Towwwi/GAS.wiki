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


