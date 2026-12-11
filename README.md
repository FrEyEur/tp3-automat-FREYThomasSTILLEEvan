# La boîte à excuses du dev

TP3 Automatisation, BUT Info 3.

Une application pour ajouter des excuses de développeur, voter et en tirer une au hasard.

## Équipe

| Nom | Rôle |
|---|---|
| FREY Thomas | Propriétaire du dépôt et des comptes |
| STILLE Evan | Membre du groupe |

## Production

URL : https://tp3-automat-frey-thomas-stille-evan.vercel.app

## Lancer le projet en local

Il faut Podman et Node.js 22.

Créer le volume et lancer PostgreSQL :

```bash
podman volume create excuses-data
podman run -d --name excuses-db -e POSTGRES_USER=excuses -e POSTGRES_PASSWORD=excuses -e POSTGRES_DB=excuses -v excuses-data:/var/lib/postgresql/data -p 5432:5432 docker.io/library/postgres:16
```

Créer la table et les données :

```bash
podman exec -i excuses-db psql -U excuses -d excuses < db/schema.sql
podman exec -i excuses-db psql -U excuses -d excuses < db/seed.sql
```

Copier `.env.example` en `.env.local` et mettre :

```
DATABASE_URL=postgresql://excuses:excuses@localhost:5432/excuses
```

Lancer l'application :

```bash
npm install
npm run dev
```

Ouvrir http://localhost:3000

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité | Local | Production |
|---|---|---|
| F1 — Lister les excuses | conforme | conforme |
| F2 — Ajouter une excuse | conforme | conforme |
| F3 — Voter | conforme | conforme |
| F5 — Dégainer une excuse | conforme | conforme |
| F6 — Filtrer par catégorie | conforme | conforme |
| F7 — Point de santé | conforme | conforme |

## Réponses aux questions de la partie 1

**Après suppression du conteneur, les excuses sont-elles toujours là ?**

Oui. Les données sont dans le volume `excuses-data`, pas dans le conteneur.

**Pourquoi `.env.local` n'apparaît pas dans `git status` ?**

Il est dans le `.gitignore`. On commite `.env.example` à la place. Il sert de modèle pour créer son `.env.local`.

## Fusion bloquée par la CI

Pull request avec un test volontairement faux, bloquée par la CI :
https://github.com/FrEyEur/tp3-automat-FREYThomasSTILLEEvan/pull/5
