# ADR 0001 - Socle technique des deux API

- Statut : acceptée
- Date : 2026-12-22

## Problème
Choisir un socle commun, gratuit et utilisable hors connexion sous Windows 10.

## Décision
- Node.js 24 LTS et npm
- NestJS 12 en ESM, TypeScript 6 en mode strict
- Prisma 7.10.1 avec l'adaptateur PostgreSQL
- PostgreSQL 18 installé localement
- Une base et un utilisateur PostgreSQL distincts par module
- Tests unitaires et e2e avec Vitest et Supertest

## Solutions écartées
- Docker : plus lourd sur ce poste, non nécessaire au MVP
- Base en ligne : exige une connexion
- CommonJS avec Jest : demande une option expérimentale de Node
- Prisma 8 : encore en version candidate
- TypeScript 7 : non pris en charge par les outils NestJS 12

## Inconvénients acceptés
- Vitest remplace Jest, cité dans le cahier des charges
- Les imports relatifs exigent l'extension .js
- Chaque développeur installe PostgreSQL lui-même
- Un seul serveur PostgreSQL héberge les deux bases
