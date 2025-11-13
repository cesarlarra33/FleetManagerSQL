# Gestion d'une flotte de camions

![Aperçu de l'interface](docs/images/image.png)

## Description
Ce projet est un système de gestion de base de données (SGBD) libre développé dans le cadre de la deuxième année à l'ENSEIRB. Il a pour objectif de fournir une solution simple et efficace pour la gestion de flotte de camions.


## Prérequis d'installation
- Node.js ≥ 18 
- PostgreSQL ≥ 14 

## Créer la base de données 
Le fichier `.env` fourni est prêt pour un usage local.

1. Démarrer PostgreSQL (macOS/Homebrew)
```bash
brew services start postgresql@14
```

2. Créer la base `camion`
```bash
createdb camion
```

3. Créer le schéma et les données d'exemple
```bash
psql -d camion -f sql/create.sql
psql -d camion -f sql/insert.sql
```

4. (optionnel) Réinitialiser la base
```bash
psql -d camion -f sql/drop.sql
```

## Utilisation de l'application en local

1. Installer les dépendances

```bash
npm install
```

2. Lancer le serveur (préféré)

```bash
node server.js
```

ou via npm:

```bash
npm start
```

3. Ouvrir l'application dans le navigateur

http://localhost:8080/



## Auteurs
- **Maulard Jules**
- **Derache Cédric**
- **César Larraguetta**
- **Francois Mathieu**



