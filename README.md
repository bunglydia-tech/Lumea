# Lumea by DERMALYD

Prototype d'application de diagnostic de peau par IA avec routine de soins sur mesure, boutique intégrée (17 produits DERMALYD), suivi de progrès et abonnement flexible.

## Prérequis

- **Node.js 18 ou plus récent** : téléchargeable sur [nodejs.org](https://nodejs.org) (choisir la version « LTS »). L'installation inclut `npm`.

Pour vérifier que tout est en place, ouvrir un terminal et taper :

```bash
node --version
```

## Lancer l'application en local

Dans le dossier du projet :

```bash
npm install
npm run dev
```

Puis ouvrir l'adresse affichée (généralement `http://localhost:5173`) dans le navigateur. Sur téléphone, ouvrir la même adresse en remplaçant `localhost` par l'adresse IP de l'ordinateur (les deux appareils doivent être sur le même Wi-Fi), ou utiliser `npm run dev -- --host`.

## Déployer en ligne (gratuit)

### Option A — Vercel (recommandé)

1. Créer un compte sur [vercel.com](https://vercel.com)
2. Pousser ce dossier sur un dépôt GitHub (ou utiliser « Import Third-Party Git Repository »)
3. Sur Vercel : **Add New → Project → importer le dépôt**
4. Vercel détecte Vite automatiquement — cliquer sur **Deploy** sans rien changer
5. L'app est en ligne sur une adresse du type `lumea.vercel.app`

### Option B — Netlify

1. Créer un compte sur [netlify.com](https://netlify.com)
2. Soit connecter un dépôt GitHub, soit construire localement (`npm run build`) et glisser-déposer le dossier `dist/` sur netlify.com/drop
3. Paramètres de build si demandés : commande `npm run build`, dossier de publication `dist`

### Domaine personnalisé

Dans les réglages Vercel ou Netlify, section « Domains », ajouter par exemple `app.dermalyd.com` et suivre les instructions DNS affichées (un enregistrement CNAME chez le registrar du domaine).

## Structure du projet

```
lumea/
├── index.html          # Page racine, polices, métadonnées
├── package.json        # Dépendances et scripts
├── vite.config.js      # Configuration Vite
└── src/
    ├── main.jsx        # Point d'entrée React
    └── App.jsx         # Toute l'application (écrans, logique de routine, catalogue)
```

Les données modifiables facilement se trouvent en haut de `src/App.jsx` :

- `CATALOGUE` : les 17 produits, catégories et prix
- `construireRoutine()` : les règles de recommandation (sensibilité → Centella, préoccupation → sérum ciblé, etc.)
- `PLANS` : les trois formules d'abonnement et leurs tarifs

## Publier sur le Google Play Store

L'app est maintenant une **PWA installable** (manifeste, icônes, service worker déjà en place). Voici la suite, étape par étape.

### 1. Déployer avec un vrai nom de domaine

Le Play Store vérifie que tu es propriétaire du domaine. Déploie sur Vercel (voir plus haut) avec un domaine à toi, par exemple `app.dermalyd.com` — pas seulement `xxx.vercel.app`, même si ça fonctionne aussi pour tester.

### 2. Vérifier que l'app est bien reconnue comme installable

Une fois en ligne, ouvre l'URL avec Chrome sur Android : un bandeau ou un menu « Installer l'application » doit apparaître. Sur ordinateur, l'icône d'installation apparaît dans la barre d'adresse Chrome. Si rien n'apparaît, vérifie dans les outils de développement Chrome (onglet **Application → Manifest**) que le manifeste se charge sans erreur.

### 3. Générer le paquet Android avec PWABuilder

1. Va sur **[pwabuilder.com](https://www.pwabuilder.com)**
2. Colle l'URL de ton app déployée (ex. `https://app.dermalyd.com`)
3. PWABuilder analyse l'app et affiche un score — corrige les points signalés en rouge si besoin
4. Onglet **Android** → **Generate Package** → choisis **Google Play** (génère un fichier **.aab**, le format attendu par le Play Store, pas un .apk)
5. Télécharge le paquet ainsi que le fichier `assetlinks.json` fourni

### 4. Vérifier la propriété du domaine (Digital Asset Links)

PWABuilder te donne un fichier `assetlinks.json`. Il doit être accessible à cette adresse exacte :
```
https://app.dermalyd.com/.well-known/assetlinks.json
```
Crée un dossier `.well-known` dans `public/` et place-y ce fichier, puis redéploie. Sans cette étape, l'app s'ouvre dans un navigateur avec barre d'adresse au lieu de s'afficher comme une vraie app.

### 5. Créer le compte Google Play Developer

Sur [play.google.com/console](https://play.google.com/console) — **25 $, paiement unique**, un compte suffit pour toutes tes futures apps.

### 6. Préparer la fiche store

Éléments à réunir avant de commencer la fiche :
- **Icône** : `public/icons/icon-512.png` (déjà prête)
- **Captures d'écran** du téléphone : au moins 2, format portrait — fais des captures de l'app en fonctionnement (diagnostic, routine, boutique)
- **Graphique de couverture** (feature graphic) : 1024×500 px — à créer, aux couleurs de la marque
- **Description courte** (80 caractères) et **longue** (4000 caractères)
- **Politique de confidentialité** : héberger `politique-confidentialite-lumea.md` sur une URL publique (ex. `app.dermalyd.com/confidentialite`) — obligatoire, à renseigner dans la fiche

### 7. Le formulaire "Sécurité des données"

Étape à ne pas sous-estimer, vu que l'app traite des photos de visage. Google demande de déclarer précisément :
- Quelles données sont collectées (réponses au quiz, photo, scores) — voir le détail dans `politique-confidentialite-lumea.md`
- Si la photo est envoyée à un tiers pour traitement (oui : Anthropic, pour l'analyse) — à déclarer comme partage avec un prestataire
- Que la photo n'est pas stockée de façon permanente
- La base légale (consentement) et la possibilité de suppression

Une réponse inexacte à ce formulaire est un motif fréquent de rejet ou de suspension a posteriori — mieux vaut la faire relire par la personne qui gère la conformité RGPD.

### 8. Questionnaire de classification par âge et soumission

Google pose une série de questions sur le contenu (violence, contenu sexuel, etc. — l'app n'en a pas) pour attribuer une classification. Puis upload du `.aab`, choix des pays de diffusion, et soumission. L'examen prend généralement de quelques heures à quelques jours.



L'analyse photo appelle un serveur (`api/analyser-photo.js`) qui détient la clé API et ne l'expose jamais au navigateur. À faire une seule fois, après le premier déploiement :

1. **Créer une clé API** sur [console.anthropic.com](https://console.anthropic.com) → **API Keys** → **Create Key**. Un moyen de paiement doit être renseigné dans **Billing** : chaque analyse photo consomme quelques centimes de crédit API.
2. Sur Vercel : **Project → Settings → Environment Variables**, ajouter :
   - Nom : `ANTHROPIC_API_KEY`
   - Valeur : la clé créée à l'étape 1
   - Environnement : Production (et Preview si besoin)
3. **Redéployer** (Vercel → Deployments → ⋯ → Redeploy) pour que la variable soit prise en compte.

Sans cette configuration, l'app reste utilisable : le diagnostic fonctionne avec les réponses du quiz seules, et l'écran affiche « résultats indicatifs ».

**Limite anti-abus intégrée :** 20 analyses par heure et par adresse IP. Pour une utilisation à plus grande échelle, remplacer le compteur en mémoire (`api/analyser-photo.js`) par un vrai store partagé (Upstash Redis, par exemple) — le compteur actuel se réinitialise à chaque redéploiement et ne tient pas compte du multi-serveur.

## Limites actuelles (prototype)

- Aucune donnée n'est sauvegardée en base centrale (pas de comptes utilisateurs, pas de base de données) — seul le stockage local du navigateur est utilisé
- Les boutons « Ajouter » et les abonnements ne déclenchent pas de paiement
- Le compteur anti-abus de l'analyse photo est basique (voir ci-dessus)

Prochaines étapes prévues dans la feuille de route : back-end avec comptes utilisateurs, analyse photo par IA, paiement, conformité RGPD avec hébergement UE.
