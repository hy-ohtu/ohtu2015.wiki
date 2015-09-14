###Samoja tehtäviä kuin peruslaskareissa ovat tehtävät 1-4!

## 1. Riippuvuuksien injektointi: Verkkokauppa

##Esitietovaatimukset: Verkkokauppa-sarjassa ei esitietovaatimuksia

Repositorion [https://github.com/mluukkai/ohtu2015/](https://github.com/mluukkai/ohtu2015/) hakemistossa viikko2/Verkkokauppa1 on yksinkertaisen verkkokaupan ohjelmakoodi

* tutustu koodiin, piirrä luokkakaavio ohjelman rakenteesta
* ohjelman luokista <code>Pankki</code>, <code>Varasto</code>, <code>Viitegeneraattori</code> ja <code>Kirjanpito</code> ovat sellaisia, että niistä on tarkoitus olla olemassa vain yksi olio. Tälläisiä ainutkertaisia olioita sanotaan **singletoneiksi**. Koodissa singletonit ovat toteutettu "klassisella tavalla"
  * Singleton on [GoF-kirjan](http://www.amazon.com/Design-Patterns-Elements-Reusable-Object-Oriented/dp/0201633612/ref=pd_bxgy_b_text_y) yksi alkuperäisistä suunnittelumalleista, lue lisää singletoneista esim. [täältä](http://www.oodesign.com/singleton-pattern.html)
  * Singleton ei ole erinäisistä syistä enää oikein muodissa, ja korvaamme sen seuraavassa tehtävässä
    
* kuten huomaamme, on koodissa toivottoman paljon konkreettisia riippuvuuksia:
  * Varasto --> Kirjanpito
  * Pankki --> Kirjanpito
  * Kauppa --> Pankki
  * Kauppa --> Viitegeneraatori
  * Kauppa --> Varasto
* Pura luokan <code>Kauppa</code> konkreettiset riippuvuudet rajapintojen avulla
  * *HUOM:* NetBeansissa on automaattinen refaktorointiominaisuus, jonka avulla luokasta saa helposti generoitua rajapinnan, jolla on samat metodit kuin luokalla. Klikkaa luokan kohdalla hiiren oikeaa nappia, valitse refactor ja "extract interface"
  * muut riippuvuudet jätetään vielä
   
* Määrittele luokalle sopiva konstruktori, jotta voit injektoida riippuvuudet, konstruktorin parametrien tulee olla tyypiltään **rajapintoja**
* Muokkaa pääohjelmasi seuraavaan tyyliin:

``` java
Kauppa kauppa = new Kauppa(Varasto.getInstance(), Pankki.getInstance(), Viitegeneraattori.getInstance() );
```

## 2. Ei enää singletoneja verkkokaupassa

* singleton-suunnittelumallia pidetään osittain ongelmallisena, poistammekin edellisestä tehtävästä singletonit
  * katso esim. [http://blogs.msdn.com/b/scottdensmore/archive/2004/05/25/140827.aspx](http://blogs.msdn.com/b/scottdensmore/archive/2004/05/25/140827.aspx)
* **poista** kaikista luokista <code>getInstance</code>-metodit ja staattinen <code>instance</code>-muuttuja
  * joudut muuttamaan luokilla olevat private-konstruktorit julkisiksi
* poista rajapintojen ja dependency injektionin avulla edellisen tehtävän jäljiltä jääneet riippuvuudet, eli
  * Varasto --> Kirjanpito
  * Pankki --> Kirjanpito
* Muokkaa pääohjelmasi vastaamaan uutta tilannetta, eli suunilleen muotoon:

``` java
Kirjanpito kirjanpito      = new Kirjanpito();
Varasto varasto            = new Varasto(kirjanpito);
Pankki pankki              = new Pankki(kirjanpito);
Viitegeneraattori viitegen = new Viitegeneraattori();
Kauppa kauppa              = new Kauppa(varasto, pankki, viitegen);
```

Kuten huomaamme, alkaa kaupan konfigurointi olla aika vaivalloista...

## 3 Verkkokauppa siistiksi

Spring tarjoaa pelastuksen käsillä olevaan tilanteeseen.

Lue nyt [sivu](https://github.com/mluukkai/ohtu2015/blob/master/web/riippuvuuksien_injektointi.md) Riippuvuuksien-injektointi kohdasta [Dependency injection Spring-sovelluskehyksessä](https://github.com/mluukkai/ohtu2015/blob/master/web/riippuvuuksien_injektointi.md#dependency-injection-spring-sovelluskehyksess%C3%A4) loppuun asti

*  projektiin on konfiguroitu valmiiksi springin tarvitsemat riippuvuudet, konfiguraatiotiedosto <code>spring-context.xml</code> löytyy hakemiston _src/main/resources_ alta (NetBeansissa tämä löytyy kohdan Other Sources -alta)
  * *HUOM* mahdolliset virheilmoitukset __"org.springframework... package does not exist"__ katoavat kun buildaat projektin ensimmäisen kerran!
* ota mallia tehtävän 1 ohjeesta ja konfiguroi verkkokauppa Springin xml-muotoista konfiguraatiota siten, että kauppa-olion luominen onnistuu Springin avulla seuraavasti:

``` java
public static void main(String[] args) {
    ApplicationContext ctx = new FileSystemXmlApplicationContext("src/main/resources/spring-context.xml");
 
    Kauppa kauppa = ctx.getBean(Kauppa.class);
    //...
}
```

Kannattanee edetä tehtävässä pienin askelin siirtäen yksi luokka kerrallaan Springin hallinnoinnin alle


## 4. Verkkokauppa siistiksi annotaatioilla

* HUOM: älä tee tätä edellisen tehtävän päälle, tee projektista kopio
* tai tee se erilliseen branchiin:
  * lue kohta branches osoitteesta http://www.ralfebert.de/tutorials/git/
  * tee tälle tehtävälle branch "annotaatiot"
  * jotta joku muu branch kuin master (eli "pääbranch") saadaan githubiin, tulee push-komennon olla muodossa git push origin <branchin-nimi>
  * palaamme brancheihin tarkemmin ensi viikon tehtävissä

* muuta edellistä tehtävää siten, että konfigurointi tapahtuu annotaatioiden <code>@Component</code> ja <code>@Autowired</code> avulla
* huom: 
  * tehtävää ei välttämättä kannata tehdä yhtenä isona askeleena, saattaa olla viistasta muuttaa luokka kerrallaan xml-konfiguraatiosta annotaatiokonfiguroiduksi
  * virheilmoitukset eivät ole noviisille selkeimpiä mahdollisa
  * muista määritellä <code>@Component</code> kaikkiin edellisessä tehtävässä xml:ssä määriteltyihin luokkiin
  * muista laittaa <code>@Autowired</code> jokaiseen luokkaan, jolla on riippuvuuksia


##5 Git tägit

* Lue http://git-scm.com/book/en/Git-Basics-Tagging 
* Forkkaa https://github.com/hy-ohtu/HackerNewsUutiset. Repositorio on tällä hetkellä kelvottomassa kunnossa, Uutinen.java tiedostoja on nimittäin kaksi. Poista forkistasi tarpeeton tiedosto.
* Tee nykyiseen tilanteeseen tägi nimellä valmisjulkaisu
* Tee edelliseen commitiin tägi nimellä huonolaatu

Huom. Tagit eivät mene automaattisesti etärepositorioihin. Pushaa koodisi githubiin siten, että myös tagit siirtyvät mukana. Katso ohje [täältä](http://git-scm.com/book/en/Git-Basics-Tagging#Sharing-Tags)

* Pushaa muutoksesi sekä tee pull request. Ensimmäinen PR hyväksytään repoon muutokseksi

## 6. Git: monta etärepositorioa

Tehtävässä oletetaan, että sinulla on 2 repositoria GitHub:issa. Käytetään niistä nimiä A ja B

* kloonaa A koneellesi
* liitä B paikalliselle koneelle kloonaamaasi repositorioon etärepositorioksi
  * katso ohje [http://git-scm.com/book/en/Git-Basics-Working-with-Remotes](http://git-scm.com/book/en/Git-Basics-Working-with-Remotes)
* nyt paikallisella repositoriollasi on kaksi remotea A (nimellä origin) ja B (määrittelemälläsi nimellä)
  * tarkista komennolla git remote -v että näin todellakin on
* pullaa B:n master-haaran sisältö paikalliseen repositorioon (komennolla <code>git pull beelleantamasinimi master</code>)
  * pullaus siis aiheuttaa sen, että etärepositorin master-haara mergetään lokaalin repositorion masteriin, tämä voi aiheuttaa konfliktin, jos, niin ratkaise konflikti!
* pushaa paikallisen repositorion sisältö A:han eli originiin

jatketaan edellistä

* liitä paikalliseen repositorioosi (edellisen tehtävän A) remoteksi repositorio `git://github.com/mluukkai/ohtu2015.git` esim. nimellä ohtu
* ei pullata ohtu-repossa olevaa tavaraa lokaaliin, vaan tehdään sille oma träkkäävä branchi:
  * anna komennot <code>git fetch ohtu</code> ja <code>git checkout -b ohtu-lokaali ohtu/master</code>
  * varmista komennolla <code>git branch</code> että branchi (nimeltä ohtu-lokaali) syntyi ja että olet branchissa
  * tee komento <code>ls</code> niin näet, että olet todellakin ohtu-repon lokaalissa kopiossa
* siirretään (tai otetaan mukaan, alkuperäinen ei häviä) ohtu-lokaali:n hakemisto viikko2 paikallisen repon masteriin:
  * palaa master-branchiin komennolla <code>git checkout master</code>
  * liitä branchin ohtu-lokaali hakemisto viikko2 masteriin komennolla <code>git checkout ohtu-lokaali viikko2</code>      
  * varmista että hakemisto on nyt staging-alueella komennolla <code>git status</code>
  * committaa
  * nyt sait siirrettyä sopivan osan toisen etärepositorion tavarasta lokaaliin repositorioon!
* pushaa lokaalin repositorion sisältö sekä originiin että B:hen

##7 Git cherrypick & NetBeans Refactor 
## Esitietovaatimukset: osaat käyttää git log -komentoa 

* Lue http://git-scm.com/docs/git-cherry-pick
* cherry-pickillä saa siis haettua tiettyjen commitien muutoksia nykyiseen tilanteeseen 

Tee tehtävän 5 HackerNews -repoon uusi branchi ja siirry siihen. 
* Lisää repoon System.out.println("") -rivejä joita ei todellakaan haluta tuotantovalmiiseen softaan lopulta. 
* Committaa
* Avaa NetBeansilla HTTPClient -luokka (sama kuin https://github.com/hy-ohtu/HackerNewsUutiset/blob/master/src/main/java/com/mycompany/hackernewsuutiset/HTTPClient.java). 
* Harjoitellaan NB:n metodien refaktorointia, callURL -metodi on nimittäin aika pitkä. Maalaa jokin alue jonka mielestäsi voisi eristää omaan metodiinsa (esimerkiksi if-lause), paina oikealla näppäimellä ja valitse Refactor -> Introduce -> Method. 
* Committaa
* Poista kaikki tässä tehtävässä tekemäsi muutokset manuaalisesti. Siis sekä System.out.println -rivit että metodin refaktorointi. 
* Committaa 
* Nyt kuitenkin haluaisit refaktoroinnin takaisin koska se oli hyväksi softalle, mutta et halua System.out.println -rivejä. 
* Cherry-pick auttaa, cherry-pickaa siis commit joka sisältää refaktorointimuutoksen. 
* Jos tuli konflikti, ratkaise se. Tarkista vielä, että cherry-pickisi toi ainoastaan refaktorointimuutoksen takaisin. 
* Cherry-pickaa refaktorointicommit myös masteriin

Tee Pull Request refaktorointimuutoksesta. Kaikki repoon liian paljon konflikteja aiheuttamattomat, aikaisemmin tekemättömät refaktoroinnit hyväksytään. 

##8 Versionhallinnan sisäinen toiminta

Ohjelmistokehittäjän yleissivistykseen kuuluu myös tietää, miten git toimii sisäiseltä rakenteeltaan. Lue https://git-scm.com/book/en/v2/Git-Internals-Git-Objects. 

Git on melko monimutkainen joten emme ota suoraan mallia siitä, vaan koodaamme oman yksinkertaisemman  OhtuVersionhallinta -ohjelman. Ohjelmointikieli on vapaa ja speksit ovat: 

* <code>ohtuv init</code> luo .ohtuv -kansion nykyiseen kansioon jos sitä ei ole 
* <code>ohtuv save tiedostonnimi</code> tallentaa tiedostosta kopion .ohtuv -kansioon. Tiedostolle annetaan nimeksi timestamp ja tiedostonnimi yhdistettynä tyyliin "6.9.2015.15:34.ekatiedosto". Jos nykyisessä hakemistossa ei ole .ohtuv -kansiota, ohjelma lähtee hakemaan ylähakemistoista kansiota ja tallentaa kopion ensimmäisenä löytyvään. Jos .ohtuv -kansiota ei löydy edes juuresta, ohjelma ilmoittaa ettei löytänyt ohtuv -repositoriota. 
* esimerkiksi <code>ohtuv restore 6.9.2015 ekatiedosto</code> palauttaa 6.9.2015.15:34.ekatiedosto -tiedoston nykyiseksi ekatiedostoksi. Jos päivältä 6.9.2015 on useita eri kopioita, ohjelma listaa jokaisen niistä nimen ja pyytää käyttäjää spesifioimaan tarkemmin. 

Tee forkattuun ohtu2015 -repoosi kansio viikko2 ja lisää ohjelmasi koodit sinne.

## 9. Coveralls

[Coveralls](https://coveralls.io/) on raportointityökalu joka on yhteensopiva Travisin kanssa. 

Tämä tehtävä vaatii että sinulla on forkattu https://github.com/hy-ohtu/UutisLukija ja sille pystytetty Travis-CI, tee siis edellisen viikon tehtävä 10 jos ei ole. 

Nyt konffaamme Uutislukijalle Coveralls -raporttityökalun. Kirjaudu sisään github-tunnuksillasi. Seuraa coverallsin ohjeita niin, että lopulta Uutislukijan sivusi näyttää [tältä](http://i.imgur.com/TuuPkiO.png?1) mutta hieman tyhjemmältä. Älä siis jätä sivua "There have been no builds for this repo." -tilaan. 

Konfiguroi Uutislukijan README näyttämään coverallsin README -badge, markdown-tägi löytyy edellisen kuvan oikealta laidalta. 

##10 Johdantoa lisensseihin

Open Source Initiative on voittoa tuottamaton organisaatio, joka perustettiin vuonna 1998 muinaisen Netscape Communicatorin lähdekoodin julkaisun innoittamana viralliseksi avoimen lähdekoodin asioita ajavaksi organisaatioksi. OSI on aktiivisesti osallistunut avoimen lähdekoodin yhteisön rakennukseen, julkiseen näkyvyyteen sekä koulutukseen. 

Lue http://opensource.org/faq ja http://opensource.org/docs/osd. Määrittele 1 lauseella jokainen termeistä: 
* copyleft
* contributor agreement
* public domain
* permissive open source licence

Sekä vastaa kysymykseen: kun olet löytänyt sopivan lisenssin, mitä teet kun haluat julkaista koodisi sillä? 

Lisää tiedosto forkatun ohtu2015 -reposi kansioon viikko2. 

##11 Lisenssit

[Tmc-netbeans](https://github.com/testmycode/tmc-netbeans) on epäyhteensopiva [eclipsen](https://eclipse.org/legal/eplfaq.php) kanssa. Miksi? Kirjoita syy tiedostoon ja lisää se ohtu2015 -reposi viikko2-kansioon. 

Huom. tehtävä on haastava. Jos tuntuu ettet pääse alkuun, kysy neuvoa IRC-kanavalta #ohtu2015

## tehtävien kirjaaminen palautetuksi

tehtävien kirjaus:

* Kirjaa tekemäsi tehtävät [tänne](https://ohtustats-s2015.herokuapp.com/) 
  * huom: tehtävien palautuksen deadline on ma 14.9. klo 23.59

palaute tehtävistä:

* Lisää viikon 1 tehtävässä 11 forkaamasi repositorion omalla nimelläsi olevaan hakemistoon tiedosto nimeltä viikko2
* tee viime viikon tehtävän tapaan pull-request
  * anna tehtävistä palautetta avautuvaan lomakkeeseen
  * huom: jos teeh tehtävät alkuviikosta, voi olla, että edellistä pull-requestiasi ei ole vielä ehditty hyväksyä ja et pääse vielä tekemään uutta requestia