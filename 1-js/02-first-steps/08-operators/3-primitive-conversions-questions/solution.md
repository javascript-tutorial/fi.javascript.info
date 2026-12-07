
```js no-beautify
"" + 1 + 0 = "10" // (1)
"" - 1 + 0 = -1 // (2)
true + false = 1
6 / "3" = 2
"2" * "3" = 6
4 + 5 + "px" = "9px"
"$" + 4 + 5 = "$45"
"4" - 2 = 2
"4px" - 2 = NaN
"  -9  " + 5 = "  -9  5" // (3)
"  -9  " - 5 = -14 // (4)
null + 1 = 1 // (5)
undefined + 1 = NaN // (6)
" \t \n" - 2 = -2 // (7)
```

1. Yhteenlasku merkkijonon kanssa `"" + 1` muuntaa luvun `1` merkkijonoksi: `"" + 1 = "1"`, ja sitten lausekkeeseen `"1" + 0` sovelletaan samaa sääntöä.
2. Vähennyslasku `-` (kuten useimmat matemaattiset operaatiot) toimii vain luvuilla, joten se muuntaa tyhjän merkkijonon `""` luvuksi `0`.
3. Yhteenlasku merkkijonon kanssa liittää luvun `5` merkkijonon perään.
4. Vähennyslasku muuntaa aina luvuiksi, joten se tekee merkkijonosta `"  -9  "` luvun `-9` (ympäröivät välilyönnit jätetään huomiotta).
5. `null` muuttuu lukumuunnoksessa luvuksi `0`.
6. `undefined` muuttuu lukumuunnoksessa arvoksi `NaN`.
7. Kun merkkijono muunnetaan luvuksi, sen alusta ja lopusta poistetaan tyhjämerkit. Tässä koko merkkijono koostuu tyhjämerkeistä, kuten `\t`, `\n` ja niiden välissä oleva "tavallinen" välilyönti. Siksi se muuttuu tyhjän merkkijonon tavoin luvuksi `0`.
