# Atlas – Suivi d'entraînement

Application de suivi de musculation : machines classées par muscle, séries (poids × reps), programmes d'entraînement avec mode plein écran et minuteur de récup, historique et statistiques par machine.

C'est une **PWA** (application web installable) : un seul fichier `index.html`, sans serveur ni base de données. Elle s'installe sur l'écran d'accueil du téléphone et fonctionne sans réseau.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'application |
| `manifest.webmanifest` | Nom, icône et couleurs pour l'installation |
| `sw.js` | Permet à l'appli de s'ouvrir hors connexion |
| `icons/` | Icônes de l'appli |
| `.nojekyll` | Indique à GitHub Pages de publier les fichiers tels quels |

## 1. Mettre l'appli sur GitHub

1. Crée un compte sur [github.com](https://github.com) si tu n'en as pas.
2. Clique sur **New repository**, nomme-le par exemple `atlas`, laisse-le en **Public**, puis **Create repository**.
3. Dézippe `Atlas.zip` sur ton ordi.
4. Sur la page du dépôt, clique sur **uploading an existing file** et glisse **tout le contenu** du dossier (pas le dossier lui-même) : `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `.nojekyll` et le dossier `icons`.
   - `.nojekyll` est un fichier caché : sur Mac, appuie sur `Cmd + Maj + .` dans le Finder pour le voir. S'il ne passe pas, ce n'est pas grave.
5. Clique sur **Commit changes**.

## 2. Mettre l'appli en ligne (GitHub Pages)

1. Dans le dépôt : **Settings** → **Pages**.
2. Sous **Build and deployment**, choisis **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
3. Attends 1 à 2 minutes. L'adresse de ton appli s'affiche en haut de la page :
   `https://TON-PSEUDO.github.io/atlas/`

## 3. L'installer sur ton téléphone

**iPhone (Safari obligatoire)**
1. Ouvre l'adresse dans **Safari**.
2. Touche le bouton **Partager** (carré avec une flèche).
3. Choisis **Sur l'écran d'accueil**, puis **Ajouter**.

**Android (Chrome)**
1. Ouvre l'adresse dans **Chrome**.
2. Touche le menu **⋮** en haut à droite.
3. Choisis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).

L'icône Atlas apparaît sur ton écran d'accueil. L'appli s'ouvre en plein écran, sans barre de navigateur.

## Tes données

- Tout est enregistré **sur ton téléphone** (stockage du navigateur). Rien n'est envoyé sur internet.
- Les données ne sont **pas partagées** avec la version d'Atlas hébergée sur Claude, ni entre deux téléphones.
- Si tu désinstalles l'appli ou effaces les données de Safari/Chrome, tu perds ton historique. Pense à utiliser **Historique → Sauvegarder mes données** de temps en temps : ça télécharge un fichier `.json` que tu peux remettre avec **Restaurer une sauvegarde**.

## Mettre à jour l'appli

Remplace `index.html` sur GitHub par la nouvelle version (glisser-déposer → Commit). Le téléphone récupère la mise à jour à la prochaine ouverture avec du réseau (parfois il faut fermer et rouvrir l'appli deux fois).
