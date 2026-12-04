# Mes applis

Deux applis web perso, installables sur le téléphone (plein écran, avec leur icône) :

- **Moi** (`moi/`) : profil, corps (face/dos), salle (séances, programmes, évolution, rangs, mesures) et agenda
- **Argent** (`argent/`) : budget du mois (import du relevé bancaire), bourse et assurance vie

## Installer sur le téléphone
- **iPhone** : ouvrir l'appli dans Safari → Partager → « Sur l'écran d'accueil »
- **Android** : ouvrir l'appli dans Chrome → menu ⋮ → « Installer l'application »

## Données
Les données restent sur le téléphone (stockage du navigateur). Pense à faire une sauvegarde régulière : ⚙️ → « Sauvegarder mes données ».

## Structure
Chaque appli est un seul fichier `index.html` (HTML, CSS et JavaScript), avec son `manifest.webmanifest`, ses icônes et un `sw.js` qui la rend utilisable hors connexion.
