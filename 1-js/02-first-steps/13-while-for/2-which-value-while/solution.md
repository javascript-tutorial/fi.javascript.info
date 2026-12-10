Tehtävä näyttää, miten jälkiliite- ja etuliitemuoto voivat johtaa eri tuloksiin, kun niitä käytetään vertailuissa.

1. **Arvot 1–4**

    ```js run
    let i = 0;
    while (++i < 5) alert( i );
    ```

    Ensimmäinen arvo on `i = 1`, koska `++i` ensin kasvattaa muuttujaa `i` ja palauttaa sitten uuden arvon. Ensimmäinen vertailu on siis `1 < 5`, ja `alert` näyttää `1`.

    Sen jälkeen tulevat `2, 3, 4…`: arvot näkyvät yksi toisensa jälkeen. Vertailussa käytetään aina kasvatettua arvoa, koska `++` on muuttujan edessä.

    Lopuksi `i = 4` kasvatetaan arvoon `5`, vertailu `while(5 < 5)` ei toteudu, ja silmukka pysähtyy. Arvoa `5` ei siis näytetä.
2. **Arvot 1–5**

    ```js run
    let i = 0;
    while (i++ < 5) alert( i );
    ```

    Ensimmäinen arvo on taas `i = 1`. Jälkiliitemuoto `i++` kasvattaa muuttujaa `i` ja palauttaa sitten *vanhan* arvon, joten vertailussa `i++ < 5` käytetään arvoa `i = 0` (toisin kuin vertailussa `++i < 5`).

    `alert`-kutsu on kuitenkin erillinen. Se on toinen lause, joka suoritetaan kasvatuksen ja vertailun jälkeen. Se saa siis nykyisen arvon `i = 1`.

    Sen jälkeen tulevat `2, 3, 4…`

    Pysähdytään kohtaan `i = 4`. Etuliitemuoto `++i` kasvattaisi arvoa ja käyttäisi vertailussa arvoa `5`. Tässä on kuitenkin jälkiliitemuoto `i++`. Se kasvattaa muuttujan `i` arvoon `5`, mutta palauttaa vanhan arvon. Vertailu on siis itse asiassa `while(4 < 5)`, joka on tosi, ja suoritus jatkuu `alert`-kutsuun.

    Arvo `i = 5` on viimeinen, koska seuraavassa vaiheessa `while(5 < 5)` on epätosi.
