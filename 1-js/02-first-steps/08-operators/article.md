# Perusoperaattorit, matematiikka

Monet operaattorit ovat tuttuja koulusta. Niitä ovat esimerkiksi yhteenlasku `+`, kertolasku `*`, vähennyslasku `-` ja niin edelleen.

Tässä kappaleessa aloitamme yksinkertaisista operaattoreista ja keskitymme sitten JavaScriptin erityispiirteisiin, joita koulumatematiikassa ei käsitellä.

## Termit: "unaarinen", "binäärinen", "operandi"

Ennen kuin jatketaan, tutustutaan muutamaan yleiseen termiin.

- *Operandi* on se, johon operaattoria sovelletaan. Esimerkiksi kertolaskussa `5 * 2` on kaksi operandia: vasen operandi on `5` ja oikea operandi on `2`. Joskus operandeja kutsutaan myös "argumenteiksi".
- Operaattori on *unaarinen* eli yksipaikkainen (engl. unary), jos sillä on yksi operandi. Esimerkiksi unaarinen miinus `-` vaihtaa luvun etumerkin:

    ```js run
    let x = 1;

    *!*
    x = -x;
    */!*
    alert( x ); // -1, unaarista miinusta käytettiin
    ```
- Operaattori on *binäärinen* eli kaksipaikkainen (engl. binary), jos sillä on kaksi operandia. Sama miinus on olemassa myös binäärisessä muodossa:

    ```js run no-beautify
    let x = 1, y = 3;
    alert( y - x ); // 2, binäärinen miinus vähentää arvot toisistaan
    ```

    Tarkalleen ottaen yllä olevissa esimerkeissä on kaksi eri operaattoria, joilla on sama merkki: unaarinen miinus, joka vaihtaa etumerkin, ja binäärinen vähennyslaskuoperaattori, joka vähentää luvun toisesta.

## Matematiikka

Seuraavat matemaattiset operaatiot ovat käytettävissä:

- Yhteenlasku `+`,
- Vähennyslasku `-`,
- Kertolasku `*`,
- Jakolasku `/`,
- Jakojäännös `%`,
- Potenssiinkorotus `**`.

Neljä ensimmäistä ovat selviä, mutta `%` ja `**` kaipaavat muutaman sanan selitystä.

### Jakojäännös %

Jakojäännösoperaattorilla `%` ei ulkonäöstään huolimatta ole mitään tekemistä prosenttien kanssa.

