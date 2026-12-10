# Silmukat: while ja for

Toimintoja täytyy usein toistaa.

Esimerkiksi listan tuotteet tulostetaan yksi kerrallaan, tai sama koodi suoritetaan jokaiselle luvulle 1:stä 10:een.

*Silmukat* (engl. loops) ovat tapa toistaa samaa koodia useita kertoja.

```smart header="Silmukat for..of ja for..in"
Pieni huomautus kokeneemmille lukijoille.

Tässä artikkelissa käsitellään vain perussilmukat: `while`, `do..while` ja `for(..;..;..)`.

Jos tulit tähän artikkeliin etsimään muita silmukkatyyppejä, tässä on vinkit:

- Katso [for..in](info:object#forin), kun haluat käydä läpi olion ominaisuudet.
- Katso [for..of](info:array#loops) ja [iteroitavat](info:iterable), kun haluat käydä läpi taulukoita ja iteroitavia olioita.

Muussa tapauksessa lue eteenpäin.
```

## "while"-silmukka

`while`-silmukan syntaksi on seuraava:

```js
while (condition) {
  // koodi
  // niin sanottu "silmukan runko"
}
```

Niin kauan kuin ehto `condition` tulkitaan todeksi, silmukan rungon koodi suoritetaan.

Esimerkiksi alla oleva silmukka tulostaa muuttujan `i`, niin kauan kuin `i < 3`:

```js run
let i = 0;
while (i < 3) { // näyttää 0, sitten 1, sitten 2
  alert( i );
  i++;
}
```

Silmukan rungon yksittäistä suorituskertaa kutsutaan *kierrokseksi* (engl. iteration). Yllä olevan esimerkin silmukka tekee kolme kierrosta.

Jos esimerkistä puuttuisi `i++`, silmukka toistuisi (teoriassa) ikuisesti. Käytännössä selain tarjoaa keinoja pysäyttää tällaiset silmukat, ja palvelinpuolen JavaScriptissä prosessin voi lopettaa.

Silmukan ehtona voi olla mikä tahansa lauseke tai muuttuja, ei vain vertailu: `while` laskee ehdon arvon ja muuntaa sen totuusarvoksi.

Esimerkiksi `while (i != 0)` voidaan kirjoittaa lyhyemmin `while (i)`:

```js run
let i = 3;
*!*
while (i) { // kun i:stä tulee 0, ehto tulkitaan epätodeksi ja silmukka pysähtyy
*/!*
  alert( i );
  i--;
}
```

````smart header="Yksirivinen runko ei tarvitse aaltosulkeita"
Jos silmukan rungossa on vain yksi lause, aaltosulkeet `{…}` voi jättää pois:

```js run
let i = 3;
*!*
while (i) alert(i--);
*/!*
```
````

## "do..while"-silmukka

Ehdon tarkistuksen voi siirtää silmukan rungon *jälkeen* käyttämällä `do..while`-syntaksia:

```js
do {
  // silmukan runko
} while (condition);
```

Silmukka suorittaa ensin rungon, tarkistaa sitten ehdon ja suorittaa rungon yhä uudelleen niin kauan kuin ehto tulkitaan todeksi.

Esimerkiksi:

```js run
let i = 0;
do {
  alert( i );
  i++;
} while (i < 3);
```

Tätä syntaksia kannattaa käyttää vain silloin, kun silmukan runko halutaan suorittaa **vähintään kerran** riippumatta siitä, onko ehto tosi. Yleensä suositaan toista muotoa: `while(…) {…}`.

## "for"-silmukka

`for`-silmukka on monimutkaisempi, mutta se on myös yleisimmin käytetty silmukka.

Se näyttää tältä:

```js
for (begin; condition; step) {
  // ... silmukan runko ...
}
```

Opetellaan osien merkitys esimerkin avulla. Alla oleva silmukka suorittaa `alert(i)`:n, kun `i` kulkee `0`:sta `3`:een (mutta ei `3`:a mukaan lukien):

```js run
for (let i = 0; i < 3; i++) { // näyttää 0, sitten 1, sitten 2
  alert(i);
}
```

Käydään `for`-lause läpi osa kerrallaan:

| osa  |          |                                                                            |
|-------|----------|----------------------------------------------------------------------------|
| begin (alku) | `let i = 0`    | Suoritetaan kerran silmukkaan tultaessa.                                      |
| condition (ehto) | `i < 3`| Tarkistetaan ennen jokaista silmukan kierrosta. Jos ehto on epätosi, silmukka pysähtyy.              |
| body (runko) | `alert(i)`| Suoritetaan yhä uudelleen niin kauan kuin ehto tulkitaan todeksi.                         |
| step (askel) | `i++`      | Suoritetaan jokaisella kierroksella rungon jälkeen. |

Silmukan yleinen algoritmi toimii näin:

```
Suorita begin
→ (jos condition → suorita body ja suorita step)
→ (jos condition → suorita body ja suorita step)
→ (jos condition → suorita body ja suorita step)
→ ...
```

Eli `begin` suoritetaan kerran, ja sen jälkeen silmukka toistuu: jokaisen `condition`-tarkistuksen jälkeen suoritetaan `body` ja `step`.

