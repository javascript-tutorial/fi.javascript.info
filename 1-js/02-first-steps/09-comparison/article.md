# Vertailut

Monet vertailuoperaattorit ovat tuttuja matematiikasta.

JavaScriptissa ne kirjoitetaan näin:

- Suurempi/pienempi kuin: <code>a &gt; b</code>, <code>a &lt; b</code>.
- Suurempi/pienempi tai yhtä suuri kuin: <code>a &gt;= b</code>, <code>a &lt;= b</code>.
- Yhtä suuri: `a == b`. Huomaa, että kaksinkertainen yhtäsuuruusmerkki `==` tarkoittaa yhtäsuuruuden vertailua, kun taas yksinkertainen `a = b` tarkoittaa sijoitusta.
- Eri suuri: matematiikassa merkintä on <code>&ne;</code>, mutta JavaScriptissa se kirjoitetaan <code>a != b</code>.

Tässä kappaleessa opimme lisää erilaisista vertailuista ja siitä, miten JavaScript tekee ne, tärkeät erikoisuudet mukaan lukien.

Lopussa on hyvä resepti, jolla vältät "JavaScriptin oikkuihin" liittyvät ongelmat.

## Tulos on totuusarvo

Kaikki vertailuoperaattorit palauttavat totuusarvon:

- `true` -- tarkoittaa "kyllä", "oikein" tai "totta".
- `false` -- tarkoittaa "ei", "väärin" tai "ei totta".

Esimerkiksi:

```js run
alert( 2 > 1 );  // true (oikein)
alert( 2 == 1 ); // false (väärin)
alert( 2 != 1 ); // true (oikein)
```

Vertailun tuloksen voi sijoittaa muuttujaan kuten minkä tahansa muunkin arvon:

```js run
let result = 5 > 4; // sijoitetaan vertailun tulos
alert( result ); // true
```

## Merkkijonojen vertailu

Kun JavaScript selvittää, onko merkkijono suurempi kuin toinen, se käyttää niin sanottua "sanakirjajärjestystä" eli "leksikografista" järjestystä.

Toisin sanoen merkkijonoja verrataan kirjain kirjaimelta.

Esimerkiksi:

```js run
alert( 'Z' > 'A' ); // true
alert( 'Glow' > 'Glee' ); // true
alert( 'Bee' > 'Be' ); // true
```

Kahden merkkijonon vertailun algoritmi on yksinkertainen:

1. Verrataan kummankin merkkijonon ensimmäistä merkkiä.
2. Jos ensimmäisen merkkijonon ensimmäinen merkki on suurempi (tai pienempi) kuin toisen merkkijonon, ensimmäinen merkkijono on suurempi (tai pienempi) kuin toinen. Valmista.
3. Muuten, jos kummankin merkkijonon ensimmäiset merkit ovat samat, verrataan toisia merkkejä samalla tavalla.
4. Toistetaan, kunnes jompikumpi merkkijono loppuu.
5. Jos kumpikin merkkijono loppuu samassa kohdassa, ne ovat yhtä suuret. Muuten pidempi merkkijono on suurempi.

Yllä olevassa ensimmäisessä esimerkissä vertailu `'Z' > 'A'` saa tuloksen heti ensimmäisessä vaiheessa.

Toinen vertailu `'Glow'` ja `'Glee'` vaatii useampia vaiheita, koska merkkijonoja verrataan merkki merkiltä:

1. `G` on sama kuin `G`.
2. `l` on sama kuin `l`.
3. `o` on suurempi kuin `e`. Lopetetaan tähän. Ensimmäinen merkkijono on suurempi.

```smart header="Ei oikea sanakirja, vaan Unicode-järjestys"
Yllä kuvattu vertailualgoritmi vastaa suunnilleen sanakirjoissa tai puhelinluetteloissa käytettyä järjestystä, mutta se ei ole täsmälleen sama.

Esimerkiksi kirjainkoolla on merkitystä. Iso kirjain `"A"` ei ole yhtä suuri kuin pieni `"a"`. Kumpi on suurempi? Pieni `"a"`. Miksi? Koska pienellä kirjaimella on suurempi indeksi JavaScriptin käyttämässä sisäisessä merkistötaulukossa (Unicode). Palaamme tämän yksityiskohtiin ja seurauksiin kappaleessa <info:string>.
```

## Eri tyyppien vertailu

Kun JavaScript vertaa eri tyyppisiä arvoja, se muuntaa arvot luvuiksi.

Esimerkiksi:

```js run
alert( '2' > 1 ); // true, merkkijonosta '2' tulee luku 2
alert( '01' == 1 ); // true, merkkijonosta '01' tulee luku 1
```

Totuusarvoista `true` muuttuu luvuksi `1` ja `false` luvuksi `0`.

Esimerkiksi:

```js run
alert( true == 1 ); // true
alert( false == 0 ); // true
```

````smart header="Hauska seuraus"
On mahdollista, että samaan aikaan:

- Kaksi arvoa ovat yhtä suuret.
- Toinen niistä on totuusarvona `true` ja toinen totuusarvona `false`.

Esimerkiksi:

```js run
let a = 0;
alert( Boolean(a) ); // false

let b = "0";
alert( Boolean(b) ); // true

alert(a == b); // true!
```

JavaScriptin kannalta tämä tulos on aivan normaali. Yhtäsuuruusvertailu muuntaa arvot lukumuunnoksella (siksi `"0"` muuttuu luvuksi `0`), kun taas erillinen `Boolean`-muunnos noudattaa eri sääntöjä.
````

## Tiukka yhtäsuuruus

Tavallisessa yhtäsuuruusvertailussa `==` on ongelma. Se ei pysty erottamaan arvoa `0` arvosta `false`:

