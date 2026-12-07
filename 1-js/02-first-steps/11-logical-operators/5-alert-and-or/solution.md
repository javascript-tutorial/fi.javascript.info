Vastaus: `3`.

```js run
alert( null || 2 && 3 || 4 );
```

AND-operaattorin `&&` etusija on korkeampi kuin operaattorin `||`, joten se suoritetaan ensin.

Lausekkeen `2 && 3` tulos on `3`, joten lauseke muuttuu muotoon:

```
null || 3 || 4
```

Nyt tulos on ensimmäinen todeksi tulkittava arvo: `3`.

