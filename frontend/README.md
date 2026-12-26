# Bazart — Frontend Angular

Interface web de Bazart, marketplace dédiée aux objets rares, anciens et de collection.

## Interfaces

- Catalogue, navigation par catégories et détails des annonces.
- Gestion des publications et espace utilisateur.
- Portefeuille et interfaces de modération.

## Technologies

Angular 20 · TypeScript · PrimeNG · Firebase / AngularFire · Chart.js · RxJS

## Développement local

Prérequis : Node.js compatible avec Angular 20 et npm.

Depuis la racine du dépôt :

```bash
cd frontend
npm ci
npm start
```

Ouvrir [http://localhost:4200](http://localhost:4200). Configurer l'URL de l'API Java et les paramètres Firebase dans l'environnement de développement.

## Commandes

```bash
npm run build
npm test
```

## Structure

- `src/app/` : composants racine et configuration.
- `src/components/` : interfaces applicatives.
- `src/services/` : services et appels HTTP.
- `src/environments/` : configuration par environnement.

Consulter le [README principal](../README.md) pour démarrer Spring Boot, PostgreSQL et le service d'analyse des images.
