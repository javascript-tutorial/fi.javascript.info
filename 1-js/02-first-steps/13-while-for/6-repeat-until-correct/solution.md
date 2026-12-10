
```js run demo
let num;

do {
  num = prompt("Syötä luku, joka on suurempi kuin 100", 0);
} while (num <= 100 && num);
```

`do..while`-silmukka toistuu niin kauan kuin molemmat tarkistukset tulkitaan todeksi:

1. Tarkistus `num <= 100`: syötetty arvo ei vielä ole suurempi kuin `100`.
2. Tarkistus `&& num` on epätosi, kun `num` on `null` tai tyhjä merkkijono. Silloin myös `while`-silmukka pysähtyy.

P.S. Jos `num` on `null`, `num <= 100` on `true`, joten ilman toista tarkistusta silmukka ei pysähtyisi, kun käyttäjä painaa Peru-painiketta. Molemmat tarkistukset tarvitaan.
