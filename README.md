# Agri Tech Innovant : projet pour Bolt.new

Copie du site Claude https://claude.ai/artifact/RaygAfLjnSG4gRbdtURx8g (aucune modification de l'original).
Compte de destination : **salmatazi2012@gmail.com** (vous faites l'import vous-même ; rien ici ne demande de mot de passe).

## Ce que contient ce projet
Le vrai code du site : 10 pages (accueil, à propos, notre solution, MINI & PRO, drones & satellite, fonctionnement, tableau de bord, personnalisation, partenaires, contact), les modèles MINI et PRO, la station intelligente, les drones, Sentinel-2, le tableau de bord interactif, la personnalisation, les 12 logos partenaires, les animations, les polices et toutes les images.

| Chemin | Rôle |
|---|---|
| `index.html` | page d'entrée |
| `public/app.js` | tout le code du site (pages, menu, tableau de bord, formulaire) |
| `public/styles.css` | tous les styles |
| `public/fonts/` | polices Fraunces et Manrope (licence OFL) |
| `public/images/` | 23 images et logos |
| `public/vendor/lucide.min.js` | icônes (Lucide 0.383.0) |
| `reference/site-claude.html` | le fichier exact publié sur Claude (référence) |
| `originaux/` | vos photos et logos d'origine |
| `package.json`, `package-lock.json` | Vite 5.4.11 (seule dépendance) |

## Importer dans Bolt.new (via GitHub)
Bolt importe un projet depuis un dépôt GitHub non vide. Il n'accepte pas directement un ZIP.
1. Décompressez le ZIP. Le dossier `agri-tech-innovant` contient directement `package.json`.
2. Sur github.com, créez un dépôt (**New repository**), de préférence privé.
3. Envoyez le **contenu** du dossier (pas le ZIP) à la racine du dépôt : bouton **uploading an existing file**, glissez tous les fichiers et dossiers, puis **Commit changes**. Vérifiez que `package.json` est visible à la racine du dépôt.
4. Sur bolt.new, connectez-vous avec salmatazi2012@gmail.com. Sous la zone de chat, cliquez sur **GitHub**, autorisez Bolt si c'est la première fois, puis **Import from URL** et collez l'adresse du dépôt.
5. Bolt charge le dépôt comme nouveau projet, installe les dépendances et lance l'aperçu. Sinon, dans le terminal de Bolt : `npm install` puis `npm run dev`.

Avant toute demande à l'IA de Bolt, comparez l'aperçu avec le site Claude. Si vous lui écrivez, ajoutez : « Ne réécris pas le projet, ne change aucun texte ni aucune image ; modifie uniquement ce que je demande. »

## Lancer en local
`npm install`, `npm run dev` (aperçu), `npm run build` (dossier `dist`).

## Configuration
Aucune variable d'environnement, clé API, base de données ni service externe. Aucun secret dans l'archive.
À remplacer vous-même avant publication : l'e-mail provisoire `contact@agritechinnovant.ma` (dans `public/app.js`, constante `MAIL`) et les liens des réseaux sociaux (qui pointent vers les pages d'accueil des réseaux).
Le formulaire de contact ouvre la messagerie du visiteur (mailto). Un envoi direct demanderait un service e-mail à ajouter.
Le tableau de bord affiche des données de démonstration ; aucun capteur, drone ou satellite n'est connecté.

## Limites à connaître
- Le projet est en HTML, CSS et JavaScript simples, c'est sa vraie forme. Il n'utilise ni React ni Tailwind : ne le « modernisez » pas si vous voulez garder l'apparence exacte.
- Le projet ne contient aucun prix, car aucun n'a été fourni ni créé.
- Les logos de partenaires sont ceux que vous avez fournis : obtenez l'accord des entreprises avant publication.
- Non exportables : la conversation Claude, les anciennes versions du site et le code source de votre ancien projet Lovable.
