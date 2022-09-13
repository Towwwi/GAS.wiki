Tässä osiossa katsotaan miten GAS:ia pystyy debuggaamaan. Tavoitteena on oppia tunnistamaan GAS:in ongelmia ja käyttää hyväksi debuggeria.

## 8.1 Debugger ja kykyjen debuggaus

GAS:n debuggaustyökalu aukeaa kirjoittamalla editorin konsoliin "showdebug abilitysystem". Kirjoittamalla konsoliin "AbilitySystem.Debug.NextCategor" voi vaihtaa debuggaustyökalun sivua (kuva 117).

![image](https://user-images.githubusercontent.com/55107172/158522440-6ead1941-662b-4d55-b66b-d1a3731fcb4b.png)

Kuva 117. Showdebug abilitysystem

Katsomalla vihollista ja painamalla (')-näppäintä voi myös avata Apostrophe-debuggerin. NumPad3-näppäimellä aukeaa Ability-debugger, josta näkee hyödyllistä tietoa esimerkiksi, aktiiviset tunnisteet, efektit ja kyvyt (kuva 118).

![image](https://user-images.githubusercontent.com/55107172/158523092-7cd997c5-dfe1-48db-8836-774388168138.png)

Kuva 118. Apostrophe-AbilityDebugger

Jos ongelmia tulee, kannattaa debuggereista tarkastaa ensiksi, onko hahmolla käytössä tarvittavat attribuutit ja kyvyt. Monesti kun kyky on luotu, ei sitä muista antaa hahmolle käyttöön tai hahmolla on jäänyt joku kyky päälle, mikä estää muiden kykyjen aktivoimisen. Debuggeria katsomalla näkeekin nopeasti, mikä haluttu asia pelihahmolta puuttuu ja mitä sillä on käytössä. Puutteen löydyttyä voi lähteä selvittämään miksi hahmo ei saavuta haluttua efektiä, tagiä tai toimintoa. Debugger on hyödyllinen työkalu ja sitä kannattaa katsoa useasti kykyjä käyttäessä.
