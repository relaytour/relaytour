---
cible: orga
type: securite
audience: interne
etat: prevu
fr:
  titre: >-
    React Router, cross-spawn et tar passent sur des versions corrigées
  texte: >-
    L'espace organisateur passe sur React Router 7.18.7, qui corrige deux
    failles de déni de service. cross-spawn passe en 7.1.2 et tar en 8.1.2.
    Ces deux paquets ne servent qu'à l'installation et à la construction.
    L'audit des dépendances de la CI bloquait toute PR depuis le 2026-12-05.
---

- `react-router` ^7.18.4 vers ^7.18.7 dans `packages/orga` (avis 1250826 et
  1250828).
- `cross-spawn` 7.0.6 vers 7.1.2 dans `yarn.lock`, par `yarn up -R` (avis
  1250823, 1251546 et 1251581). Il vient de `glob` et d'`eslint`.
- `tar` 7.5.22 vers 8.1.2 par une résolution du `package.json` racine (dix-neuf
  avis, dont 1251643). Il vient de `node-gyp`, que Yarn ajoute aux paquets
  natifs (`fsevents`, `msgpackr-extract`). `node-gyp` ne s'exécute jamais, car
  `enableScripts: false` n'autorise que Prisma et esbuild. La version 8.1.3,
  publiée moins d'un jour plus tôt, restait bloquée par la quarantaine de Yarn.
