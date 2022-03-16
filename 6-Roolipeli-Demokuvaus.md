Tässä osiossa on tarkoitus käydä läpi luotavan demon tavoitteet ja toteutukset. Tavoitteena on saada käsitys millainen demosta olisi tavoitteena tulla ja mitä siinnä käydään/ei käydä läpi.

## 6.1 Roolipeli-demo kuvaus

Roolipeli-Demo on erillinen projekti missä toteutan pelattavan pelin hyödyntäen GAS-liitännäistä. Tavoitteena on jatkaa luotua GAS-pohjaa eteenpäin ja tarkastella miten siitä voi luoda pelattavan pelin. Teemana on keskiaikaan sijoittuva roolipeli jossa on taikuutta ja fantasia-olentoja. Käytän projektissa ilmaisia ja maksettuja animaatioita ja malleja, joten sitä ei saa jakaa. Näytän kuitenkin pelimekaniikkojen idean ja niiden toteutukset. 
Valmiista demosta tulee Youtube-video, josta näkee sen toimintoja. Pelistä ei ole tarkoitus tulla valmis, vaan ideana on näyttää miten GAS:n käyttöä voisi jatkaa pelin toteuttamiseen. Toiminnot on suunniteltu moninpelille, mutta moninpeli-toteutukset eivät ole optimaalisia, eivätkä valmiita julkaistavaksi.

Demo pitää sisällään ainakin nämä asiat:

- Yksinkertainen UI joka käyttää GAS:n kykyjä ja attribuutteja.
- Uusia GAS:n funktiota ja esimerkkejä. 
- Elämäpistepalkki vihollisille sekä pelihahmolle.
- Mana-palkki pelihahmolle.
- Vihollisille yksinkertainen tekoäly joka pitää sisällään liikkumisen, kykyjen käyttämisen, hyökkäämisen ja taistelemisen.
- Pari monimutkaisempaa kykyä.
- Eritasoisia vihollisia mitä kukistaa.
- Visuaalisia parannuksia.

RPG-peleissä taistelutyylejä on monenlaisia. Minun demossani vihollinen pitää kukistaa ennen kuin se kukistaa sinut ja tämä toteutuu miekkailun, väistelyn ja taikuuden avulla. Viholliset ovat sijoitettuna kartalle eri paikkoihin ja ne hyökkäävät pelaajan havaittuaan. Vihollisia voi olla kimpussa kerralla useampikin.

Kun pelaaja tai vihollinen iskee, pitää toteuttaa jonkinlainen tapa tarkastaa, osuuko ase tai isku kohteeseen/kohteisiin. Osuessa kohteen elämäpisteet vähentyvät ja samalla siihen pystyy määritellä muun valitun ominaisuuden, esimerkiksi myrkytyksen. Iskun voi tähdätä huti tai sen pystyy väistämään. Iskut maksavat manaa ja tuottavat erimäärän vahinkoa. Joitakin iskuja voi myös käyttää nopeammin uudestaan kuin toisia. 

Aikaa on rajatusti ja tuotan demo:n yksin, joten pelitoimintoihin jää puutteita. Tavoitteeni on kuitenkin saada demosta pelattavan näköinen toteutus, josta näkee helposti mahdollisuuksia jatkaa valmiin pelin tuottamista.