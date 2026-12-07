Vastaus: ensimmäinen ja kolmas suoritetaan.

Yksityiskohdat:

```js run
// Suoritetaan.
// Lausekkeen -1 || 0 tulos = -1, tulkitaan todeksi
if (-1 || 0) alert( 'ensimmäinen' );

// Ei suoriteta
// -1 && 0 = 0, tulkitaan epätodeksi
if (-1 && 0) alert( 'toinen' );

// Suoritetaan
// Operaattorilla && on korkeampi etusija kuin operaattorilla ||,
// joten -1 && 1 suoritetaan ensin, jolloin saadaan ketju:
// null || -1 && 1  ->  null || 1  ->  1
if (null || -1 && 1) alert( 'kolmas' );
```

