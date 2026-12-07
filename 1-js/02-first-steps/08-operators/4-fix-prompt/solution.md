Syy on se, että prompt palauttaa käyttäjän syötteen merkkijonona.

Muuttujien arvot ovat siis `"1"` ja `"2"`.

```js run
let a = "1"; // prompt("Ensimmäinen luku?", 1);
let b = "2"; // prompt("Toinen luku?", 2);

alert(a + b); // 12
```

Merkkijonot täytyy muuntaa luvuiksi ennen `+`:aa. Sen voi tehdä esimerkiksi funktiolla `Number()` tai lisäämällä niiden eteen `+`.

Esimerkiksi heti `prompt`-kutsun edessä:

```js run
let a = +prompt("Ensimmäinen luku?", 1);
let b = +prompt("Toinen luku?", 2);

alert(a + b); // 3
```

Tai `alert`-kutsussa:

```js run
let a = prompt("Ensimmäinen luku?", 1);
let b = prompt("Toinen luku?", 2);

alert(+a + +b); // 3
```

Viimeisessä koodissa käytetään sekä unaarista että binääristä `+`:aa. Näyttää hassulta, vai mitä?
