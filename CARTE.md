# Carte du code — Budget Flow

À lire en premier. Tout est dans `index.html` (styles, textes, scripts) : chercher le repère avec `grep -n`, puis ne lire que ce passage.

Site : https://thousandlabs.github.io/Budget-Flow/ — Dépôt : https://github.com/ThousandLabs/Budget-Flow

| Sujet | Repère dans `index.html` |
|---|---|
| Couleurs, thème clair / sombre | `:root` et `[data-theme="dark"]` (début des styles) ; la refonte est à la fin des styles : `9. REFONTE` |
| Montants affichés, mode discret | `const fmt`, `var HIDE`, action `toggle-hide` |
| Icônes au trait | `const ICONS`, `const icon` |
| Données par défaut, catégories | `const defaultData`, `DEFAULT_CATS`, `PRO_CATS` |
| Portefeuilles (perso, commerce, projet) | `WKEY`, `function loadW` |
| Chargement et sauvegarde | `function load`, `function save`, `function cleanData` |
| Licence, essai gratuit 72 h, code | `TRIAL_MS`, `function getLic`, `function renderLock` |
| Écran d'accueil de l'appli (avant activation) | `tlwHTML` |
| Menu latéral, mode simple / complet | `const VIEWS`, `ADV_VIEWS`, `navViews` |
| Barre du bas | `function buildNav` |
| Menu « Plus » | action `more` |
| Accueil | `views.dash` |
| Entrées, sorties, journal | `views.entrees`, `views.sorties`, `views.journal` |
| Projections, simulateur, secours | `views.proj`, `views.sim`, `views.secours` |
| Objectifs, bilan du mois | `views.objectifs`, `views.bilan` |
| Guide d'utilisation | `const GUIDE`, `views.guide` |
| Réglages, sauvegarde | `views.reglages` |
| Tous les clics | `const actions` |
| Mode hors ligne, version du cache | `sw.js` › `CACHE` |
| Brochure | `outils/brochure/brochure.html` (captures à côté), imprimée en PDF A4 vers `Budget-Flow-presentation.pdf` |
| Site de secours : adresses, clés reprises, transfert | `secours.js` › `CLES`, `LIC`, `TLSEC` ; page d'arrivée `secours.html` |

## À chaque changement visible

1. `sw.js` : changer le numéro dans `CACHE`. Sans cela, personne ne reçoit la mise à jour.
2. Guide : ajouter ou corriger l'entrée dans `const GUIDE`.
3. Brochure : la refaire si une grande fonction ou un prix change.

## Pièges connus

- Ne jamais renommer `budgetflow_wallets`, `budgetflow_hide` ni les clés de données : les utilisateurs perdraient leurs données.
- Un nouveau champ de réglage va dans `defaultData().settings`.
- Les emojis restants dans le code sont remplacés à l'affichage par des icônes au trait : ne pas en ajouter de nouveaux.
- Texte venant de l'utilisateur : toujours `esc()`.
- Les applis Thousand Labs partagent le même domaine : ne toucher qu'aux caches `budget-flow-v`.

## Mise en ligne

GitHub Pages, branche principale, sans compilation. Auteur des enregistrements : Thousand Labs.

Copie de secours : https://thousandlabs.pages.dev/Budget-Flow/ (Cloudflare), refaite toute seule quelques minutes après chaque envoi sur `main` par le programme « miroir » du compte Cloudflare.
