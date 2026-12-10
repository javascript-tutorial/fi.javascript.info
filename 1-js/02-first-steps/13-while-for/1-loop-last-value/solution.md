Vastaus: `1`.

```js run
let i = 3;

while (i) {
  alert( i-- );
}
```

Jokainen silmukan kierros vähentää muuttujaa `i` yhdellä. Tarkistus `while(i)` pysäyttää silmukan, kun `i = 0`.

Silmukan vaiheet muodostavat siis seuraavan sarjan ("silmukka purettuna"):

```js
let i = 3;

alert(i--); // näyttää 3, vähentää i:n arvoon 2

alert(i--) // näyttää 2, vähentää i:n arvoon 1

alert(i--) // näyttää 1, vähentää i:n arvoon 0

// valmis, while(i)-tarkistus pysäyttää silmukan
```
