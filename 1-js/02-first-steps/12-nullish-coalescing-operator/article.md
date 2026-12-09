# Nullish coalescing ‑operaattori '??'

[recent browser="new"]

Nullish coalescing ‑operaattori kirjoitetaan kahdella kysymysmerkillä `??`.

Koska se käsittelee arvoja `null` ja `undefined` samalla tavalla, käytämme tässä artikkelissa erityistä termiä. Sanomme lyhyyden vuoksi, että arvo on "määritelty", kun se ei ole `null` eikä `undefined`.

Lausekkeen `a ?? b` tulos on:
- `a`, jos `a` on määritelty,
- `b`, jos `a` ei ole määritelty.

Toisin sanoen `??` palauttaa ensimmäisen argumentin, jos se ei ole `null/undefined`. Muuten se palauttaa toisen.

Nullish coalescing ‑operaattori ei ole mitään täysin uutta. Se on vain kätevä syntaksi, jolla saadaan kahdesta arvosta ensimmäinen "määritelty".

Voimme kirjoittaa lausekkeen `result = a ?? b` myös jo tuntemillamme operaattoreilla, näin:

```js
result = (a !== null && a !== undefined) ? a : b;
```

Nyt pitäisi olla täysin selvää, mitä `??` tekee. Katsotaan, missä siitä on hyötyä.

Tavallisin käyttötarkoitus `??`-operaattorille on oletusarvon antaminen.

Tässä esimerkiksi näytetään muuttujan `user` arvo, jos se ei ole `null/undefined`, ja muuten teksti `Anonyymi`:

```js run
let user;

alert(user ?? "Anonyymi"); // Anonyymi (user on undefined)
```

Tässä on esimerkki, jossa muuttujaan `user` on sijoitettu nimi:

```js run
let user = "John";

alert(user ?? "Anonyymi"); // John (user ei ole null/undefined)
```

Voimme myös käyttää peräkkäisiä `??`-operaattoreita ja valita listasta ensimmäisen arvon, joka ei ole `null/undefined`.

Oletetaan, että käyttäjän tiedot ovat muuttujissa `firstName`, `lastName` tai `nickName`. Mikään niistä ei välttämättä ole määritelty, jos käyttäjä on päättänyt jättää vastaavat tiedot täyttämättä.

Haluamme näyttää käyttäjän nimen jostakin näistä muuttujista tai tekstin "Anonyymi", jos ne kaikki ovat `null/undefined`.

Käytetään siihen `??`-operaattoria:

```js run
let firstName = null;
let lastName = null;
let nickName = "Supercoder";

// näyttää ensimmäisen määritellyn arvon:
*!*
alert(firstName ?? lastName ?? nickName ?? "Anonyymi"); // Supercoder
*/!*
```

## Vertailu operaattoriin ||

