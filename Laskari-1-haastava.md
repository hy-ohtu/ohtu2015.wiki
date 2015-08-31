## Tehtävien palautuksen deadline ma 7.9 klo 23:59 

## Miten viikon 1 tehtävät palautetaan?

GitHubin, Jenkinsin ja lopussa olevan "palautuslomakkeen" avulla! Eli teet kaiken mitä alla sanotaan, se riittää, kenellekään ei tarvitse näyttää mitään.

Tämän viikon tehtävät ovat lähes luennoista riippumattomia, luentomateriaalista ei tehtäviin ole apua, kaikki tarvittava materiaali on linkitettetty tehtävien yhteyteen

## Oletetut esitiedot git-tehtäviin
* Repositorion lisääminen gitiin
* Tiedostojen lisääminen staging -alueelle, committaus, pushaus, pullaus
* Monen kloonin käsittely (ei kuitenkaan vielä konfliktien mergeys)
* .gitignore -tiedoston toiminta ja sen käyttö
* Branchien perusteet 

##1 Gitin perusteet ja .gitignore kertaus
* Luo account githubiin, jos sinulla ei jo ole. Hae akateemista tunnusta https://github.com/edu , tämän viikon repositorion täytyy kuitenkin olla julkinen. 

* Luo paikalliselle koneellesi SSH -avain ja lisää se githubiin. SSH -avaimen luomisesta lisää täällä: http://www.cs.helsinki.fi/group/kuje/compfac/ssh_avain.html . 

* Konfiguroi nimesi ja emailisi gitiin, jos et ole jo sitä tehnyt. 

* Luo repositorio nimeltä ohtu-viikko1, ja kloonaa se koneellesi. 

* Tee .gitignore-tiedosto, jossa määrittelet että repositorion juurihakemistossa olevat tiedostot joiden pääte on xxx ja hakemisto jonka nimi on target ignoroidaan. Tee repositorioosi xxx -päätteinen tiedosto sekä target -hakemisto joka sisältää jotain. Varmista että gitignore toimii. 

##2 Konflikti brancheissa 
Jos et tiedä mitä branchit ovat, lue ja opettele niiden perusteet esimerkiksi täältä https://we.riseup.net/debian/git-development-howto . 

tee paikalliseen git-repoon seuraavat

* lisää master-branchiin tiedosto tarkea.txt, kirjota sinne muutama rivi tekstiä ja committaa
* tee uusi branchi toka, editoi tiedoston tarkea.txt loppua ja committaa
* mene takaisin master-branchiin, editoi tiedoston tarkea.txt alkua ja committaa
* mergeä branchin toka sisältö masteriin
* katso tiedoston tarkea.txt-sisältöä, sen pitäisi sisältää nyt molemmissa brancheissa tehdyt muutokset
* huom: jo tässä vaiheessa saattaa syntyä konflikti jos olet vahingossa muuttanut merkkejä väärästä kohtaa tiedostoa! Toimi tällöin ao. ohjeen mukaan.
* lisää jotain tiedoston loppuun ja committaa
* siirry branchiin toka
* lisää jotain tiedoston tarkea.txt loppuun ja committaa
* mergeä branchin master sisältö branchiin toka
* nyt pitäisi aiheutua konflikti
* ratkaise konflikti:
* editoi tiedoston tarkea.txt sisältö haluamaksesi
ja toimi em. artikkelien ohjeen mukaan eli lisää konfliktoinut tiedosto staging-alueelle ja committoi

##3 Mergetool

Konfliktien ratkaisuun voi ja ehkä kannattaakin käyttää gitin **mergetool**-komentoa, ks http://git-scm.com/docs/git-mergetool 

Konfliktitilanteessa suoritettu komento `git mergetool` avaa mergetyökaluksi määritellyn ulkoisen sovelluksen. Mergetyökalu tarjoavaa konflikteja enemmän tai vähemmän havainnollistavan näkymän mergettäviin haaroihin ja helpottavat näin konfliktien ratkaisua.

Erilaisia mergetyökaluja on olemassa suuri määrä. Osa työkaluista on tekstuaalisia ja osa graafisia, esim. laitoksen koneille on oletusarvoisesti asennettu seuraavat: _tortoisemerge, emerge_ ja  _vimdiff_ 

