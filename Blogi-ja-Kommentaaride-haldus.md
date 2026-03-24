## Rakenduse ülesehitus

Rakendus on loodud kasutades Laravel backendi ja Vue frontend’i koos Inertia.js-ga. Rakendus järgib MVC arhitektuuri, kus andmeid hallatakse mudelite ja kontrollerite kaudu ning kasutajaliides on realiseeritud Vue komponentidega.

Peamised osad:

* **Backend (Laravel)** – vastutab andmete töötlemise ja API loogika eest
* **Frontend (Vue + Inertia)** – kuvab kasutajaliidest ja suhtleb backendiga
* **Andmebaas (SQLite)** – salvestab kasutajad, postitused ja kommentaarid

---

## Kasutatud tehnoloogiad

* Laravel
* Vue 3
* Inertia.js
* Tailwind CSS
* SQLite
* Composer
* Node.js & npm

---

## Funktsionaalsus

Rakendus sisaldab blogifunktsionaalsust, kus kasutajad saavad:

* vaadata blogipostitusi
* lisada kommentaare postitustele
* autentida (registreerimine ja sisselogimine)

Postitustele on realiseeritud täielik CRUD-funktsionaalsus:

* postituste lisamine
* postituste muutmine
* postituste kustutamine
* postituste vaatamine

Lisaks:

* administraator saab kommentaare kustutada
* tavakasutajad saavad kommentaare lisada

---

## Rakenduse käivitamine

1. Paigalda sõltuvused:

```bash
composer install
npm install
```

2. Loo .env fail:

```bash
cp .env.example .env
```

3. Genereeri rakenduse võti:

```bash
php artisan key:generate
```

4. Loo andmebaas ja käivita migratsioonid:

```bash
touch database/database.sqlite
php artisan migrate
```

5. Käivita rakendus:

```bash
composer run dev
```

6. Ava brauseris:

```
http://localhost:8000
```
