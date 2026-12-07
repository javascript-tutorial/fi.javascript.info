

```js no-beautify
5 > 4 → true
"apple" > "pineapple" → false
"2" > "12" → true
undefined == null → true
undefined === null → false
null == "\n0\n" → false
null === +"\n0\n" → false
```

Muutamia perusteluja:

1. Selvästi tosi.
2. Sanakirjavertailu, joten epätosi. `"a"` on pienempi kuin `"p"`.
3. Taas sanakirjavertailu: ensimmäinen merkki `"2"` on suurempi kuin ensimmäinen merkki `"1"`.
4. Arvot `null` ja `undefined` ovat yhtä suuria vain keskenään.
5. Tiukka yhtäsuuruus on tiukka. Kun vertailun puolilla on eri tyypit, tulos on epätosi.
6. Samoin kuin kohdassa `(4)`, `null` on yhtä suuri ainoastaan arvon `undefined` kanssa.
7. Eri tyyppien tiukka yhtäsuuruus.
