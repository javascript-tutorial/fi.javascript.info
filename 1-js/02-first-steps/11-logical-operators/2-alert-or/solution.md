Vastaus: ensin `1`, sitten `2`.

```js run
alert( alert(1) || 2 || alert(3) );
```

Funktion `alert` kutsu ei palauta arvoa. Toisin sanoen se palauttaa `undefined`.

1. Ensimmäinen OR `||` käy läpi vasemman operandinsa `alert(1)`. Se näyttää ensimmäisen viestin, jossa on `1`.
2. `alert` palauttaa `undefined`, joten OR siirtyy toiseen operandiin etsiessään todeksi tulkittavaa arvoa.
3. Toinen operandi `2` tulkitaan todeksi, joten suoritus pysähtyy, `2` palautetaan ja ulompi alert näyttää sen.

`3`:a ei näytetä, koska läpikäynti ei ehdi kohtaan `alert(3)`.
