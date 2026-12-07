Vastaus: `1` ja sitten `undefined`.

```js run
alert( alert(1) && alert(2) );
```

Funktion `alert` kutsu palauttaa `undefined` (se vain näyttää viestin, joten sillä ei ole mielekästä paluuarvoa).

Siksi `&&` käy läpi vasemman operandin (tulostaa `1`) ja lopettaa heti, koska `undefined` on epätodeksi tulkittava arvo. `&&` etsii epätodeksi tulkittavaa arvoa ja palauttaa sen, joten se on valmis.