Seuraavassa p4mergetool:

![](https://www.evernote.com/shard/s417/sh/a00d8012-e04c-4640-b53f-487574b5d96e/00e815e2175bf0d071c46462b98e0fa5/deep/0/Menubar-and-tarkea.txt.png)

* aiheuta uusi konflikti
* asenna koneellesi joku mergetyökalu tai käytä jotain olemassa olevaa 

##4 Träkkäävät branchit

Sivulla http://git-scm.com/book/en/v2/Git-Branching-Remote-Branches on tietoa remote brancheista. 

branch githubiin:

* lisää tehtävien palauttamiseen käyttämäsi GitHub-reposition paikalliseen kopioon branchit haara1 ja haara2
* mene branchiin haara1, lisää sinne tiedosto haara1.txt ja committaa
* mene branchiin haara2, lisää sinne tiedosto haara2.txt ja committaa
* pushaa uudet branchit GitHubiin
* tarkastele GitHub-repositoria selaimella, varmista että branchit syntyvät ja niillä on haluttu sisältö

kloonaa GitHub-repositoriosta koneellesi toinen kopio

* kuten huomaat, eivät branchit tule kloonattuun kopioon
* tee paikalliseen kopioon branch joka "träkkää" GitHub:issa olevan projektisi branchia haara1 (ks. * http://git-scm.com/book/en/Git-Branching-Remote-Branches kohta Tracking Branches)
* lisää "träkkäävään" branchiin joku tiedosto, committaa ja pushaa branchi GitHubiin
* tarkastele GitHub-repositoria selaimella, varmista että branchi päivittyy

mene GitHub-repon alkuperäiseen paikalliseen kopioon

* mene branchiin haara1 ja pullaa muutokset GitHub:in vastaavasta branchista
huom: koska kyseessä ei ole "träkkäävä" branchi, joudut pullaamaan komennolla git pull origin haara1
  * jos suoritat pelkästään komennon git pull komennon, antaa git vihjeen (ellei käytössäsi ole erittäin vanha versio gitistä), minkä avulla saat tehtyä branchista träkkäävän
* mene branchiin haara2, lisää sitten tiedosto, committaa ja pushaa branchi GitHubiin
* huom: koska kyseessä ei ole "träkkäävä" branchi, ei git push riitä vaan joudut määrittelemään branchin jonne push kohdistuu eli antamaan komennon git push origin haara2
  * myös tässä tapauksessa antaessasi pelkästään komennon git push, ehdottaa git komentoa, jolla saat tehtyä branchista träkkäävän

mene jälleen toiseen kopioon

* suorita komento git remote show origin
* komento kertoo 'origin':issa eli githubissa olevien branchien ja paikallisten branchien suhteen
* tee sinne GitHub:issa olevan projektisi branchia haara2 träkkäävä branch
* suorita jälleen git remote show origin, mitä muutoksia huomaat?
* tee branchiin muutoksia ja pushaa ne githubiin
huom: koska kyseessä träkkäävä branch, riittää git push
* tarkastele GitHub-repositoria selaimella, varmista että branchi päivittyy

##5 epäajantasaisen kopion pushaaminen

Demonstroidaan usein esiintyvää tilannetta, jossa epäajantasaisen repositorion pushaaminen githubissa olevaan etärepositorioon epäonnistuu.

* mene alkuperäiseen repositorion alkuperäisen kopion __master__ haaraan, tee joku muutos, commitoi ja pushaa se githubiin
* mene toisen kopion __master__-haaraan ja  tee sinne joku muutos 
* commitoi ja pushaa muutos githubiin
* kaikki ei kuitenkaan mene hyvin, seurauksena on seuraavantyylinen virheilmoitus:

<pre>
mbp-18:ohtu-viikko1-2015 mluukkai$ git push
To git@github.com:mluukkai/ohtu-viikko1-2015.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:mluukkai/ohtu-viikko1-2015.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first merge the remote changes (e.g.,
hint: 'git pull') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
mbp-18:ohtu-viikko1-2015 mluukkai$ 
</pre>

Virheen syynä on se, että githubissa oleva __master__-haara oli edellä paikallisen repositorion __master__-haaraa. Mieti ja etsi tietoa miten korjaisit asian, ja korjaa se. 


##6 Maven

## Oletetut esitiedot 
* tree -komennon käyttö 
* Mavenin peruskomentojen käyttö: clean, compile, test, install, installin generoiman jarin ajaminen, pluginin lisäys

Maven-projekti konfiguroidaan projektin juuressa olevassa pom.xml-tiedostossa.

Tutkitaan hieman repositorion [https://github.com/mluukkai/ohtu2015](https://github.com/mluukkai/ohtu2015) hakemistossa __viikko4/LoginWeb2__ olevan projektin pom.xml:in sisältöä.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
 
    <groupId>com.mycompany</groupId>
    <artifactId>LoginWeb2</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>
    <name>LoginWeb2</name>
 
    <properties>
        <spring.version>3.0.5.RELEASE</spring.version>
        <easyb.version>1.5</easyb.version>
        <slf4j.version>1.6.1</slf4j.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    <repositories>
        <repository>
            <id>JBoss Repo</id>
            <url>https://repository.jboss.org/nexus/content/repositories/releases</url>
            <name>JBoss Repo</name>
        </repository>
    </repositories>
 
    <dependencies>
        <dependency>
            <groupId>org.easyb</groupId>
            <artifactId>easyb-core</artifactId>
            <version>${easyb.version}</version>
            <scope>test</scope>
        </dependency>
 
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit-dep</artifactId>
            <version>4.10</version>
            <scope>test</scope>
        </dependency>
 
        <dependency>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-all</artifactId>
            <version>1.1</version>
            <scope>test</scope>
        </dependency>
 
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>2.13.0</version>
            <scope>compile</scope>
        </dependency>
 
        <!-- loggaus -->
 
        <dependency>
            <groupId>log4j</groupId>
            <artifactId>log4j</artifactId>
            <version>1.2.16</version>
        </dependency>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
            <version>${slf4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>jcl-over-slf4j</artifactId>
            <version>${slf4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-log4j12</artifactId>
            <version>${slf4j.version}</version>
        </dependency>
 
        <!-- servletit -->
 
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>servlet-api</artifactId>
            <version>2.5</version>
            <scope>provided</scope>
        </dependency>
 
        <dependency>
            <groupId>javax.servlet.jsp</groupId>
            <artifactId>jsp-api</artifactId>
            <version>2.1</version>
            <scope>provided</scope>
            <classifier/>
        </dependency>
 
        <dependency>
            <groupId>javax.servlet.jsp.jstl</groupId>
            <artifactId>jstl-api</artifactId>
            <version>1.2</version>
            <classifier/>
        </dependency>
 
        <!-- Spring -->
 
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-core</artifactId>
            <version>${spring.version}</version>
            <exclusions>
                <exclusion>
                    <groupId>commons-logging</groupId>
                    <artifactId>commons-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
 
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>
 
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
            <classifier/>
            <exclusions>
                <exclusion>
                    <groupId>commons-logging</groupId>
                    <artifactId>commons-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
 
        <!-- validointi -->
 
        <dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-validator</artifactId>
            <version>4.1.0.Final</version>
            <classifier/>
            <exclusions>
                <exclusion>
                    <groupId>javax.xml.bind</groupId>
                    <artifactId>jaxb-api</artifactId>
                </exclusion>
                <exclusion>
                    <groupId>com.sun.xml.bind</groupId>
                    <artifactId>jaxb-impl</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
 
        <dependency>
            <groupId>javax.validation</groupId>
            <artifactId>validation-api</artifactId>
            <version>1.0.0.GA</version>
            <classifier/>
        </dependency>
 
    </dependencies>
 
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-war-plugin</artifactId>
                <version>2.1.1</version>
            </plugin>
 
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>2.3.2</version>
                <configuration>
                    <source>1.6</source>
                    <target>1.6</target>
                    <encoding>UTF-8</encoding>
                </configuration>
            </plugin>
 
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>2.2.1</version>
                <configuration>
                    <descriptorRefs>
                        <descriptorRef>jar-with-dependencies</descriptorRef>
                    </descriptorRefs>
                </configuration>
            </plugin>
 
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-deploy-plugin</artifactId>
                <version>2.6</version>
            </plugin>
 
            <plugin>
                <groupId>org.mortbay.jetty</groupId>
                <artifactId>jetty-maven-plugin</artifactId>
                <version>7.4.2.v20110526</version>
                <configuration>
                    <stopKey>foo</stopKey>
                    <stopPort>9999</stopPort>
                    <webAppConfig>
                        <contextPath>/</contextPath>
                    </webAppConfig>
                </configuration>
 
                <executions>
                    <execution>
                        <id>start-jetty</id>
                        <phase>pre-integration-test</phase>
                        <goals>
                            <goal>run</goal>
                        </goals>
                        <configuration>
                            <scanIntervalSeconds>0</scanIntervalSeconds>
                            <daemon>true</daemon>
                        </configuration>
                    </execution>
 
                    <execution>
                        <id>stop-jetty</id>
                        <phase>post-integration-test</phase>
                        <goals>
                            <goal>stop</goal>
                        </goals>
                    </execution>
 
                </executions>
            </plugin>
 
            <plugin>
                <groupId>org.easyb</groupId>
                <artifactId>maven-easyb-plugin</artifactId>
                <version>1.4</version>
                <executions>
                    <execution>
                        <phase>integration-test</phase>
                        <goals>
                            <goal>test</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <storyType>html</storyType>
                    <storyReport>${basedir}/target/easyb/easyb-report.html
                    </storyReport>
                </configuration>
            </plugin>
 
        </plugins>
 
    </build>
</project>
```

Alussa määritellään projektin tiedot (nimi, versio.)

Kohdassa *properties* määritellään mm. alempana käytettäviä vakioita

Maven osaa ladata riippuvuuksia (eli käytännössä jar-tiedostoja) automaattisesti oletusrepositorioista. Kaikki riippuvuudet eivät kuitenkaan löydy oletusrepositorioista ja tälläisiä tilanteita varten osaan *repositories* voi määritellä vaihtoehtoisia repositorioita joista maven voi etsiä riippuvuuksia.

Riippuvuudet määritellään osassa *dependencies*

* alussa olevien riippuvuuksien (mm. easyb, junit) scope on _test_, tämä tarkoittaa että ne ovat käytössä vain testeissä
* selenium-riippuvuuden scope on _compile_, tällöin selenium on käytössä testeissä ja normaalissa koodissa
* jos ohjelmassa tarvitaan jar:eja, tulee niitä vastaavat maven-riippuvuudet kirjata dependencies-osaan, riippuvuuksia voi etsiä mm. seuraavista: [http://search.maven.org](http://search.maven.org) tai [http://mvnrepository.com/](http://mvnrepository.com/)

Osassa *build* määritellään kääntämiseen liittyvien pluginien toimintaa

* kääntämisessä määritellään käytettävän javan versiota 1.6, tämä tapahtuu maven-compiler-plugin:ia konfiguroimalla
  * jos tätä konfiguraatiota ei tehdä käyttää compiler-plugin oletusarvoista javan versiota. maven 3:ssa se on 1.6 mutta maven 2.*:ssa versio 1.3
* jetty-pluginiin liittyy enemmänkin konfiguraatioita
  * kohdan __executions__-alla määritellään, että jetty (eli sovelluksen käyttämä maven-projektiin integroitu web-palvelin) käynnistetään vaiheessa __pre-integration-test__ ja sammutetaan vaiheessa __post-integration-test__, tämä saa aikaan sen, että kun ajetaan integraatiotestejä, eli suoritetaan komento <code>mvn integration-test</code>, on jetty päällä testien ajamisen aikana
* easyb-pluginin määritellään ajavan testit __integration-test__-vaiheessa

Staattinen analyysi

* tutustu staattisen analyysin työkaluun chekstyleen ks. [http://checkstyle.sourceforge.net/](http://checkstyle.sourceforge.net/)
* checkstyleä on helppo käyttää maven-projekteissa, sillä checkstyle on valmiiksi konfiguroituna pluginina mavenissa, ks. [http://maven.apache.org/plugins/maven-checkstyle-plugin/](http://maven.apache.org/plugins/maven-checkstyle-plugin/) checkstyleä kannattaa käyttää yhdessä [http://maven.apache.org/plugins/maven-jxr-plugin/](http://maven.apache.org/plugins/maven-jxr-plugin/):n kanssa
  * jxr:n avulla checkstylen raportista pääsee klikkaamalla vastaaville sorsakoodin riveille

mene nyt johonkin valmiiseen maven-projektiisi, jos niitä ei ole niin kloonaa https://github.com/hy-ohtu/PaivanUutiset maven-repo koneellesi
* kokeile suorittaa <code>mvn jxr:jxr checkstyle:checkstyle</code>
* avaa raportti selaimella polulta __/target/site/checkstyle.html__
  * tutki raporttia
* oletusarvoisesti raportoidaan paljon kaikenlaista ja oleellinen uhkaa hukkua detaljien joukkoon

checkstylen tarkkailemien virheiden joukko on konfiguroitavissa erillisen koniguraatiotiedoston avulla
* talleta osoitteessa [https://github.com/mluukkai/ohtu2015/blob/master/viikko3/my_checks.xml](https://github.com/mluukkai/ohtu2015/blob/master/viikko3/my_checks.xml) oleva konfiguraatiotiedoston pohja __my_checks.xml__ sopivaan paikkaan, kokeile:
        <code>mvn jxr:jxr checkstyle:checkstyle -Dcheckstyle.config.location=my_checks.xml</code>       
* komennossa oleva polku olettaa että konfiguraatiotiedosto sijaitsee projektihakemiston juuressa
  * saattaa olla, että windowsissa komentoon on lisättävä pari hipsua: <code>mvn jxr:jxr checkstyle:checkstyle -D"checkstyle.config.location=my_checks.xml"</code>  
  * huom: saattaa olla, että komento ei toimi windowsilla, ongelma ehkä vaan win 8:ssa. jos näin käy, konfiguraatiotiedoston sijainnin voi määritellä pom.xml-tiedostossa seuraavasti:

```XML
<plugins>
  <!-- muut mahdolliset pluginit -->
 
  <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>2.10</version>
    <configuration>
      <configLocation>my_checks.xml</configLocation>
    </configuration>
  </plugin>
</plugins>
```

eli lisää uusi __plugin__-määrittely __plugins__-määrittelyjen sisälle. Jos __plugins__:eja ei ole, joudut lisäämään myös `<plugins>...</plugins>`-tägit. 

* tee alkuperäisestä konfiguraatiotiedostosta kopio, ja poista kopiosta kaikki elementin <code>tree walker</code> sisällä olevat tarkistukset 
* määrittele tiedostoon seuraavat säännöt (ks. available checks ja standard checks checkstylen [sivuilta](http://checkstyle.sourceforge.net/)):
  * metodien pituus max 10 riviä (tämä ja seuraavat säännöt määritellään moduulin tree walker sisälle)
  * ei yli yhtä sisäkkäisiä if:iä
  * ei sisäkkäisiä for:eja
  * koodi on oikein sisennettyä
  * syklomaattinen koodikompleksisuus korkeinaan 3 (selvitä mitä tarkoittaa!)
  * ei yli 5 rivin copy-pasteja, huom: tätä tarkastusta ei tule laittaa tree-walkerin sisälle vaan "samalle tasolle" walkerin kanssa. Tätä ei löydy enää checkstylen dokumentaatiosta, mutta se on : 

``` XML 
<module name="StrictDuplicateCode">
    <property name="min" value="tähän suurin rivimäärä joka hyväksytään"/>
</module>

```
  * tee koodiin muutoksia, jolla testaat että rikkoutuvat ehdot huomataan


##7 Yksikkötestaus ja riippuvuuksien injektointi

  NHLStatistics-ohjelman yksikkötestaus

* repositorion [https://github.com/mluukkai/ohtu2015/](https://github.com/mluukkai/ohtu2015/) hakemistossa viikko2/Ohtu-NHLStatistics1 on ohjelma, jonka avulla on mahdollista tutkia [http://nhl.com](http://nhl.com)-sivulla olevia pelaajien tilastotietoja. Kloonaa repositorio. 
* tee yksikkötestit luokalle Statistics
  * testien rivi- ja haarautumakattavuuden tulee (Statistics-luokan osalta) olla 100% (mitataan coberturalla, ks. seuraava tehtävä)
  * testit eivät saa käyttää verkkoyhteyttä

  Ohjelman rakenne on tällä hetkellä sellainen, että verkkoyhteyttä käyttämättömien yksikkötestien kirjoittaminen on vaikeaa. 
* sensijaan että luot verkosta dataa lukevan olion <code>Statistics</code>-luokan konstruktorissa, eristä riippuvuus rajapinnan avulla ja injektoi se konstruktorille, ks.
https://github.com/mluukkai/ohtu2015/blob/master/web/riippuvuuksien_injektointi.md. 
Vihje: muuta koodia niin että riippuvuuksien injektointi on mahdollista 
  * verkkoyhteyden tarpeen saat eliminoitua luomalla testiä varten rajapinnan toteuttavan "stubin", jonka sisälle kovakoodaat palautettavan pelaajalistan
  * voit luoda stubin testin sisälle anonyyminä sisäluokkana seuraavasti (koodissa oletettu että rajapinnan nimi on <code>Reader</code>):

``` java
public class StaticsticsTest {
 
    Statistics stats;
    Reader readerStub = new Reader() {
 
        public List<Player> getPlayers() {
            ArrayList<Player> players = new ArrayList<Player>();
 
            players.add(new Player("Semenko", "EDM", 4, 12));
            players.add(new Player("Lemieux", "PIT", 45, 54));
            players.add(new Player("Kurri",   "EDM", 37, 53));
            players.add(new Player("Yzerman", "DET", 42, 56));
            players.add(new Player("Gretzky", "EDM", 35, 89));
 
            return players;
        }
    };
 
    // ...
}
```



##8 Jenkins osa 1

##Oletetut esitiedot 
* Seuraavat tehtävät olettavat että olet aiemmin käyttänyt Jenkinsiä, tai että haet itsenäisesti eri kohdissa tietoa sen käytöstä 

Alkuvalmistelut:

* Suomen johtava IaaS-palvelu [UpCloud](http://fi.upcloud.com/) on tarjonnut kurssin käyttöön palvelimen Jenkinsin hostaamista varten, palvelin on osoittessa http://ohtu.jamo.io/
* luo käyttäjätunnus Jenkinsiin
* Downloadaa Jenkins Guide osoitteesta http://www.wakaleo.com/books/jenkins-the-definitive-guide ellet osaa kaikkia kohtia ulkomuistista 
  * jos et halua täyttää kaikkia lomakkeita, löytyy myös paikallinen kopio [intranetissä](https://www.cs.helsinki.fi/i/mluukkai/jenkins-the-definitive-guide.pdf)
  * tarkempia ohjeita allaoleviin tehtäviin on Jenkins Guidessa, sivuilla 21-40 tehdään periaatteessa lähes sama kuin alla

Luodaan ensimmäinen "build job" ja määritellään se kääntämään ja testaamaan OhtuVarasto -repo. Hae osoitteesta https://github.com/mluukkai/ohtu2015/blob/master/viikko1/OhtuVarasto.zip?raw=true löytyvä zipattu paketti, ja luo sille oma uusi GitHub-repositorio 

* Varmista ensin, että Jenkins on sivun autorefreshaavassa moodissa
* Luo uusi *free style software project*
  * nimeä projekti muodossa **<käyttäjätunnus>-viikko1**
* täytä lomakkeesta kohdat:
  * laita rasti kohtaan *discard old build* ja merkkaa avautuvaan laatikkoon esim 10
  * kohtaan *GitHub project* projetkin GitHub-repositorion osoite
* Source Code Management
  * valitse *git* ja aseta url 

![kuva](https://github.com/mluukkai/ohtu2015/raw/master/images/viikko1-3.png)

* Build
  * *add build step -> invoke top-level maven targets*
  * maven-targetiksi <code>clean test</code>
  * määrittele pom.xml tiedoston sijainti 
  * tallenna ja buildaa, build job -kohtaan pitäisi tulla sininen pallo

**Lisää github-repositoriosi readme.MD-tiedostoon linkki projektisi Jenkins-sivulle!**


## 9. Jenkins, osa 2

jatketaan kokeiluja

* riko projektistasi joku testi, pushaa se githubiin ja tee uudelleen *build now*
  * katso **console outputia** rikki menneestä buildista
* testitulosten parempi raportointi
  * konfiguroi Jenkins näyttämään JUnit -testiraportit
  * saat testiraporttisi sijainnin selville tutkimalla jenkins-projektisi **workspacea**
  * talleta ja buildaa taas
  * tarkista punaisen pallon takaa löytyvästä kohdasta *Test results* miten Jenkins raportoi testituloksen
  * **console output** ja **workspace** ovat erittäin hyödyllisiä törmätessäsi ongelmiin Jenkinsin konfiguroinnissa!
* buildaa projektisi vielä kerran
  * mene build job:in pääsivulle ja refreshaa selain. testien läpimenostatistiikan pitäisi nyt näkyä etusivulla, jos statistiikka ei kuitenkaan näy vielä, tee seuraava askel, jossain vaiheessa se alkaa näkymään
* korjaa rikottu testi, commitoi koodi ja suorita jenkins build uudelleen  

* konfiguroi Jenkins myös näyttämään 
 - cobertura-testikattavuus
 - javadoc 

* sekä generoimaan jar-tiedosto projektista
 - konfiguroi Jenkins siten, että generoitu jar-tiedosto tulee downloadattavaksi projektin Jenkins-sivulta

Aktivoi motivaatio Matti:

* Valitse *Post build -actions*:sta kohta *Activate Matti Luukkainen*


  
  

##10 Travis

##Oletetut esitiedot 
* Tässä tehtävässä ei esitietovaatimuksia

Travis on toinen Continuous Integration -järjestelmä. Kirjaudu sisään Github -tunnuksillasi osoitteessa https://travis-ci.org/. 

Käytämme esimerkkinä Uutislukija -mavenprojektia, jolla on oma github-repositorio. UutisLukija on käyttöliittymä Päivän Uutiset -rajapinnan toteuttavien uutishakuohjelmien uutisten lukemiseen. UutisLukija käyttää maven-riippuvuutenaan Päivän Uutiset -rajapinnan toteuttavaa [HackerNewsUutiset-repositoriota](https://github.com/hy-ohtu/HackerNewsUutiset), jolla taas on maven-riippuvuutena 
[Päivän Uutiset -rajapinnan repositorio](https://github.com/hy-ohtu/PäivänUutiset)

Forkkaa https://github.com/hy-ohtu/UutisLukija githubissa. Ota selvää miten repositorion lisääminen githubista travisiin tapahtuu ja triggeröi ensimmäinen buildi. 

Huomasit varmaankin, että buildi ei mennyt läpi ja muuttui punaiseksi. Virheilmoitusta lukemalla saat selville, mistä se johtuu. Ratkaise tilanne käyttämällä .travis.yml-tiedoston before_install asetuksia niin, että lopulta olet asentanut travisissa etukäteen riippuvuuksina tarvittavat repositoriot. 

Huom. jos tehtävä tuntuu liian haastavalta, kysy vinkkiä kurssin IRC-kanavalta #ohtu2015 @ IRCnet. 

## 11. Forkaa repositorio https://github.com/hy-ohtu/ohtu2015

* forkaa https://github.com/hy-ohtu/ohtu2015 
* kloonaa forkattu repositorio paikalliselle koneellesi
* lisää repositorioon hakemisto jonka nimi on muotoa SukunimiEtunimi
  * eli esim. LuukkainenMatti
* lisää hakemiston sisälle tiedosto nimeltä viikko1
* pushaa muutokset githubiin
* tee forkkaamastasi repositiosta "pull request"
  * anna tehtävistä palautetta avautuvaan lomakkeeseen

## tehtävien kirjaaminen palautetuksi

**Jos olet tehnyt Jenkins-tehtävät, muista että github-repositoriosi readme.MD-tiedostossa tulee olla linkki projektisi Jenkins-sivulle!**

* Kirjaa tekemäsi tehtävät [tänne](https://ohtustats-s2015.herokuapp.com/) 
  * huom: tehtävien palautuksen deadline 
