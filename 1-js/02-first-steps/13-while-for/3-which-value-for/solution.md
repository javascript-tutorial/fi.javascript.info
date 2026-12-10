**Vastaus: arvot `0`–`4` molemmissa tapauksissa.**

```js run
for (let i = 0; i < 5; ++i) alert( i );

for (let i = 0; i < 5; i++) alert( i );
```

Sen voi helposti päätellä `for`-silmukan algoritmista:

1. Suoritetaan kerran `i = 0` ennen kaikkea muuta (begin).
2. Tarkistetaan ehto `i < 5`
3. Jos `true`, suoritetaan silmukan runko `alert(i)` ja sitten `i++`

Kasvatus `i++` on erillään ehdon tarkistuksesta (2). Se on vain yksi lause muiden joukossa.

Kasvatuksen palauttamaa arvoa ei käytetä tässä, joten `i++`:n ja `++i`:n välillä ei ole eroa.
