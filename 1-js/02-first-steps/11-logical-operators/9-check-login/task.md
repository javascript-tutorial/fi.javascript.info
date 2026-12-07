importance: 3

---

# Tarkista kirjautuminen

Kirjoita koodi, joka kysyy käyttäjätunnusta `prompt`-funktiolla.

Jos vierailija syöttää `"Admin"`, kysy salasanaa `prompt`-funktiolla. Jos syöte on tyhjä rivi tai `key:Esc`, näytä "Peruttu". Jos se on jokin muu merkkijono, näytä "En tunne sinua".

Salasana tarkistetaan seuraavasti:

- Jos se on "TheMaster", näytä "Tervetuloa!",
- Jokin muu merkkijono: näytä "Väärä salasana",
- Tyhjällä merkkijonolla tai perutulla syötteellä näytä "Peruttu"

Kaavio:

![](ifelse_task.svg)

Käytä sisäkkäisiä `if`-lohkoja. Kiinnitä huomiota koodin yleiseen luettavuuteen.

Vihje: kun kehotteeseen syötetään tyhjä syöte, se palauttaa tyhjän merkkijonon `''`. Näppäimen `key:ESC` painaminen kehotteessa palauttaa `null`.

[demo]
