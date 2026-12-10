Tähän tehtävään on monta algoritmia.

Käytetään sisäkkäisiä silmukoita:

```js
Jokaiselle i:lle välillä {
  tarkista, onko i:llä jakajaa väliltä 1..i
  jos on => arvo ei ole alkuluku
  jos ei => arvo on alkuluku, näytä se
}
```

Koodi nimiötä käyttäen:

```js run
let n = 10;

nextPrime:
for (let i = 2; i <= n; i++) { // jokaiselle i:lle...

  for (let j = 2; j < i; j++) { // etsitään jakajaa..
    if (i % j == 0) continue nextPrime; // ei alkuluku, siirrytään seuraavaan i:hin
  }

  alert( i ); // alkuluku
}
```

Optimoitavaa on paljon. Voisimme esimerkiksi etsiä jakajia vain väliltä `2`–`i`:n neliöjuuri. Jos haluamme olla todella tehokkaita suurilla väleillä, täytyy kuitenkin vaihtaa lähestymistapaa ja turvautua edistyneeseen matematiikkaan ja monimutkaisiin algoritmeihin, kuten [neliöseula](https://en.wikipedia.org/wiki/Quadratic_sieve), [yleinen lukukuntaseula](https://fi.wikipedia.org/wiki/Yleinen_lukukuntaseula) jne.