OR-operaattoria `||` voi käyttää samalla tavalla kuin `??`-operaattoria, kuten [edellisessä luvussa](info:logical-operators#or-finds-the-first-truthy-value) kerrottiin.

Yllä olevassa koodissa voisimme esimerkiksi vaihtaa `??`-operaattorien tilalle `||`-operaattorit ja saisimme silti saman tuloksen:

```js run
let firstName = null;
let lastName = null;
let nickName = "Supercoder";

// näyttää ensimmäisen todeksi tulkittavan arvon:
*!*
alert(firstName || lastName || nickName || "Anonyymi"); // Supercoder
*/!*
```

OR-operaattori `||` oli historiallisesti olemassa ensin. Se on ollut mukana JavaScriptin alusta asti, joten kehittäjät käyttivät sitä tällaisiin tarkoituksiin pitkään.

Nullish coalescing ‑operaattori `??` taas lisättiin JavaScriptiin vasta hiljattain, ja syynä oli se, etteivät ihmiset olleet aivan tyytyväisiä `||`-operaattoriin.

Tärkein ero niiden välillä on tämä:
- `||` palauttaa ensimmäisen *todeksi tulkittavan* arvon.
- `??` palauttaa ensimmäisen *määritellyn* arvon.

Toisin sanoen `||` ei erota toisistaan arvoja `false`, `0`, tyhjä merkkijono `""` ja `null/undefined`. Ne ovat sille kaikki samanlaisia: epätodeksi tulkittavia arvoja. Jos jokin niistä on `||`-operaattorin ensimmäinen argumentti, tulokseksi saadaan toinen argumentti.

Käytännössä haluamme kuitenkin usein käyttää oletusarvoa vain silloin, kun muuttuja on `null/undefined`, eli kun arvo on todella tuntematon tai asettamatta.

Katsotaan esimerkiksi tätä:

```js run
let height = 0;

alert(height || 100); // 100
alert(height ?? 100); // 0
```

- `height || 100` tarkistaa, onko `height` epätodeksi tulkittava arvo, ja se on `0`, joka on tosiaan epätodeksi tulkittava,
    - joten `||`-operaattorin tulos on toinen argumentti eli `100`.
- `height ?? 100` tarkistaa, onko `height` `null` tai `undefined`, eikä se ole kumpikaan,
    - joten tulos on `height` sellaisenaan eli `0`.

Käytännössä nollakorkeus on usein kelvollinen arvo, jota ei pidä korvata oletusarvolla. `??` toimii siis juuri oikein.

## Etusija

`??`-operaattorin etusija (engl. precedence) on sama kuin `||`-operaattorin. Molempien etusija-arvo on `3` [MDN:n taulukossa](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence#Table).

Se tarkoittaa, että aivan kuten `||`, myös nullish coalescing ‑operaattori `??` lasketaan ennen operaattoreita `=` ja `?`, mutta useimpien muiden operaatioiden, kuten `+` ja `*`, jälkeen.

Tällaisiin lausekkeisiin voi siis olla tarpeen lisätä sulkeet:

```js run
let height = null;
let width = null;

// tärkeää: käytä sulkeita
let area = (height ?? 100) * (width ?? 50);

alert(area); // 5000
```

Jos sulkeet jätetään pois, `*` suoritetaan ensin, koska sen etusija on korkeampi kuin `??`-operaattorin, ja tulos on väärä.

```js
// ilman sulkeita
let area = height ?? 100 * width ?? 50;

// ...toimii näin (ei sitä, mitä haluamme):
let area = height ?? (100 * width) ?? 50;
```

### ?? yhdessä operaattorien && ja || kanssa

Varmuuden vuoksi JavaScript ei salli `??`-operaattorin käyttöä yhdessä operaattorien `&&` ja `||` kanssa, ellei etusijaa ole määrätty erikseen sulkeilla.

Alla oleva koodi aiheuttaa syntaksivirheen:

```js run
let x = 1 && 2 ?? 3; // Syntaksivirhe
```

Rajoitus on toki kiistanalainen. Se lisättiin kielen spesifikaatioon, jotta vältettäisiin ohjelmointivirheitä, kun kehittäjät alkavat vaihtaa `||`-operaattoreita `??`-operaattoreihin.

Rajoituksen voi kiertää lisäämällä sulkeet erikseen:

```js run
*!*
let x = (1 && 2) ?? 3; // Toimii
*/!*

alert(x); // 2
```

## Yhteenveto

- Nullish coalescing ‑operaattori `??` on lyhyt tapa valita listasta ensimmäinen "määritelty" arvo.

    Sitä käytetään oletusarvojen antamiseen muuttujille:

    ```js
    // aseta height=100, jos height on null tai undefined
    height = height ?? 100;
    ```

- Operaattorin `??` etusija on hyvin matala, vain hieman korkeampi kuin operaattoreilla `?` ja `=`, joten harkitse sulkeiden lisäämistä, kun käytät sitä lausekkeessa.
- Sen käyttö operaattorien `||` tai `&&` kanssa on kielletty ilman erikseen lisättyjä sulkeita.
