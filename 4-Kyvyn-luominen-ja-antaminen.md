Tässä osiossa käydään läpi miten luodaan yksinkertainen kyky ja miten se annetaan pelihahmon käyttöön. Tavoitteena on luoda kyky joka lentää ilmassa ja tekee vahinkoa osuttuaan. Kyvyllä on myös rauhoittumisaika (Cooldown)-efekti, tunniste, vahinko määrä ja visuaalinen toteutus.

### 4.1 Pelihahmon kykyjen aktivoiminen

Kyvyistä ja iskuista ei ole paljoa iloa, jos niitä ei pysty aktivoimaan. Luodaan actorille Plane-alusta ja BoxCollision-alue.

1. Luodaan GamePlayAbilityBase niminen C++-luokka, joka periytyy GameplayAbility-luokasta (Kuva 47). Tähän luokkaan lisätään myöhemmin tarvittavia enumeraatioita, ominaisuuksia ja tunnisteita. C++-luokasta tehdään Blueprint, josta kaikki pelin kyvyt periytyvät.

Kuva 47. GameplayAbilityBase C++-luokka.



### 4.2 Ensimmäinen pelihahmon kyky