# EduFlow — architecture légère inspirée de Likelemba

Cette version reprend volontairement l'organisation du ZIP Likelemba qui a déjà été testé avec PWABuilder.

## Structure
```
EduFlow/
├── index.html
├── manifest.json
├── sw.js
├── README.md
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    └── icon-maskable-512.png
```

## Pourquoi cette architecture ?
- Le HTML, le CSS et le JavaScript de l'application sont réunis dans `index.html`.
- Pas de dossiers `css/`, `js/`, `assets/` ni de dépendances externes à charger.
- Le manifeste ne référence que trois icônes PNG locales.
- Le service worker met en cache uniquement les six ressources locales essentielles.
- Les chemins sont relatifs, ce qui convient à un site GitHub Pages publié sous `/<nom-du-depot>/`.

## Publier sur GitHub Pages
1. Décompresser l'archive.
2. Ouvrir le dossier `EduFlow-Likelemba-Architecture`.
3. Importer **le contenu de ce dossier** directement à la racine du dépôt GitHub (pas le dossier parent lui-même).
4. Activer GitHub Pages : Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
5. Attendre le déploiement puis ouvrir `https://PSEUDO.github.io/NOM-DU-DEPOT/`.

À la racine du dépôt, `index.html`, `manifest.json`, `sw.js`, `README.md` et `icons/` doivent être visibles ensemble.

## Contrôle rapide avant PWABuilder
Remplacer les valeurs par le vrai pseudo et le vrai nom du dépôt, puis vérifier :
- `/NOM-DU-DEPOT/` : l'application s'ouvre avec son design violet.
- `/NOM-DU-DEPOT/manifest.json` : le manifeste s'affiche.
- `/NOM-DU-DEPOT/sw.js` : le service worker s'affiche.
- `/NOM-DU-DEPOT/icons/icon-192.png`
- `/NOM-DU-DEPOT/icons/icon-512.png`
- `/NOM-DU-DEPOT/icons/icon-maskable-512.png`

Chaque ressource doit répondre sans erreur 404. Ensuite seulement, saisir l'adresse publique du site GitHub Pages dans PWABuilder.

## Fonctionnalités
- 4 cours de démonstration classés par matière.
- Quiz de 5 questions avec correction immédiate.
- Suivi de progression et objectifs.
- Profil avec prénom.
- Données locales dans le navigateur.
- Mise en cache hors connexion après première visite.

## APK
Cette archive est une PWA et non un APK. PWABuilder peut générer le paquet Android à partir du site HTTPS publié. Conserver soigneusement le keystore généré pour les futures mises à jour.
