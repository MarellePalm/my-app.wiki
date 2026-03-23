
## 1. Rakenduse ülesehitus

Rakendus koosneb kahest põhiosast: backend ja frontend.

### Backend (Laravel)

* Vastutab ilmaandmete hankimise ja töötlemise eest
* Teeb päringud OpenWeather API-le
* Kasutab vahemälu (cache), et vähendada korduvaid API päringuid
* Tagastab ilmaandmed JSON formaadis

### Frontend (Vue)

* Kuvab ilmaandmed kasutajale veebilehel
* Võimaldab otsida ilma erinevate linnade ja riikide kohta
* Kuvab temperatuuri, ilma kirjelduse ja ilmastikuikooni
* Saadab päringud backendile Axios abil

Andmed liiguvad backendi ja frontendi vahel HTTP päringute kaudu.

---

## 2. Kasutatud tehnoloogiad

Rakenduse arendamisel kasutati järgmisi tehnoloogiaid:

* Laravel – backend ja rakenduse loogika
* Vue 3 – frontend
* Axios – HTTP päringute tegemiseks
* OpenWeather API – ilmaandmete saamiseks
* Laravel Cache – andmete vahemällu salvestamiseks
* MySQL – andmebaas
* Tailwind CSS – kasutajaliidese kujundus

---

## 3. Rakenduse käivitamine

### Kloneeri projekt

```bash
git clone <repo-link>
```

### Liigu projekti kausta

```bash
cd projekti-nimi
```

### Paigalda sõltuvused

```bash
composer install
npm install
```

### Loo `.env` fail ja lisa API võti

```env
OPENWEATHER_API_KEY=siia_sinu_api_voti
```

### Genereeri rakenduse võti

```bash
php artisan key:generate
```

### Käivita migratsioonid

```bash
php artisan migrate
```

### Käivita arendusserver

```bash
composer run dev
```

### Ava brauseris

```
http://localhost:8000
```

---