Jos silmukat ovat sinulle uusia, esimerkki kannattaa käydä paperilla läpi vaihe vaiheelta.

Meidän tapauksessamme tapahtuu täsmälleen tämä:

```js
// for (let i = 0; i < 3; i++) alert(i)

// suorita begin
let i = 0
// jos condition → suorita body ja suorita step
if (i < 3) { alert(i); i++ }
// jos condition → suorita body ja suorita step
if (i < 3) { alert(i); i++ }
// jos condition → suorita body ja suorita step
if (i < 3) { alert(i); i++ }
// ...loppu, koska nyt i == 3
```

````smart header="Muuttujan esittely silmukan sisällä"
Tässä "laskurimuuttuja" `i` esitellään suoraan silmukassa. Tätä kutsutaan muuttujan "inline"-esittelyksi. Tällaiset muuttujat näkyvät vain silmukan sisällä.

```js run
for (*!*let*/!* i = 0; i < 3; i++) {
  alert(i); // 0, 1, 2
}
alert(i); // virhe, muuttujaa ei ole
```

Uuden muuttujan määrittelyn sijaan voisimme käyttää olemassa olevaa:

```js run
let i = 0;

for (i = 0; i < 3; i++) { // käytetään olemassa olevaa muuttujaa
  alert(i); // 0, 1, 2
}

alert(i); // 3, näkyy, koska esitelty silmukan ulkopuolella
```
````

### Osien pois jättäminen

Mikä tahansa `for`-silmukan osa voidaan jättää pois.

Voimme esimerkiksi jättää pois osan `begin`, jos silmukan alussa ei tarvitse tehdä mitään.

Kuten tässä:

```js run
let i = 0; // i on jo esitelty ja sille on sijoitettu arvo

for (; i < 3; i++) { // "begin"-osaa ei tarvita
  alert( i ); // 0, 1, 2
}
```

Voimme myös poistaa `step`-osan:

```js run
let i = 0;

for (; i < 3;) {
  alert( i++ );
}
```

Silloin silmukka toimii täsmälleen kuten `while (i < 3)`.

Voimme itse asiassa poistaa kaiken, jolloin syntyy päättymätön silmukka:

```js
for (;;) {
  // toistuu loputtomasti
}
```

Huomaa, että `for`-silmukan kahden puolipisteen `;` täytyy olla mukana. Muuten syntyy syntaksivirhe.

## Silmukan keskeyttäminen

Tavallisesti silmukasta poistutaan, kun sen ehto tulkitaan epätodeksi.

Silmukasta voi kuitenkin poistua milloin tahansa erityisellä `break`-käskyllä.

Esimerkiksi alla oleva silmukka kysyy käyttäjältä lukuja ja "katkeaa", kun lukua ei syötetä:

```js run
let sum = 0;

while (true) {

  let value = +prompt("Syötä luku", '');

*!*
  if (!value) break; // (*)
*/!*

  sum += value;

}
alert( 'Summa: ' + sum );
```

`break`-käsky toteutuu rivillä `(*)`, jos käyttäjä syöttää tyhjän rivin tai peruu syötteen. Se pysäyttää silmukan heti ja siirtää suorituksen silmukan jälkeiselle ensimmäiselle riville, eli `alert`-kutsuun.

Yhdistelmä "päättymätön silmukka + tarvittaessa `break`" sopii hyvin tilanteisiin, joissa silmukan ehto täytyy tarkistaa silmukan rungon keskellä tai jopa useassa kohdassa eikä sen alussa tai lopussa.

## Siirtyminen seuraavalle kierrokselle [#continue]

`continue`-käsky on `break`-käskyn "kevyempi versio". Se ei pysäytä koko silmukkaa, vaan keskeyttää nykyisen kierroksen ja pakottaa silmukan aloittamaan uuden kierroksen (jos ehto sen sallii).

Voimme käyttää sitä, kun nykyinen kierros on valmis ja haluamme siirtyä seuraavaan.

Alla oleva silmukka tulostaa `continue`-käskyn avulla vain parittomat luvut:

```js run no-beautify
for (let i = 0; i < 10; i++) {

  // jos ehto on tosi, ohitetaan rungon loppuosa
  *!*if (i % 2 == 0) continue;*/!*

  alert(i); // 1, sitten 3, 5, 7, 9
}
```

Kun `i` on parillinen, `continue`-käsky lopettaa rungon suorittamisen ja siirtää suorituksen `for`-silmukan seuraavalle kierrokselle (seuraavaan lukuun). `alert` kutsutaan siis vain parittomilla arvoilla.

````smart header="`continue`-käsky vähentää sisäkkäisyyttä"
Parittomat luvut näyttävä silmukka voisi näyttää myös tältä:

```js run
for (let i = 0; i < 10; i++) {

  if (i % 2) {
    alert( i );
  }

}
```

Teknisesti tämä on täysin sama kuin yllä oleva esimerkki. Voimme toki vain kääriä koodin `if`-lohkoon `continue`-käskyn sijaan.

