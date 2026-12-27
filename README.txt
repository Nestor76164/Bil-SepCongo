# SEP-CONGO – Plateforme de supervision des moteurs thermiques ABC

## Lancer le site
1. Décompresser l'archive.
2. Ouvrir le dossier `sep_congo_supervision`.
3. Double-cliquer sur `index.html` ou ouvrir le dossier avec VS Code puis lancer avec Live Server.

## Fichiers
- `index.html` : structure de l'application.
- `style.css` : thème sombre, mise en page responsive et composants.
- `app.js` : simulation des moteurs, graphiques, alarmes, commandes et navigation.

## Fonctionnement
Cette version est une maquette front-end. Les mesures sont simulées localement en JavaScript. Aucune base de données, API, authentification réelle, connexion IoT ou commande physique n'est configurée.
Chart.js est chargé depuis jsDelivr et les polices depuis Google Fonts ; une connexion Internet est donc nécessaire pour ces ressources externes.

## Adaptations importantes avant un déploiement réel
- Remplacer les valeurs simulées par les données issues des capteurs / passerelles.
- Définir et valider les seuils selon les spécifications techniques des moteurs ABC.
- Ne jamais relier directement des boutons web à des commandes dangereuses sans automate, interverrouillages, authentification, journalisation et dispositif d'arrêt d'urgence matériel.
- Mettre en place une API sécurisée, une gestion des rôles et une base de données adaptée.
