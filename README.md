# Turistični informator

[![Licenca](https://img.shields.io/badge/licenca-ISC-blue.svg)](./backend/package.json)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

Spletna aplikacija za iskanje in pregled turističnih destinacij, mest in znamenitosti. Projekt združuje sodoben React vmesnik, Express API, PostgreSQL podatkovno bazo ter orodja za migracije in testiranje.

## Funkcionalnosti

- iskanje in pregled držav ter mest,
- prikaz podrobnosti destinacij in mest,
- brskanje po znamenitostih in filtriranje po mestu, vrsti ali iskalnem izrazu,
- ogledi podrobnih podatkov o turističnih točkah,
- osnovno administrativno upravljanje držav in mest,
- REST API za dostop do turističnih podatkov.

## Tehnološki sklad

| Območje | Tehnologije |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, React Router, TanStack Query |
| Backend | Node.js, Express, TypeScript |
| Podatkovna baza | PostgreSQL 16, Knex.js |
| Testiranje | Jest, Supertest, Vitest, Testing Library |
| Razvojno okolje | Docker Compose, npm |

## Struktura projekta

```text
Turisticni_informator/
├── backend/          Express API, migracije, semena in testi
├── frontend/         React aplikacija
├── infra/            Docker Compose konfiguracija za PostgreSQL
├── run_all.ps1       Windows skripta za zagon celotnega okolja
└── README.md
```

## Predpogoji

- Node.js 20 ali novejši
- npm
- Docker Desktop
- Git

## Hitri začetek

### 1. Kloniranje projekta

```bash
git clone https://github.com/Anns2209/Turisticni_informator.git
cd Turisticni_informator
```

### 2. Zagon PostgreSQL

```bash
docker compose -f infra/docker-compose.yml up -d
```

Podatkovna baza bo na voljo na `localhost:5432`.

### 3. Nastavitev backend okolja

V mapi `backend` ustvarite datoteko `.env`:

```dotenv
DATABASE_URL=postgres://app:app@localhost:5432/tourinfo
PORT=3000
```

Nato namestite odvisnosti in pripravite podatkovno bazo:

```bash
cd backend
npm install
npm run db:migrate
npm run db:seed
```

Zaženite API:

```bash
npm run dev
```

Backend API je privzeto dostopen na `http://localhost:3000`.

### 4. Zagon frontenda

V novem terminalu:

```bash
cd frontend
npm install
npm run dev
```

Vite bo izpisal lokalni URL aplikacije, običajno `http://localhost:5173`.

### Windows: avtomatski zagon

Po potrebi je na voljo PowerShell skripta:

```powershell
.\run_all.ps1
```

> Opomba: za prenosljivo uporabo lahko `run_all.ps1` prilagodite tako, da uporablja relativno pot projekta namesto trdno nastavljene Windows poti.

## REST API

| Metoda | Končna točka | Namen |
| --- | --- | --- |
| `GET` | `/countries?q=` | Seznam ali iskanje držav |
| `GET` | `/countries/:id/cities` | Mesta izbrane države |
| `GET` | `/cities/:id` | Podrobnosti mesta |
| `GET` | `/cities/:id/images` | Slike mesta |
| `GET` | `/attractions` | Seznam znamenitosti; podprti filtri: `city_id`, `type`, `q` |
| `GET` | `/attractions/:id` | Podrobnosti znamenitosti |
| `GET` | `/admin/countries` | Seznam držav za administracijo |
| `POST` | `/admin/countries` | Dodajanje države |
| `GET` | `/admin/cities` | Seznam mest za administracijo |
| `POST` | `/admin/cities` | Dodajanje mesta |

## Testiranje

Backend:

```bash
cd backend
npm test
npm run build
```

Frontend:

```bash
cd frontend
npm test
npm run lint
npm run build
```

## Upravljanje podatkovne baze

```bash
cd backend
npm run db:migrate
npm run db:rollback
npm run db:seed
```

## Varnost in konfiguracija

- datotek `.env` ne verzionirajte,
- pred objavo ali produkcijsko uporabo zamenjajte privzete podatkovne poverilnice,
- ne objavljajte osebnih podatkov ali produkcijskih ključev,
- Docker Compose konfiguracija je namenjena lokalnemu razvojnem.
