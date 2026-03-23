# Ülesanne 1 

# Ülesanne 2
1. Rakenduse ülesehitus

Rakendus koosneb kahest põhiosast: backend ja frontend.

Backend (Laravel):
Vastutab andmete töötlemise ja salvestamise eest
Sisaldab markerite CRUD funktsioone (lisamine, muutmine, kustutamine)
Kasutab andmebaasi tabelit markers

Frontend (Vue + Inertia):

Kuvab kaardi Leafleti abil
Kuvab markerid kaardil
Võimaldab kasutajal lisada ja muuta markereid vormi kaudu
Kasutab dialoogi akent markerite sisestamiseks

Andmed liiguvad backendi ja frontendi vahel Inertia.js abil.

2. Kasutatud tehnoloogiad

Rakenduse arendamisel kasutati järgmisi tehnoloogiaid:

Laravel – backend ja rakenduse loogika
Vue 3 – frontend
Inertia.js – backendi ja frontendi ühendamiseks
Leaflet – kaardi kuvamiseks
OpenStreetMap – kaardi andmed
MySQL – andmebaas
Tailwind CSS – kasutajaliidese kujundus
3. Rakenduse käivitamine
Kloneeri projekt:
git clone <repo-link>
Liigu projekti kausta:
cd projekti-nimi
Paigalda sõltuvused:
composer install
npm install
Loo .env fail ja seadista andmebaas
Käivita migratsioonid:
php artisan migrate
Käivita arendusserver:
php artisan serve
npm run dev
Ava brauseris:
http://localhost:8000