Sivuvaikutuksena syntyy kuitenkin yksi sisäkkäisyystaso lisää (`alert`-kutsu aaltosulkeiden sisällä). Jos `if`-lohkon sisällä on enemmän kuin muutama rivi koodia, se voi heikentää koodin luettavuutta.
````

````warn header="Ei `break/continue`-käskyjä '?'-operaattorin oikealle puolelle"
Huomaa, että syntaksirakenteita, jotka eivät ole lausekkeita, ei voi käyttää ternäärisen operaattorin `?` kanssa. Erityisesti `break/continue`-käskyt eivät ole siinä sallittuja.

Jos esimerkiksi otamme tämän koodin:

```js
if (i > 5) {
  alert(i);
} else {
  continue;
}
```

...ja kirjoitamme sen uudelleen kysymysmerkkiä käyttäen:

```js no-beautify
(i > 5) ? alert(i) : *!*continue*/!*; // continue ei ole tässä sallittu
```

...se lakkaa toimimasta: syntyy syntaksivirhe.

Tämä on vain yksi syy lisää olla käyttämättä kysymysmerkkioperaattoria `?` `if`-lauseen sijasta.
````

## Nimiöt break- ja continue-käskyille

Joskus täytyy päästä ulos useasta sisäkkäisestä silmukasta kerralla.

Esimerkiksi alla olevassa koodissa käydään läpi muuttujat `i` ja `j` ja kysytään arvoa koordinaateille `(i, j)` väliltä `(0,0)`–`(2,2)`:

```js run no-beautify
for (let i = 0; i < 3; i++) {

  for (let j = 0; j < 3; j++) {

    let input = prompt(`Arvo koordinaateissa (${i},${j})`, '');

    // entä jos haluamme poistua tästä kohtaan Valmis (alla)?
  }
}

alert('Valmis!');
```

Tarvitsemme keinon pysäyttää prosessi, jos käyttäjä peruu syötteen.

Tavallinen `break` muuttujan `input` jälkeen katkaisisi vain sisemmän silmukan. Se ei riitä, joten avuksi tulevat nimiöt!

*Nimiö* (engl. label) on tunniste, jota seuraa kaksoispiste ja joka kirjoitetaan silmukan eteen:

```js
labelName: for (...) {
  ...
}
```

Alla olevan silmukan lause `break <labelName>` hyppää ulos nimiöllä merkitystä silmukasta:

```js run no-beautify
*!*outer:*/!* for (let i = 0; i < 3; i++) {

  for (let j = 0; j < 3; j++) {

    let input = prompt(`Arvo koordinaateissa (${i},${j})`, '');

    // jos syöte on tyhjä merkkijono tai se peruttiin, poistutaan molemmista silmukoista
    if (!input) *!*break outer*/!*; // (*)

    // tehdään jotain arvolla...
  }
}

alert('Valmis!');
```

Yllä olevassa koodissa `break outer` etsii ylöspäin nimiötä `outer` ja poistuu kyseisestä silmukasta.

Suoritus siirtyy siis suoraan kohdasta `(*)` kohtaan `alert('Valmis!')`.

Nimiön voi myös siirtää omalle rivilleen:

```js no-beautify
outer:
for (let i = 0; i < 3; i++) { ... }
```

Myös `continue`-käskyä voi käyttää nimiön kanssa. Silloin suoritus siirtyy nimiöllä merkityn silmukan seuraavalle kierrokselle.

````warn header="Nimiöillä ei voi \"hypätä\" minne tahansa"
Nimiöiden avulla ei voi hypätä mihin tahansa kohtaan koodia.

Esimerkiksi tämä ei ole mahdollista:

```js
break label; // hyppää alla olevaan nimiöön (ei toimi)

label: for (...)
```

`break`-käskyn täytyy olla koodilohkon sisällä. Teknisesti mikä tahansa nimiöllä merkitty koodilohko kelpaa, esim.:

```js
label: {
  // ...
  break label; // toimii
  // ...
}
```

...Silti 99,9 % tapauksista `break`-käskyä käytetään silmukoiden sisällä, kuten yllä olevissa esimerkeissä.

`continue` on mahdollinen vain silmukan sisältä.
````

## Yhteenveto

Kävimme läpi 3 silmukkatyyppiä:

- `while`: ehto tarkistetaan ennen jokaista kierrosta.
- `do..while`: ehto tarkistetaan jokaisen kierroksen jälkeen.
- `for (;;)`: ehto tarkistetaan ennen jokaista kierrosta, ja käytössä on lisäasetuksia.

"Päättymättömään" silmukkaan käytetään yleensä rakennetta `while(true)`. Tällaisen silmukan, kuten minkä tahansa muunkin, voi pysäyttää `break`-käskyllä.

Jos nykyisellä kierroksella ei haluta tehdä mitään ja halutaan siirtyä seuraavalle, voidaan käyttää `continue`-käskyä.

`break/continue` tukevat silmukan edessä olevia nimiöitä. Nimiö on ainoa tapa, jolla `break/continue` pääsee sisäkkäisestä silmukasta ulompaan silmukkaan.
