## 1. Git: stash

Lue [http://git-scm.com/book/en/Git-Tools-Stashing](http://git-scm.com/book/en/Git-Tools-Stashing) kohtaan Un-applying a Stash asti.

Oletetaan että olet repositoriossa, jossa on ainakin kaksi branchia: master ja joku toinen (kutsutaan sitä tässä nimellä __toinen__).

* ollessasi master-branchissa tee muutoksia, joita lisäät staging-alueelle ja joitain muutoksia joita et vielä "äddää"
* pomosi käskee sinua välittömästi tekemään pari muutosta branchiin __toinen__. Et kuitenkaan halua vielä comittoida masterissa olevia muutoksia
* jos siirryt branchiin __toinen__ tekemättä comittia, tulee hirveä sotku, sillä muutokset pysyvät muutoksina toisessakin branchissa
* stashays pelastaa tästä tilanteesta, eli stashaa masterissa olevat muutoset
  * kokeile ennen ja jälkeen stash-komennon komentoa <code>git status</code>
* siirry branchiin toinen, tee sinne joku muutos jonka committaat
* palaa jälleen masteriin
* palauta stashatyt muutokset komennolla <code>git stash apply</code>
  * varmista että muutokset palasivat
  * jos staging-alueelle jo lisätty muutos ei palaa staging-alueelle, lisää se sinne uudelleen

## 2. git: vahingossa tuhotun tiedoston palautus

* katsotaan nyt miten voimme palauttaa jonkun menneisyydessä olevan tilanteen uudelleen voimaan
* tee tiedosto xxx, lisää ja committaa se
* poista tiedosto ja committaa
* tee jotain muutoksia johonkin tiedostoon ja committaa
* historiasi näyttää seuraavalta

<pre>
(1) - (2) - (3)
</pre>
    
* Nykyhetki eli HEAD on (3). Commitissa (1) tiedosto xxx on olemassa, nykyhetkellä ja (2):ssa xxx:ää ei ole.
  * huom: komennolla <code>gitk</code> voit tutkia historiaa
* haluamme palauttaa tiedoston
* selvitä sen commitin id, jossa tiedosto vielä on olemassa, tämä onnistuu gitk:lla tai <code>git log</code> -komennolla
* anna komento <code>git checkout 3290b03cea08af987ee7ea57bb98a4886b97efe0 -- xxx</code> missä pitkä merkkijono on siis kyseisen commitin id
  * varmista että tiedosto on ilmestynyt staging-alueelle komennolla <code>git status</code>
* tee commit
* xxx on palannut!
* HUOM: koko id:tä ei komennossa tarvitse antaa, riittää antaa alusta niin monta merkkiä, että niiden perusteella id voidaan päätellä yksikäsitteisesti repositoriosi historiassa

##3-10 (3-8 pistettä) Webissä toimiva uutislukija ja Continuous deployment pipeline

Tehtävänä on toteuttaa [Spark-sovelluskehysen](http://sparkjava.com/) avulla [uutislukijasta](https://github.com/hy-ohtu/UutisLukija) webissä toimiva versio. Ohjelma voi näyttää esimerkiksi seuraavalta https://spark-testi.herokuapp.com/

Ei haittaa vaikka et olisi tehnyt elämäsi aikana vielä yhtään web-sovellusta, Spark on hyvin yksinkertainen ja itse ohjelma ei vaadi kovin montaa riviä koodia.

Ohjelmoinnin sijaan pääpaino tehtävässä on konfiguroinnilla. Tehtävässä tulee toteuttaa [continuous deployment pipeline](http://martinfowler.com/bliki/DeploymentPipeline.html), jonka avulla jokainen testit läpäisevä githubiin pushattu versio deployataan automaattisesti [herokuun](https://www.heroku.com/)

Automatisoidun testauksen tulee olla kattavaa, rivikattavuudeltaan mielellään vähintään 90%. Pelkkä automatisoitu yksikkötestaaminen ei riitä, ohjelmaa tulee testata myös selaimen tasolla (katso viheitä testaamiseen [täältä](https://github.com/hy-ohtu/ohtu2015/wiki/Laskari-4-haastava#vihjeit%C3%A4)). Ohjelman testiraportin pitää olla nähtävissä Coverallsissa. Travis- ja Coveralls-badget tulee olla näkyvillä projektin repositorion readmessa. Readmesta tulee myös löytyä linkki ohjelman herokuun deployattuun versioon.

Palauta tehtävä laittamalla palautelomakkeen kommenttiosaan linkki ohjelman repositorioon. 

Tehtävä voi olla osin haastava, kysy apua jos juutut. Muista kuitenkin lukea ensin [http://sparkjava.com/](http://sparkjava.com/) documentation ja tutorial.

**Rastien määrä**
* Kaikki toimii, testit olemassa ja raportit coverallsissa 8 rastia
* ei coverallsia -1 rasti
* ei testejä -2 rastia
* alhainen testikattavuus -1 rasti
* travis ei toimi -3 rastia

### Vihjeitä:
* Ohjeita selaimen tasolla testaamiseen löytyy [täältä](https://www.learnhowtoprogram.com/lessons/integration-testing-with-fluentlenium-tuesday-homework), katso myös [tämä](https://groups.google.com/forum/#!topic/sparkjava/FO80wrFZoCQ).
* Jos et tehnyt viikon 1 viimeistä tehtävää, voit ottaa Travis-konfiguraatioon mallia [tästä](https://github.com/hy-ohtu/UutisLukija).
* heroku suorittaa projektiasi antamalla juurihakemistossa komennon <code>java -jar ./target/jartiedostonnimi.jar </code> sen jälkeen kun on generoitu jar komennolla <code>maven assembly:assembly</code>. Ennen deployasta herokuun kannattaa kokeilla että sama toimii lokaalisti!
* suorita deployaaminen travisista maven-pluginin avulla suorittamalla onnistuneen tiestien suorituksen jälkeen komento <code>mvn heroku:deploy</code>
* jotta travis pystyisi deployaamaan sovelluksesi herokuun, on sille määriteltävä _HEROKU_API_KEY_ komentoriviparametrina, ks ohje komentoriviparametrin määrittelemiseen [täältä](http://docs.travis-ci.com/user/environment-variables/)

## tehtävien kirjaaminen palautetuksi

tehtävien kirjaus:

* Kirjaa tekemäsi tehtävät [tänne](https://ohtustats-s2015.herokuapp.com/courses/1) 
  * huom: tehtävien palautuksen deadline on ma 28.9. klo 23.59

palaute tehtävistä:

* Lisää viikon 1 tehtävässä 11 forkaamasi repositorion omalla nimelläsi olevaan hakemistoon tiedosto nimeltä viikko4
* tee viime viikon tehtävän tapaan pull-request
  * anna tehtävistä palautetta avautuvaan lomakkeeseen
  * huom: jos teet tehtävät alkuviikosta, voi olla, että edellistä pull-requestiasi ei ole vielä ehditty hyväksyä ja et pääse vielä tekemään uutta requestia