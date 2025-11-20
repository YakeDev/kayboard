# Kayboard - Galerie d'Inspiration Creative

Kayboard est une application web moderne qui permet de rechercher, explorer et sauvegarder des images inspirantes grace a l'API Unsplash. Pensee pour les designers, creatives et etudiants, elle offre une experience fluide, responsive et agreable, avec un systeme de favoris persistant via LocalStorage.

## Objectif du projet
Projet de TP de Web Avance (Master 2, UDBL) mettant en pratique :
- Utilisation d'une API externe (Unsplash API)
- Fondamentaux front-end modernes (HTML, CSS, JavaScript ES6+)
- Design responsive (Flexbox / CSS Grid)
- Gestion de donnees cote navigateur (LocalStorage)
- Versionnement Git/GitHub et deploiement sur GitHub Pages

## Fonctionnalites principales
- **Recherche d'images** via l'API Unsplash
- **Affichage en grille responsive** et esthetique
- **Ajout et suppression des favoris** lies a une collection (collection "Par defaut" fournie, choix ou creation d'une collection avant d'ajouter)
- **Sauvegarde automatique des favoris et collections** dans LocalStorage
- **Agrandissement des images** via un systeme de lightbox
- Interface fluide, transitions douces et messages d'etat (loader / erreurs)
- **Adaptation mobile, tablette et desktop**

## User stories (vanilla HTML/CSS/JS)
- En tant qu'utilisateur, je saisis un mot-cle et vois une grille d'images Unsplash (min. 20 resultats/req), avec loader et message d'erreur ou d'absence de resultat.
- En tant qu'utilisateur, je vois une grille responsive qui conserve les ratios d'image sur mobile/tablette/desktop.
- En tant qu'utilisateur, j'ajoute une image aux favoris uniquement en la liant a une collection : une collection "Par defaut" existe, je peux en creer d'autres, et je choisis la collection au moment d'ajouter. L'etat (favori ou non) est visible.
- En tant qu'utilisateur, je gere mes collections : creer, renommer, supprimer (sauf "Par defaut"). Les noms sont non vides et uniques.
- En tant qu'utilisateur, je retrouve mes collections et favoris apres rechargement grace a LocalStorage.
- En tant qu'utilisateur, je clique sur une image et j'ouvre une lightbox avec navigation (suivant/precedent), fermeture via bouton/ESC/clic fond, accessible au clavier.
- En tant qu'utilisateur, je vois des etats vides clairs : pas de resultats, pas de favoris dans une collection, ou aucune collection autre que "Par defaut".

## Plan de livraison (ordre recommande)
1. Structure de base + initialisation LocalStorage (collections/favoris) avec collection "Par defaut".
2. Recherche Unsplash + grille + loaders/erreurs.
3. Ajout/suppression favoris par collection avec UI de choix/creation de collection.
4. Vue favoris par collection + etats vides + gestion des collections (creer/renommer/supprimer sauf "Par defaut").
5. Lightbox + navigation clavier.
6. Responsive/polish (breakpoints, placeholders).
7. Infinite scroll (chargement des pages suivantes, protection contre requetes concurrentes, fallback bouton "Charger plus").
8. Mode sombre/clair (toggle persistant).
9. Collections avancees (multi-collection par image, vue detaillee d'une collection).
10. Suggestions auto basees sur les collections; Auth Unsplash OAuth (optionnel, hors socle vanilla).

## Stack technique
- **HTML5** - Structure semantique
- **CSS3** - Flexbox, CSS Grid, variables CSS, responsive design
- **JavaScript ES6+** - Modules, async/await, fetch API
- **Unsplash API** - Recherche d'images libres
- **LocalStorage** - Persistance des favoris et collections
- **GitHub Pages** - Hebergement

## Structure du projet
```
/ (racine)
|-- index.html
|-- style.css
|-- script.js
|-- config.js        <- contient la cle API (NE PAS publier)
|-- .gitignore
|-- README.md
```

### Exemple de `.gitignore` :
```
config.js
```

## Configuration de l'API Unsplash
1. Creer un compte developpeur : https://unsplash.com/developers
2. Creer une nouvelle application
3. Recuperer la cle d'acces (Access Key)
4. Creer un fichier `config.js` a la racine :
```js
const UNSPLASH_ACCESS_KEY = "VOTRE_CLE_ICI";
```
NB : **Ne jamais commiter ce fichier.**

## Lancer le projet en local
1. Cloner le depot :
```
git clone https://github.com/votre-nom/kayboard.git
```
2. Ajouter votre fichier `config.js` (non fourni dans le repo)
3. Ouvrir `index.html` dans un navigateur moderne
4. La recherche est fonctionnelle instantanement une fois la cle configuree

## Deploiement sur GitHub Pages
1. Aller dans **Settings > Pages**
2. Selectionner la branche `main` et le dossier `/root`
3. Enregistrer
4. L'app sera accessible via :
```
https://votre-nom.github.io/kayboard
```

## Fonctionnement global de l'app
### Recherche
- L'utilisateur saisit un mot-cle
- La fonction `fetchImages()` interroge l'API Unsplash
- Les resultats sont affiches dans une grille responsive, avec loader et message si aucun resultat

### Collections & favoris
- Le clic sur l'icone ajoute/supprime l'image d'une collection; "Par defaut" est toujours disponible
- L'utilisateur peut choisir ou creer une collection avant d'ajouter
- Les favoris sont stockes par collection dans LocalStorage
- Affichage automatique dans la section dediee, filtree par collection

### Lightbox
- L'utilisateur clique sur une image pour l'afficher en grand
- Interface centree, fond assombri, navigation suivant/precedent, bouton fermer, ESC et clic fond

## Ameliorations futures (Roadmap)
- Defilement infini (infinite scroll) pour charger les images au fur et a mesure
- Mode sombre / clair dynamique avec toggle persistant
- Boards/collections personalisees : multi-collection par image, vue detaillee de collection (stats, actions)
- Suggestions automatiques basees sur les collections (tags/termes frequents)
- Systeme d'authentification via Unsplash OAuth

## Auteur
**Eric Kayembe (Kayboard)**  
Master 2 Communication & Multimedia - Universite Don Bosco de Lubumbashi

## Licence
Projet academique - libre d'utilisation a but educatif.

## Remerciements
- Unsplash pour son API open et de haute qualite
- UDBL & le cours de Web Avance pour le cadre pedagogique
