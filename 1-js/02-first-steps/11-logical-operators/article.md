# Loogiset operaattorit

JavaScriptissa on neljä loogista operaattoria: `||` (OR, TAI), `&&` (AND, JA), `!` (NOT, EI) ja `??` (Nullish Coalescing). Käsittelemme tässä kolme ensimmäistä, ja `??`-operaattori on vuorossa seuraavassa kappaleessa.

Vaikka niitä kutsutaan "loogisiksi", niitä voi käyttää minkä tahansa tyyppisten arvojen kanssa, ei vain totuusarvojen. Myös niiden tulos voi olla mitä tahansa tyyppiä.

Katsotaan yksityiskohtia.

## || (OR)

"OR"-operaattori merkitään kahdella pystyviivalla:

```js
result = a || b;
```

Perinteisessä ohjelmoinnissa looginen OR on tarkoitettu vain totuusarvojen käsittelyyn. Jos yksikin sen argumenteista on `true`, se palauttaa `true`, muuten se palauttaa `false`.

JavaScriptissa operaattori on hieman monimutkaisempi ja tehokkaampi. Katsotaan kuitenkin ensin, mitä totuusarvoille tapahtuu.

Mahdollisia loogisia yhdistelmiä on neljä:

```js run
alert( true || true );   // true
alert( false || true );  // true
alert( true || false );  // true
alert( false || false ); // false
```

Kuten näemme, tulos on aina `true`, paitsi silloin, kun molemmat operandit ovat `false`.

Jos operandi ei ole totuusarvo, se muunnetaan laskentaa varten totuusarvoksi.

Esimerkiksi luku `1` tulkitaan arvoksi `true` ja luku `0` arvoksi `false`:

```js run
if (1 || 0) { // toimii aivan kuin if( true || false )
  alert( 'todeksi tulkittava!' );
}
```

Useimmiten OR-operaattoria `||` käytetään `if`-lauseessa tarkistamaan, onko *mikä tahansa* annetuista ehdoista `true`.

Esimerkiksi:

```js run
let hour = 9;

*!*
if (hour < 10 || hour > 18) {
*/!*
  alert( 'Toimisto on suljettu.' );
}
```

Ehtoja voi antaa useampiakin:

```js run
let hour = 12;
let isWeekend = true;

if (hour < 10 || hour > 18 || isWeekend) {
  alert( 'Toimisto on suljettu.' ); // on viikonloppu
}
```

## OR "||" löytää ensimmäisen todeksi tulkittavan arvon [#or-finds-the-first-truthy-value]

Edellä kuvattu logiikka on tavallaan perinteistä. Otetaan nyt mukaan JavaScriptin "lisäominaisuudet".

Laajennettu algoritmi toimii seuraavasti.

Kun arvoja on useita OR-operaattorilla yhdistettyinä:

```js
result = value1 || value2 || value3;
```

OR-operaattori `||` tekee seuraavaa:

- Käy läpi operandit vasemmalta oikealle.
- Muuntaa jokaisen operandin totuusarvoksi. Jos tulos on `true`, se lopettaa ja palauttaa kyseisen operandin alkuperäisen arvon.
- Jos kaikki operandit on käyty läpi (eli kaikki olivat `false`), se palauttaa viimeisen operandin.

Arvo palautetaan alkuperäisessä muodossaan ilman muunnosta.

Toisin sanoen OR-operaattoreiden `||` ketju palauttaa ensimmäisen todeksi tulkittavan (engl. truthy) arvon tai viimeisen arvon, jos todeksi tulkittavaa arvoa ei löydy.

Esimerkiksi:

```js run
alert( 1 || 0 ); // 1 (1 tulkitaan todeksi)

alert( null || 1 ); // 1 (1 on ensimmäinen todeksi tulkittava arvo)
alert( null || 0 || 1 ); // 1 (ensimmäinen todeksi tulkittava arvo)

alert( undefined || null || 0 ); // 0 (kaikki tulkitaan epätodeksi, palauttaa viimeisen arvon)
```

