# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään silloin kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta. 

Taulujen välisiä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![Screenshot 2024-03-21 113228](https://github.com/uysalhasanb/SQLServerAsennus/assets/122529625/95d77fcd-de4d-46f9-b4ca-9e0705e51009)

Ylläolevassa kuvassa on yksi-monen-relaatio `Työntekijä`-taulun ja `Littymä`-taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymää". Kuvassa on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![Screenshot 2024-03-21 114405](https://github.com/uysalhasanb/SQLServerAsennus/assets/122529625/6e4b2d69-44e2-40f8-96c3-000085892d83)

Avain kuvaa yhtä ja äärettömän merkki monta.

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijälle on yksi työnimike. Relaatio on sallittu, mutta turha, sillä taulut voidaan yhdistää.
![image](https://github.com/uysalhasanb/SQLServerAsennus/assets/122529625/900991b5-78c9-46c8-9797-83bb3a4ffcea)

Yhdistämisen jälkeen tilanne on tämä:

![image](https://github.com/uysalhasanb/SQLServerAsennus/assets/122529625/e71a61d5-b425-4b77-b921-771df74e41ee)

## Monta-moneen-relaatio
Monta-moneen relaatiot ovat mahdollisia ja jopa sallittuja monissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankkiutua niistä eroon purkamalla relaatio kahdeksi yksi-moneen relaatioksi. Esimerkissä työntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö:

![Screenshot 2024-03-21 132718](https://github.com/uysalhasanb/SQLServerAsennus/assets/122529625/67c3eac5-c1ee-426c-882f-f747be5ce7b1)

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa `Liittymä`-tauluun toistamiseen, koska se on olta taulun perusavaintitietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä sitten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Liittymän Käyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumeroa` että `TyöntekijäID`:stä.

![image](https://github.com/uysalhasanb/SQLServerAsennus/assets/122529625/02cb756a-e393-4302-a8b9-8f941140cef9)

Taulussa tiedot ovat viiteavaimina, jolloin alkuperäisten taulujen perusavainrakennetta ei tarvinnut muutta. Jos tauluissa on jo syötettyjä tietoja, perusavainmuutokset eivät yleensä enää onnistu.

## Viite-eheys
Relaatioiden avulla on tarkoitus ylläpitää tietojen oikeellisuuttaa eli viite-eheyttä (referential integrity) tietokannassa. Perus-viiteavain-pari estää sellaisen tiedon käyttämisen viiteavaimena, jota ei löydy perusavaimen taulusta. Tämä on tärkeää tietoja syötettäessä (INSERT). Päivitystä (UPDATE) ja poistoja varten voidaan tehdä lisäasetuksia, joiden avulla perusavaimen muutos tai poisto päivittyy automaattisesti viiteavaimeen.

![image](https://github.com/uysalhasanb/SQLServerAsennus/assets/122529625/d955ad1a-d0c2-45c6-bf9c-c42ce05deab1)
* `Cascade` (vyörytys): perusavaimen muutokset vaikuttavat viiteavaimeen
* `No Action` : viiteavain jää ennalleen
* `Restrict` : Jos tietoa on käytetty viiteavaimena, sitä ei voi muuttaa tai poistaa
* `Set Null` : Poistetaan viiteavaimen arvo asettamalla se tyhjäksi
* `Set Default` : Asetetaan viiteavaimen arvoksi sille määritelty oletusarvo

Taulun tietojen pakollisuus vaikuttaa oleellisesti siihen, mitä vaihtoehtoja voi valita.

# Liitosehdot
Relaatiot vaikuttavat tietojen syöttöön, päivittämiseen ja poistamiseen. Vastaavasti tietojen hakemiseen (SELECT) halutaan vaikuttaa määrittelmeällä liitosehtoja (JOIN). SQL Server luo liitosehtoja automaattisesti relaatioiden perusteella helpottaen ohjelmoijan työtä. Muissa tietokannan hallintajärjestelmissä näin ei tehdä, vaan ohjelmoija joutuu määrittelemään liitosehdot käsin.

* Sisäliitos (INNER JOIN) -> tulee oletuksena perus-viiteavain-parista
* Ristiilitos (CROSS JOIN) -> ehdot puuttuvat kokonaan, kaikki mahdolliset kombinaatiot
* Vasen ulkoliitos (LEFT OUTER JOIN)
* Oikea ulkoliitos (RIGHT OUTER JOIN)
* Täydellinen ulkoliitos (FULL OUTER JOIN)
* Luonnollinen liitos (NATURAL JOIN)

Liitokset voidaan korvata oikean tulosjoukon (Result set) saamiseksi korvat myös sopivilla WHERE-ehdoilla, mutta liitoksia käyttämällä saadaan parempi suorituskyky.

## Ristiliitos
Jos liitosehtoa tai WHERE ehtoja ei määritellä saadaan ristiliitos, jossa on taulujen rivimäärien tulon verran tietoja.

```tsql
-- Liitosehto puuttuu -> CROSS JOIN
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija, Liittyma
```

## Sisäliitos
Yleisin tyyppi, haluamme tiedot kaikista työntekijöistä, joille on merkitty puhelinnumero `Liittymä`-tauluun

```tsql
-- Sisäliitos taulujen välillä
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyontekijaID
```

Taulujen määrää voi halutessaan kasvattaa määrittelemällä lisää liitosehtoja:

```tsql
-- Sisäliitos kolmen taulun välillä
SELECT Sukunimi, Etunimi, Puhelinnumero, Liittymatyyppiteksti
FROM Tyontekija INNER JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyontekijaID 
INNER JOIN Liittymatyyppi ON Liittyma.LiittymatyyppiID = Liittymatyyppi.LiittymatyyppiID
```

## Vasen ja oikea ulkoliitos
Sisäliitos näyttää vain ne rivit, joissa vastinkenttien arvot ovat samat. Jos tarvitaan luettelo kaikista työntekijöistä ja heidän numeroistaan, myös puhelimettomista se tehdtäisiin seuraavasti:

```tsql
-- Vasen ulkoliitos
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija LEFT JOIN Liittyma ON Tyontekija.TyontekijaID = Liittyma.TyontekijaID 
```

SQL Server tukee mutoa `LEFT JOIN`, jolloin `OUTER`-sanan voi jättää pois. Koska koodissa `Työntekijä`-taulu on `Liittymä`-taulun vasemmalla puolella,  käytetään `LEFT JOIN`-liitosta.

## Luonnollinen liitos
SQL Server ei tue luonnollista liitosta. Joissakin muissa SQL-murteissa (esim. PostgreSQL) se on tuettu. Jos tauluissa on saman nimisiä sarakkeita, niistä tulee automaattisesti sisäliitosta vastaava ehto:

```tsql
-- Luonnollinen liitos
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija NATURAL JOIN Liittyma

```
Luonnollisen liitoksen käyttämistä pidetään yleisesti huonona ohjelmointitapana.