Lausekkeen `a % b` tulos on [jakojäännös](https://fi.wikipedia.org/wiki/Jakojäännös), joka jää, kun `a` jaetaan kokonaislukujakolaskulla luvulla `b`.

Esimerkiksi:

```js run
alert( 5 % 2 ); // 1, jakojäännös, kun 5 jaetaan 2:lla
alert( 8 % 3 ); // 2, jakojäännös, kun 8 jaetaan 3:lla
alert( 8 % 4 ); // 0, jakojäännös, kun 8 jaetaan 4:llä
```

### Potenssiinkorotus **

Potenssiinkorotusoperaattori `a ** b` korottaa luvun `a` potenssiin `b`.

Koulumatematiikassa se kirjoitetaan a<sup>b</sup>.

Esimerkiksi:

```js run
alert( 2 ** 2 ); // 2² = 4
alert( 2 ** 3 ); // 2³ = 8
alert( 2 ** 4 ); // 2⁴ = 16
```

Kuten matematiikassa, potenssiinkorotusoperaattori on määritelty myös muille kuin kokonaisluvuille.

Esimerkiksi neliöjuuri on korotus potenssiin ½:

```js run
alert( 4 ** (1/2) ); // 2 (potenssi 1/2 on sama kuin neliöjuuri)
alert( 8 ** (1/3) ); // 2 (potenssi 1/3 on sama kuin kuutiojuuri)
```


## Merkkijonojen yhdistäminen binäärisellä +:lla

Tutustutaan JavaScriptin operaattoreiden ominaisuuksiin, jotka menevät koulumatematiikkaa pidemmälle.

Tavallisesti plusoperaattori `+` laskee luvut yhteen.

Jos binääristä `+`:aa kuitenkin käytetään merkkijonoihin, se yhdistää (engl. concatenate) ne:

```js
let s = "merkki" + "jono";
alert(s); // merkkijono
```

Huomaa, että jos jompikumpi operandeista on merkkijono, myös toinen muunnetaan merkkijonoksi.

Esimerkiksi:

```js run
alert( '1' + 2 ); // "12"
alert( 2 + '1' ); // "21"
```

Kuten huomaat, ei ole väliä, onko merkkijono ensimmäinen vai toinen operandi.

Tässä on monimutkaisempi esimerkki:

```js run
alert(2 + 2 + '1' ); // "41" eikä "221"
```

Tässä operaattorit toimivat yksi kerrallaan. Ensimmäinen `+` laskee yhteen kaksi lukua, joten se palauttaa `4`. Sitten seuraava `+` lisää siihen merkkijonon `1`, joten tulos on kuin `4 + '1' = '41'`.

```js run
alert('1' + 2 + 2); // "122" eikä "14"
```
Tässä ensimmäinen operandi on merkkijono, joten kääntäjä käsittelee myös kahta muuta operandia merkkijonoina. `2` liitetään merkkijonon `'1'` perään, joten tulos on kuin `'1' + 2 = "12"` ja `"12" + 2 = "122"`.

Binäärinen `+` on ainoa operaattori, joka käsittelee merkkijonoja tällä tavalla. Muut laskuoperaattorit toimivat vain luvuilla ja muuntavat operandinsa aina luvuiksi.

Tässä esimerkki vähennys- ja jakolaskusta:

```js run
alert( 6 - '2' ); // 4, muuntaa '2':n luvuksi
alert( '6' / '2' ); // 3, muuntaa molemmat operandit luvuiksi
```

## Lukumuunnos, unaarinen +

Plus `+` on olemassa kahdessa muodossa: binäärisenä, jota käytimme edellä, ja unaarisena.

Unaarinen plus eli yhteen arvoon sovellettu plusoperaattori `+` ei tee luvuille mitään. Jos operandi ei kuitenkaan ole luku, unaarinen plus muuntaa sen luvuksi.

Esimerkiksi:

```js run
// Ei vaikutusta lukuihin
let x = 1;
alert( +x ); // 1

let y = -2;
alert( +y ); // -2

*!*
// Muuntaa muut kuin luvut
alert( +true ); // 1
alert( +"" );   // 0
*/!*
```

Se tekee itse asiassa saman kuin `Number(...)`, mutta on lyhyempi.

Merkkijonoja täytyy muuntaa luvuiksi hyvin usein. Esimerkiksi HTML-lomakkeen kentistä saadut arvot ovat yleensä merkkijonoja. Entä jos haluamme laskea ne yhteen?

Binäärinen plus yhdistäisi ne merkkijonoina:

```js run
let apples = "2";
let oranges = "3";

alert( apples + oranges ); // "23", binäärinen plus yhdistää merkkijonot
```

Jos haluamme käsitellä niitä lukuina, ne täytyy ensin muuntaa ja vasta sitten laskea yhteen:

```js run
let apples = "2";
let oranges = "3";

*!*
// molemmat arvot muunnetaan luvuiksi ennen binääristä plussaa
alert( +apples + +oranges ); // 5
*/!*

// pidempi vaihtoehto
// alert( Number(apples) + Number(oranges) ); // 5
```

Matemaatikon näkökulmasta plussien runsaus voi näyttää oudolta. Ohjelmoijan näkökulmasta siinä ei kuitenkaan ole mitään erikoista: ensin sovelletaan unaarisia plussia, jotka muuntavat merkkijonot luvuiksi, ja sitten binäärinen plus laskee ne yhteen.

Miksi unaariset plussat sovelletaan arvoihin ennen binäärisiä? Kuten pian näemme, se johtuu niiden *korkeammasta etusijasta*.

## Operaattorien etusijajärjestys

Jos lausekkeessa on useampi kuin yksi operaattori, niiden suoritusjärjestys määräytyy operaattorien *etusijajärjestyksen* (engl. precedence) perusteella.

Koulusta tiedämme, että lausekkeessa `1 + 2 * 2` kertolasku lasketaan ennen yhteenlaskua. Juuri siitä etusijajärjestyksessä on kyse. Kertolaskulla sanotaan olevan *korkeampi etusija* kuin yhteenlaskulla.

Sulkeet ohittavat minkä tahansa etusijan, joten jos oletusjärjestys ei kelpaa, voimme muuttaa sitä sulkeilla. Voimme kirjoittaa esimerkiksi `(1 + 2) * 2`.

JavaScriptissa on monta operaattoria. Jokaisella operaattorilla on oma etusija-arvonsa. Operaattori, jolla on suurempi etusija-arvo, suoritetaan ensin. Jos etusija on sama, suoritusjärjestys on vasemmalta oikealle.

Tässä on ote [etusijataulukosta](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_Precedence) (sitä ei tarvitse muistaa, mutta huomaa, että unaarisilla operaattoreilla on korkeampi etusija kuin vastaavilla binäärisillä):

| Etusija | Nimi | Merkki |
|------------|------|------|
| ... | ... | ... |
| 14 | unaarinen plus | `+` |
| 14 | unaarinen miinus | `-` |
| 13 | potenssiinkorotus | `**` |
| 12 | kertolasku | `*` |
| 12 | jakolasku | `/` |
| 11 | yhteenlasku | `+` |
| 11 | vähennyslasku | `-` |
| ... | ... | ... |
| 2 | sijoitus | `=` |
| ... | ... | ... |

Kuten näemme, "unaarisen plussan" etusija-arvo on `14`, mikä on suurempi kuin "yhteenlaskun" (binäärisen plussan) `11`. Siksi lausekkeessa `"+apples + +oranges"` unaariset plussat toimivat ennen yhteenlaskua.

## Sijoitus

Myös sijoitus `=` on operaattori. Etusijataulukossa sen arvo on hyvin matala, `2`.

Siksi kun sijoitamme muuttujaan arvon, kuten `x = 2 * 2 + 1`, laskutoimitukset tehdään ensin ja vasta sitten `=` suoritetaan, jolloin tulos tallentuu muuttujaan `x`.

```js
let x = 2 * 2 + 1;

alert( x ); // 5
```

### Sijoitus = palauttaa arvon

Koska `=` on operaattori eikä mikään "maaginen" kielen rakenne, siitä seuraa kiinnostava asia.

Kaikki JavaScriptin operaattorit palauttavat arvon. Operaattoreille `+` ja `-` se on itsestään selvää, mutta se pätee myös `=`:aan.

Kutsu `x = value` kirjoittaa arvon `value` muuttujaan `x` *ja palauttaa sen sitten*.

Tässä on esimerkki, jossa sijoitusta käytetään osana monimutkaisempaa lauseketta:

```js run
let a = 1;
let b = 2;

*!*
let c = 3 - (a = b + 1);
*/!*

alert( a ); // 3
alert( c ); // 0
```

Yllä olevassa esimerkissä lausekkeen `(a = b + 1)` tulos on arvo, joka sijoitettiin muuttujaan `a` (eli `3`). Sitä käytetään sitten jatkolaskuissa.

Erikoista koodia, vai mitä? Meidän pitää ymmärtää, miten se toimii, koska joskus näemme sellaista JavaScript-kirjastoissa.

Älä kuitenkaan kirjoita koodia noin. Tällaiset temput eivät todellakaan tee koodista selkeämpää tai luettavampaa.

### Sijoitusten ketjuttaminen

Toinen kiinnostava ominaisuus on mahdollisuus ketjuttaa sijoituksia:

```js run
let a, b, c;

*!*
a = b = c = 2 + 2;
*/!*

alert( a ); // 4
alert( b ); // 4
alert( c ); // 4
```

Ketjutetut sijoitukset suoritetaan oikealta vasemmalle. Ensin lasketaan oikeanpuoleisin lauseke `2 + 2`, ja sen arvo sijoitetaan vasemmalla oleviin muuttujiin: `c`, `b` ja `a`. Lopulta kaikilla muuttujilla on sama arvo.

Luettavuuden vuoksi tällainen koodi on kuitenkin taas parempi jakaa muutamalle riville:

```js
c = 2 + 2;
b = c;
a = c;
```
Se on helpompi lukea, varsinkin kun koodia silmäillään nopeasti.

## Muuttaminen paikallaan

Usein meidän täytyy soveltaa operaattoria muuttujaan ja tallentaa uusi tulos samaan muuttujaan.

Esimerkiksi:

```js
let n = 2;
n = n + 5;
n = n * 2;
```

Tämän merkinnän voi lyhentää operaattoreilla `+=` ja `*=`:

```js run
let n = 2;
n += 5; // nyt n = 7 (sama kuin n = n + 5)
n *= 2; // nyt n = 14 (sama kuin n = n * 2)

alert( n ); // 14
```

Lyhyt "muuta ja sijoita" ‑operaattori on jokaiselle laskuoperaattorille ja bittioperaattorille: `/=`, `-=` jne.

Näillä operaattoreilla on sama etusija kuin tavallisella sijoituksella, joten ne suoritetaan useimpien muiden laskujen jälkeen:

```js run
let n = 2;

n *= 3 + 5; // oikea puoli lasketaan ensin, sama kuin n *= 8

alert( n ); // 16
```

## Kasvatus/vähennys

<!-- Otsikossa ei voi käyttää merkintää --, koska sisäänrakennettu jäsennin muuttaa sen pitkäksi viivaksi – -->

Luvun kasvattaminen tai vähentäminen yhdellä on yksi yleisimmistä numeerisista operaatioista.

Siksi sitä varten on erityiset operaattorit:

- **Kasvatus** (engl. increment) `++` kasvattaa muuttujaa yhdellä:

    ```js run no-beautify
    let counter = 2;
    counter++;        // toimii samoin kuin counter = counter + 1, mutta on lyhyempi
    alert( counter ); // 3
    ```
- **Vähennys** (engl. decrement) `--` vähentää muuttujaa yhdellä:

    ```js run no-beautify
    let counter = 2;
    counter--;        // toimii samoin kuin counter = counter - 1, mutta on lyhyempi
    alert( counter ); // 1
    ```

```warn
Kasvatusta ja vähennystä voi käyttää vain muuttujiin. Jos niitä yrittää käyttää arvoon, esimerkiksi `5++`, tulee virhe.
```

Operaattorit `++` ja `--` voi kirjoittaa joko muuttujan eteen tai sen perään.

- Kun operaattori on muuttujan perässä, se on "jälkiliitemuodossa" (engl. postfix form): `counter++`.
- "Etuliitemuodossa" (engl. prefix form) operaattori on muuttujan edessä: `++counter`.

Molemmat lauseet tekevät saman asian: kasvattavat muuttujan `counter` arvoa luvulla `1`.

Onko niillä mitään eroa? On, mutta sen näkee vain, jos käytämme `++/--`-operaattorin palauttamaa arvoa.

Selvennetään asiaa. Kuten tiedämme, kaikki operaattorit palauttavat arvon. Kasvatus ja vähennys eivät ole poikkeuksia. Etuliitemuoto palauttaa uuden arvon, kun taas jälkiliitemuoto palauttaa vanhan arvon (ennen kasvatusta tai vähennystä).

Tässä esimerkki, josta ero näkyy:

```js run
let counter = 1;
let a = ++counter; // (*)

alert(a); // *!*2*/!*
```

Rivillä `(*)` *etuliitemuoto* `++counter` kasvattaa muuttujaa `counter` ja palauttaa uuden arvon `2`. Siksi `alert` näyttää `2`.

Käytetään nyt jälkiliitemuotoa:

```js run
let counter = 1;
let a = counter++; // (*) vaihdettiin ++counter muotoon counter++

alert(a); // *!*1*/!*
```

Rivillä `(*)` *jälkiliitemuoto* `counter++` myös kasvattaa muuttujaa `counter`, mutta palauttaa *vanhan* arvon (ennen kasvatusta). Siksi `alert` näyttää `1`.

Yhteenvetona:

- Jos kasvatuksen tai vähennyksen tulosta ei käytetä, ei ole väliä, kumpaa muotoa käytetään:

    ```js run
    let counter = 0;
    counter++;
    ++counter;
    alert( counter ); // 2, yllä olevat rivit tekivät saman asian
    ```
- Jos haluamme kasvattaa arvoa *ja* käyttää operaattorin tulosta heti, tarvitsemme etuliitemuodon:

    ```js run
    let counter = 0;
    alert( ++counter ); // 1
    ```
- Jos haluamme kasvattaa arvoa, mutta käyttää sen edellistä arvoa, tarvitsemme jälkiliitemuodon:

    ```js run
    let counter = 0;
    alert( counter++ ); // 0
    ```

````smart header="Kasvatus ja vähennys muiden operaattoreiden joukossa"
Operaattoreita `++/--` voi käyttää myös lausekkeiden sisällä. Niiden etusija on korkeampi kuin useimpien muiden laskutoimitusten.

Esimerkiksi:

```js run
let counter = 1;
alert( 2 * ++counter ); // 4
```

Vertaa tähän:

```js run
let counter = 1;
alert( 2 * counter++ ); // 2, koska counter++ palauttaa "vanhan" arvon
```

Vaikka tämä on teknisesti kunnossa, tällainen merkintä tekee koodista yleensä vaikeammin luettavaa. Yksi rivi tekee monta asiaa -- ei hyvä.

Kun koodia luetaan ja sitä silmäillään nopeasti "pystysuunnassa", `counter++`-tyyppinen lause jää helposti huomaamatta, eikä ole ilmeistä, että muuttujan arvo kasvoi.

Suosittelemme tyyliä "yksi rivi -- yksi toimenpide":

```js run
let counter = 1;
alert( 2 * counter );
counter++;
```
````

## Bittioperaattorit

Bittioperaattorit (engl. bitwise operators) käsittelevät argumentteja 32-bittisinä kokonaislukuina ja toimivat niiden binääriesityksen tasolla.

Nämä operaattorit eivät ole JavaScriptille ominaisia. Ne ovat käytettävissä useimmissa ohjelmointikielissä.

Operaattorit ovat:

- AND ( `&` )
- OR ( `|` )
- XOR ( `^` )
- NOT ( `~` )
- LEFT SHIFT ( `<<` )
- RIGHT SHIFT ( `>>` )
- ZERO-FILL RIGHT SHIFT ( `>>>` )

Näitä operaattoreita käytetään hyvin harvoin, silloin kun lukuja täytyy näprätä aivan alimmalla (bittien) tasolla. Emme tarvitse näitä operaattoreita lähiaikoina, koska web-kehityksessä niille on vähän käyttöä, mutta joillakin erityisaloilla, kuten salauksessa, niistä on hyötyä. Voit lukea MDN:n [Bitwise Operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators#bitwise_operators) ‑luvun, kun tarvetta tulee.

## Pilkku

Pilkkuoperaattori `,` on yksi harvinaisimmista ja epätavallisimmista operaattoreista. Joskus sitä käytetään lyhyemmän koodin kirjoittamiseen, joten se täytyy tuntea, jotta ymmärtää, mitä koodissa tapahtuu.

Pilkkuoperaattorilla voi laskea useita lausekkeita erottamalla ne pilkulla `,`. Jokainen lauseke lasketaan, mutta vain viimeisen tulos palautetaan.

Esimerkiksi:

```js run
*!*
let a = (1 + 2, 3 + 4);
*/!*

alert( a ); // 7 (lausekkeen 3 + 4 tulos)
```

Tässä ensimmäinen lauseke `1 + 2` lasketaan ja sen tulos hylätään. Sitten `3 + 4` lasketaan ja palautetaan tuloksena.

```smart header="Pilkulla on hyvin matala etusija"
Huomaa, että pilkkuoperaattorin etusija on hyvin matala, matalampi kuin `=`:n, joten sulkeet ovat yllä olevassa esimerkissä tärkeät.

Ilman niitä lausekkeessa `a = 1 + 2, 3 + 4` suoritetaan ensin `+`, joka laskee luvut yhteen, jolloin saadaan `a = 3, 7`. Sitten sijoitusoperaattori `=` sijoittaa `a = 3`, ja loput jätetään huomiotta. Se on kuin `(a = 1 + 2), 3 + 4`.
```

Miksi tarvitsemme operaattorin, joka hylkää kaiken paitsi viimeisen lausekkeen?

Joskus sitä käytetään monimutkaisemmissa rakenteissa, jotta useita toimenpiteitä saadaan yhdelle riville.

Esimerkiksi:

```js
// kolme operaatiota yhdellä rivillä
for (*!*a = 1, b = 3, c = a * b*/!*; a < 10; a++) {
 ...
}
```

Tällaisia temppuja käytetään monissa JavaScript-sovelluskehyksissä. Siksi mainitsemme ne. Yleensä ne eivät kuitenkaan paranna koodin luettavuutta, joten niitä kannattaa harkita tarkkaan ennen käyttöä.