Tämä mahdollistaa kiinnostavia käyttötapoja verrattuna "puhtaaseen, perinteiseen, vain totuusarvoja käsittelevään OR-operaattoriin".

1. **Ensimmäisen todeksi tulkittavan arvon hakeminen muuttujien tai lausekkeiden joukosta.**

    Meillä on esimerkiksi muuttujat `firstName`, `lastName` ja `nickName`, jotka ovat kaikki valinnaisia (eli ne voivat olla määrittelemättömiä tai niissä voi olla epätodeksi tulkittava (engl. falsy) arvo).

    Valitaan OR-operaattorilla `||` se, jossa on tietoa, ja näytetään se (tai `"Nimetön"`, jos mitään ei ole asetettu):

    ```js run
    let firstName = "";
    let lastName = "";
    let nickName = "SuperCoder";

    *!*
    alert( firstName || lastName || nickName || "Nimetön"); // SuperCoder
    */!*
    ```

    Jos kaikki muuttujat olisivat epätodeksi tulkittavia, näkyisi `"Nimetön"`.

2. **Oikopolkulaskenta.**

    Toinen OR-operaattorin `||` ominaisuus on niin sanottu oikopolkulaskenta (engl. short-circuit evaluation).

    Se tarkoittaa, että `||` käsittelee argumenttejaan, kunnes se löytää ensimmäisen todeksi tulkittavan arvon, ja palauttaa sen heti koskematta lainkaan muihin argumentteihin.

    Ominaisuuden merkitys tulee selväksi, jos operandi ei ole pelkkä arvo vaan lauseke, jolla on sivuvaikutus, esimerkiksi muuttujaan sijoittaminen tai funktion kutsu.

    Alla olevassa esimerkissä tulostetaan vain toinen viesti:

    ```js run no-beautify
    *!*true*/!* || alert("ei tulosteta");
    *!*false*/!* || alert("tulostetaan");
    ```

    Ensimmäisellä rivillä OR-operaattori `||` lopettaa läpikäynnin heti nähdessään arvon `true`, joten `alert` jää suorittamatta.

    Joskus tätä ominaisuutta käytetään komentojen suorittamiseen vain silloin, kun vasemmanpuoleinen ehto tulkitaan epätodeksi.

## && (AND)

AND-operaattori merkitään kahdella et-merkillä `&&`:

```js
result = a && b;
```

Perinteisessä ohjelmoinnissa AND palauttaa `true`, jos molemmat operandit tulkitaan todeksi, ja muuten `false`:

```js run
alert( true && true );   // true
alert( false && true );  // false
alert( true && false );  // false
alert( false && false ); // false
```

Esimerkki `if`-lauseen kanssa:

```js run
let hour = 12;
let minute = 30;

if (hour == 12 && minute == 30) {
  alert( 'Kello on 12:30' );
}
```

Samoin kuin OR-operaattorilla, AND-operaattorin operandina voi olla mikä tahansa arvo:

```js run
if (1 && 0) { // lasketaan kuin true && false
  alert( "ei toimi, koska tulos tulkitaan epätodeksi" );
}
```


## AND "&&" löytää ensimmäisen epätodeksi tulkittavan arvon

Kun arvoja on useita AND-operaattorilla yhdistettyinä:

```js
result = value1 && value2 && value3;
```

AND-operaattori `&&` tekee seuraavaa:

- Käy läpi operandit vasemmalta oikealle.
- Muuntaa jokaisen operandin totuusarvoksi. Jos tulos on `false`, se lopettaa ja palauttaa kyseisen operandin alkuperäisen arvon.
- Jos kaikki operandit on käyty läpi (eli kaikki tulkittiin todeksi), se palauttaa viimeisen operandin.

