importance: 5

---

# Muuta 'if..else' muotoon '?'

Kirjoita `if..else` uudelleen käyttämällä useita ehto-operaattoreita `'?'`.

Luettavuuden vuoksi koodi kannattaa jakaa useammalle riville.

```js
let message;

if (login == 'Employee') {
  message = 'Hei';
} else if (login == 'Director') {
  message = 'Tervehdys';
} else if (login == '') {
  message = 'Ei tunnusta';
} else {
  message = '';
}
```
