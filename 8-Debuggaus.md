Tässä osiossa katsotaan miten GAS:ia pystyy debuggaamaan. Tavoitteena on oppia tunnistamaan GAS:in ongelmia ja käyttää hyväksi debuggeria.

## 8.1 Debugger ja kykyjen debuggaus

### 1. Kykyä ei pysty aktivoimaan näppäimellä.
Kyvyn GameplayAbility-blueprintistä kannattaa tarkistaa että kyvylle on annettu sopiva AbilityID ja InputID. C++ tiedostossa määritellyt kykyjen Input-enumeraatiot pitää olla täysin samat kuin Unreal Enginen Input-asetuksissa. Kannattaa tarkistaa myös onko hahmon blueprintille annettu kyseistä kykyä. Debuggerilla pystyy katsomaan mitä kykyjä on käynnissä. Käynnissä oleva kyky mahdollisesti estää uusien kykyjen aktivoitumisen.

### 2. Kyky ei ota vastaan projektiilin GameplayEvent-tapahtumaa
Kaikki kyvyn Wait-funktiot sammuvat kun kyky sammuu. Kannattaa tarkistaa onko kyky enää käynnissä kun projektiili osuu kohteeseen esimerkiksi, poistamalla kyvyn EndAbility-funktiota väliaikaisesti. 