Toisin sanoen AND palauttaa ensimmäisen epätodeksi tulkittavan arvon tai viimeisen arvon, jos epätodeksi tulkittavaa ei löytynyt.

Säännöt ovat samankaltaiset kuin OR-operaattorilla. Erona on, että AND palauttaa ensimmäisen *epätodeksi tulkittavan* arvon, kun taas OR palauttaa ensimmäisen *todeksi tulkittavan*.

Esimerkkejä:

```js run
// jos ensimmäinen operandi tulkitaan todeksi,
// AND palauttaa toisen operandin:
alert( 1 && 0 ); // 0
alert( 1 && 5 ); // 5

// jos ensimmäinen operandi tulkitaan epätodeksi,
// AND palauttaa sen. Toinen operandi jätetään huomiotta
alert( null && 5 ); // null
alert( 0 && "ihan sama mikä" ); // 0
```

Voimme myös antaa useita arvoja peräkkäin. Katso, miten ensimmäinen epätodeksi tulkittava palautetaan:

```js run
alert( 1 && 2 && null && 3 ); // null
```

Kun kaikki arvot tulkitaan todeksi, palautetaan viimeinen arvo:

```js run
alert( 1 && 2 && 3 ); // 3, viimeinen
```

````smart header="AND `&&` on etusijaltaan korkeampi kuin OR `||`"
AND-operaattorin `&&` etusija (engl. precedence) on korkeampi kuin OR-operaattorin `||`.

Koodi `a && b || c && d` on siis käytännössä sama kuin jos `&&`-lausekkeet olisivat sulkeissa: `(a && b) || (c && d)`.
````

````warn header="Älä korvaa `if`-lausetta `||`- tai `&&`-operaattorilla"
Joskus AND-operaattoria `&&` käytetään "lyhyempänä tapana kirjoittaa `if`".

Esimerkiksi:

```js run
let x = 1;

(x > 0) && alert( 'Suurempi kuin nolla!' );
```

Operaattorin `&&` oikealla puolella oleva toiminto suoritetaan vain, jos läpikäynti ehtii sinne asti. Eli vain jos `(x > 0)` on tosi.

Kyseessä on siis käytännössä vastine tälle:

```js run
let x = 1;

if (x > 0) alert( 'Suurempi kuin nolla!' );
```

Vaikka `&&`-versio näyttää lyhyemmältä, `if` on selkeämpi ja yleensä hieman luettavampi. Suosittelemme siksi käyttämään jokaista rakennetta sen omaan tarkoitukseen: `if`-lausetta, kun haluamme `if`-lauseen, ja `&&`-operaattoria, kun haluamme AND-operaation.
````


## ! (NOT)

Looginen NOT-operaattori merkitään huutomerkillä `!`.

Syntaksi on melko yksinkertainen:

```js
result = !value;
```

Operaattori ottaa yhden argumentin ja tekee seuraavaa:

1. Muuntaa operandin totuusarvotyyppiin: `true/false`.
2. Palauttaa käänteisen arvon.

Esimerkiksi:

```js run
alert( !true ); // false
alert( !0 ); // true
```

Kaksinkertaista NOT-operaattoria `!!` käytetään joskus arvon muuntamiseen totuusarvoksi:

```js run
alert( !!"ei-tyhjä merkkijono" ); // true
alert( !!null ); // false
```

Ensimmäinen NOT siis muuntaa arvon totuusarvoksi ja palauttaa sen käänteisarvon, ja toinen NOT kääntää sen uudelleen. Lopputuloksena on tavallinen muunnos arvosta totuusarvoksi.

Saman voi tehdä hieman pidemmin kirjoitettuna sisäänrakennetulla `Boolean`-funktiolla:

```js run
alert( Boolean("ei-tyhjä merkkijono") ); // true
alert( Boolean(null) ); // false
```

NOT-operaattorilla `!` on kaikista loogisista operaattoreista korkein etusija, joten se suoritetaan aina ensin, ennen operaattoreita `&&` tai `||`.
