
## Rakenduse ülesehitus

Rakendus on loodud kasutades Laravelit ja Vue.js-i. Backend on tehtud Laraveliga ning see vastutab ilma API-ga suhtlemise, andmete töötlemise ja vahemällu salvestamise eest. Frontend on loodud Vue abil ning see kuvab ilmaandmed kasutajale.

Rakenduses saab vaadata ilmaandmeid ning otsida ilma erinevate linnade kohta. Kui kasutaja sisestab linna nime, saadab Vue päringu Laravelile, mis omakorda teeb päringu OpenWeather API-le. Saadud andmed tagastatakse tagasi Vue komponendile, kus need kuvatakse koos temperatuuri, kirjelduse ja ilmastikuikooniga.

Lisaks kasutatakse vahemälu (cache), et vähendada korduvaid API päringuid ja parandada rakenduse jõudlust.

---

## Kasutatud tehnoloogiad

Rakenduses kasutati järgmisi tehnoloogiaid:

* Laravel
* Vue.js
* PHP
* JavaScript
* Axios
* OpenWeather API
* Laravel Cache

Laravelit kasutati backendi loomiseks ja API päringute töötlemiseks. Vue.js abil loodi kasutajaliides. Axios võimaldab teha HTTP päringuid frontendist backendi. OpenWeather API annab ilmaandmed ning Laravel Cache aitab neid ajutiselt salvestada.

---

## Juhised koodi käivitamiseks

1. Klooni projekt või ava olemasolev projektikaust

2. Paigalda vajalikud sõltuvused:

```bash
composer install
npm install
```

3. Loo `.env` fail ja lisa sinna vajalikud seadistused, sealhulgas API võti:

```env
OPENWEATHER_API_KEY=siia_sinu_api_voti
```

4. Genereeri rakenduse võti:

```bash
php artisan key:generate
```

5. Käivita arenduskeskkond:

```bash
composer run dev
```

6. Ava rakendus brauseris (tavaliselt http://localhost:8000/)

---