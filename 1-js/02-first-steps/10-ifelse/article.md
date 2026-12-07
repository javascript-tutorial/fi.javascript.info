# Ehdollinen haarautuminen: if, '?'

Joskus meidän täytyy tehdä eri asioita eri ehtojen mukaan.

Siihen voimme käyttää `if`-lausetta ja ehto-operaattoria `?`, jota kutsutaan myös "kysymysmerkkioperaattoriksi".

## Lause "if"

Lause `if(...)` tarkistaa suluissa olevan ehdon, ja jos tulos on `true`, se suorittaa koodilohkon.

Esimerkiksi:

```js run
let year = prompt('Minä vuonna ECMAScript-2015-määrittely julkaistiin?', '');

*!*
if (year == 2015) alert( 'Olet oikeassa!' );
*/!*
```

Yllä olevassa esimerkissä ehto on yksinkertainen yhtäsuuruuden tarkistus (`year == 2015`), mutta se voi olla paljon monimutkaisempikin.

Jos haluamme suorittaa useamman kuin yhden lauseen, koodilohko täytyy kirjoittaa aaltosulkeiden sisään:

```js
if (year == 2015) {
  alert( "Aivan oikein!" );
  alert( "Olet tosi fiksu!" );
}
```

Suosittelemme kirjoittamaan koodilohkon aaltosulkeiden `{}` sisään aina, kun käytät `if`-lausetta, vaikka suoritettavana olisi vain yksi lause. Se tekee koodista helppolukuisemman.

## Muunnos totuusarvoksi

Lause `if (…)` laskee suluissa olevan lausekkeen arvon ja muuntaa tuloksen totuusarvoksi.

Kerrataan muunnossäännöt kappaleesta <info:type-conversions>:

- Luku `0`, tyhjä merkkijono `""`, `null`, `undefined` ja `NaN` muuttuvat kaikki arvoksi `false`. Siksi niitä kutsutaan "epätodeksi tulkittaviksi" (engl. falsy) arvoiksi.
- Muut arvot muuttuvat arvoksi `true`, joten niitä kutsutaan "todeksi tulkittaviksi" (engl. truthy).

Tämän ehdon alla olevaa koodia ei siis suoritettaisi koskaan:

```js
if (0) { // 0 tulkitaan epätodeksi
  ...
}
```

...ja tämän ehdon sisällä oleva suoritetaan aina:

```js
if (1) { // 1 tulkitaan todeksi
  ...
}
```

Voimme myös antaa `if`-lauseelle valmiiksi lasketun totuusarvon, esimerkiksi näin:

```js
let cond = (year == 2015); // yhtäsuuruusvertailun tulos on true tai false

if (cond) {
  ...
}
```

## Haara "else"

Lauseessa `if` voi olla valinnainen `else`-lohko. Se suoritetaan, kun ehto tulkitaan epätodeksi.

Esimerkiksi:
```js run
let year = prompt('Minä vuonna ECMAScript-2015-määrittely julkaistiin?', '');

if (year == 2015) {
  alert( 'Arvasit oikein!' );
} else {
  alert( 'Miten voit olla noin väärässä?' ); // mikä tahansa arvo paitsi 2015
}
```

## Useita ehtoja: "else if"

Joskus haluamme tarkistaa ehdosta useita vaihtoehtoja. Haara `else if` mahdollistaa sen.

Esimerkiksi:

```js run
let year = prompt('Minä vuonna ECMAScript-2015-määrittely julkaistiin?', '');

if (year < 2015) {
  alert( 'Liian aikaisin...' );
} else if (year > 2015) {
  alert( 'Liian myöhään' );
} else {
  alert( 'Juuri niin!' );
}
```

Yllä olevassa koodissa JavaScript tarkistaa ensin ehdon `year < 2015`. Jos se tulkitaan epätodeksi, siirrytään seuraavaan ehtoon `year > 2015`. Jos sekin tulkitaan epätodeksi, näytetään viimeinen `alert`.

`else if` -lohkoja voi olla useampiakin. Viimeinen `else` on valinnainen.

## Ehto-operaattori '?'

Joskus meidän täytyy sijoittaa muuttujaan arvo jonkin ehdon mukaan.

Esimerkiksi:

```js run no-beautify
let accessAllowed;
let age = prompt('Kuinka vanha olet?', '');

*!*
if (age > 18) {
  accessAllowed = true;
} else {
  accessAllowed = false;
}
*/!*

alert(accessAllowed);
```

Niin sanottu "ehto-operaattori" eli "kysymysmerkkioperaattori" mahdollistaa saman lyhyemmin ja yksinkertaisemmin.

