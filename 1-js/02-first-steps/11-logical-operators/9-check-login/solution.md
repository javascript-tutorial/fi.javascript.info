

```js run demo
let userName = prompt("Kuka siellä?", '');

if (userName === 'Admin') {

  let pass = prompt('Salasana?', '');

  if (pass === 'TheMaster') {
    alert( 'Tervetuloa!' );
  } else if (pass === '' || pass === null) {
    alert( 'Peruttu' );
  } else {
    alert( 'Väärä salasana' );
  }

} else if (userName === '' || userName === null) {
  alert( 'Peruttu' );
} else {
  alert( "En tunne sinua" );
}
```

Huomaa pystysuuntaiset välit `if`-lohkojen sisällä. Ne eivät ole teknisesti pakollisia, mutta tekevät koodista luettavampaa.