```js run
alert( 0 == false ); // true
```

Sama tapahtuu tyhjän merkkijonon kanssa:

```js run
alert( '' == false ); // true
```

Näin käy, koska yhtäsuuruusoperaattori `==` muuntaa eri tyyppiset operandit luvuiksi. Tyhjästä merkkijonosta tulee nolla, aivan kuten arvosta `false`.

Mitä tehdä, jos haluamme erottaa arvon `0` arvosta `false`?

**Tiukka yhtäsuuruusoperaattori `===` vertaa yhtäsuuruutta ilman tyyppimuunnosta.**

Toisin sanoen, jos `a` ja `b` ovat eri tyyppiä, `a === b` palauttaa heti `false` yrittämättä muuntaa niitä.

Kokeillaan:

```js run
alert( 0 === false ); // false, koska tyypit ovat eri
```

On myös "tiukka erisuuruusoperaattori" `!==`, joka vastaa operaattoria `!=`.

Tiukka yhtäsuuruusoperaattori on vähän pidempi kirjoittaa, mutta siitä näkee selvästi, mitä tapahtuu, ja se jättää vähemmän tilaa virheille.

## Vertailu arvoihin null ja undefined

Kun `null` tai `undefined` vertaillaan muihin arvoihin, tulos ei ole aina intuitiivinen.

Tiukassa yhtäsuuruusvertailussa `===`
: Nämä arvot ovat erisuuret, koska kumpikin on eri tyyppiä.

    ```js run
    alert( null === undefined ); // false
    ```

Löyhässä vertailussa `==`
: On erityinen sääntö. Nämä kaksi ovat "suloinen pari": ne ovat yhtä suuret keskenään (operaattorin `==` mielessä), mutta eivät minkään muun arvon kanssa.

    ```js run
    alert( null == undefined ); // true
    ```

Matemaattisissa ja muissa vertailuissa `< > <= >=`
: `null/undefined` muunnetaan luvuiksi: `null` muuttuu luvuksi `0`, kun taas `undefined` muuttuu arvoksi `NaN`.

Katsotaan nyt muutamaa hassua asiaa, joita tapahtuu, kun näitä sääntöjä sovelletaan. Ja mikä tärkeämpää, miten niiden kanssa ei joudu ansaan.

### Outo tulos: null ja 0

Verrataan arvoa `null` nollaan:

```js run
alert( null > 0 );  // (1) false
alert( null == 0 ); // (2) false
alert( null >= 0 ); // (3) *!*true*/!*
```

Matemaattisesti tämä on outoa. Viimeinen tulos väittää, että "`null` on suurempi tai yhtä suuri kuin nolla", joten jommankumman yllä olevista vertailuista pitäisi olla `true`, mutta molemmat ovat false.

Syy on se, että yhtäsuuruusvertailu `==` ja vertailut `> < >= <=` toimivat eri tavoin. Vertailut muuntavat arvon `null` luvuksi ja käsittelevät sitä lukuna `0`. Siksi (3) `null >= 0` on true ja (1) `null > 0` on false.

Toisaalta yhtäsuuruusvertailu `==` on määritelty arvoille `undefined` ja `null` niin, että ilman mitään muunnoksia ne ovat yhtä suuret keskenään eivätkä ole yhtä suuria minkään muun kanssa. Siksi (2) `null == 0` on false.

### Vertailukelvoton undefined

Arvoa `undefined` ei pitäisi verrata muihin arvoihin:

```js run
alert( undefined > 0 ); // false (1)
alert( undefined < 0 ); // false (2)
alert( undefined == 0 ); // false (3)
```

Miksi se inhoaa nollaa niin paljon? Aina false!

Saamme nämä tulokset, koska:

- Vertailut `(1)` ja `(2)` palauttavat `false`, koska `undefined` muunnetaan arvoksi `NaN`, ja `NaN` on erityinen numeerinen arvo, joka palauttaa `false` kaikissa vertailuissa.
- Yhtäsuuruusvertailu `(3)` palauttaa `false`, koska `undefined` on yhtä suuri vain arvojen `null` ja `undefined` kanssa, eikä minkään muun arvon.

### Vältä ongelmat

Miksi kävimme nämä esimerkit läpi? Pitäisikö nämä erikoisuudet muistaa koko ajan? Ei oikeastaan. Nämä hankalat asiat tulevat ajan mittaan vähitellen tutuiksi, mutta on olemassa varma tapa välttää niihin liittyvät ongelmat:

- Suhtaudu erityisellä varovaisuudella kaikkiin vertailuihin arvojen `undefined/null` kanssa, paitsi tiukkaan yhtäsuuruusvertailuun `===`.
- Älä käytä vertailuja `>= > < <=` muuttujan kanssa, joka voi olla `null/undefined`, ellet ole todella varma siitä, mitä teet. Jos muuttujalla voi olla näitä arvoja, tarkista ne erikseen.

## Yhteenveto

- Vertailuoperaattorit palauttavat totuusarvon.
- Merkkijonoja verrataan kirjain kirjaimelta "sanakirjajärjestyksessä".
- Kun eri tyyppisiä arvoja verrataan, ne muunnetaan luvuiksi (paitsi tiukassa yhtäsuuruusvertailussa).
- Arvot `null` ja `undefined` ovat yhtä suuret `==` itsensä ja toistensa kanssa, mutta eivät minkään muun arvon kanssa.
- Ole varovainen, kun käytät vertailuja kuten `>` tai `<` muuttujien kanssa, jotka voivat joskus olla `null/undefined`. On hyvä ajatus tarkistaa `null/undefined` erikseen.