Operaattoria merkitään kysymysmerkillä `?`. Sitä kutsutaan joskus "ternääriseksi" eli kolmipaikkaiseksi, koska operaattorilla on kolme operandia. Se on itse asiassa JavaScriptin ainoa operaattori, jolla on niin monta.

Syntaksi on:
```js
let result = condition ? value1 : value2;
```

Ehto `condition` tarkistetaan: jos se tulkitaan todeksi, palautetaan `value1`, muuten -- `value2`.

Esimerkiksi:

```js
let accessAllowed = (age > 18) ? true : false;
```

Teknisesti voimme jättää sulkeet pois lausekkeen `age > 18` ympäriltä. Kysymysmerkkioperaattorilla on matala etusija, joten se suoritetaan vertailun `>` jälkeen.

Tämä esimerkki tekee saman kuin edellinen:

```js
// vertailuoperaattori "age > 18" suoritetaan joka tapauksessa ensin
// (sitä ei tarvitse kirjoittaa sulkeisiin)
let accessAllowed = age > 18 ? true : false;
```

Sulkeet tekevät koodista kuitenkin helppolukuisemman, joten suosittelemme käyttämään niitä.

````smart
Yllä olevassa esimerkissä kysymysmerkkioperaattorin voi jättää kokonaan pois, koska vertailu itsessään palauttaa arvon `true/false`:

```js
// sama asia
let accessAllowed = age > 18;
```
````

## Useita '?'-operaattoreita

Peräkkäiset kysymysmerkkioperaattorit `?` voivat palauttaa arvon, joka riippuu useammasta kuin yhdestä ehdosta.

Esimerkiksi:
```js run
let age = prompt('ikä?', 18);

let message = (age < 3) ? 'Hei, vauva!' :
  (age < 18) ? 'Terve!' :
  (age < 100) ? 'Tervehdys!' :
  'Onpa epätavallinen ikä!';

alert( message );
```

Aluksi voi olla vaikea hahmottaa, mitä tapahtuu. Tarkemmin katsottuna huomaamme kuitenkin, että kyseessä on vain tavallinen sarja tarkistuksia:

1. Ensimmäinen kysymysmerkki tarkistaa, onko `age < 3`.
2. Jos on -- se palauttaa `'Hei, vauva!'`. Muuten se jatkaa kaksoispisteen ":" jälkeiseen lausekkeeseen ja tarkistaa, onko `age < 18`.
3. Jos on -- se palauttaa `'Terve!'`. Muuten se jatkaa seuraavan kaksoispisteen ":" jälkeiseen lausekkeeseen ja tarkistaa, onko `age < 100`.
4. Jos on -- se palauttaa `'Tervehdys!'`. Muuten se jatkaa viimeisen kaksoispisteen ":" jälkeiseen lausekkeeseen ja palauttaa `'Onpa epätavallinen ikä!'`.

Näin sama näyttää `if..else`-rakenteella:

```js
if (age < 3) {
  message = 'Hei, vauva!';
} else if (age < 18) {
  message = 'Terve!';
} else if (age < 100) {
  message = 'Tervehdys!';
} else {
  message = 'Onpa epätavallinen ikä!';
}
```

## '?':n epätavallinen käyttö

Joskus kysymysmerkkiä `?` käytetään `if`-lauseen korvikkeena:

```js run no-beautify
let company = prompt('Mikä yritys loi JavaScriptin?', '');

*!*
(company == 'Netscape') ?
   alert('Oikein!') : alert('Väärin.');
*/!*
```

Ehdon `company == 'Netscape'` mukaan suoritetaan joko ensimmäinen tai toinen `?`:n jälkeinen lauseke, ja se näyttää ilmoituksen.

Tässä emme sijoita tulosta muuttujaan, vaan suoritamme eri koodia ehdon mukaan.

**Kysymysmerkkioperaattoria ei suositella käytettäväksi tällä tavalla.**

Merkintätapa on lyhyempi kuin vastaava `if`-lause, mikä vetoaa joihinkin ohjelmoijiin. Se on kuitenkin vaikeampilukuinen.

Tässä on vertailun vuoksi sama koodi `if`-lauseella:

```js run no-beautify
let company = prompt('Mikä yritys loi JavaScriptin?', '');

*!*
if (company == 'Netscape') {
  alert('Oikein!');
} else {
  alert('Väärin.');
}
*/!*
```

Silmämme lukevat koodia pystysuunnassa. Useammalle riville jakautuvat koodilohkot on helpompi ymmärtää kuin pitkä, vaakasuora käskyjono.

Kysymysmerkkioperaattorin `?` tarkoitus on palauttaa jompikumpi arvo ehdon mukaan. Käytä sitä juuri siihen. Käytä `if`-lausetta, kun haluat suorittaa eri koodihaaroja.
