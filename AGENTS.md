# Règles du dépôt — WarLike Browser

## Ce dépôt

Un navigateur à onglets en deux modes : une application Windows (Electron, onglets en WebViews Chromium) et une version Web de démonstration sur Cloudflare Pages (onglets en iframes, limités aux sites qui acceptent d'être intégrés). `script/main.js` règle la fenêtre et la sécurité Electron, `script/preload.js` le pont restreint, `script/renderer.js` les onglets et la navigation.

## Avant de proposer un changement

```sh
npm run check
```

Le rendu réel de l'application Electron se valide sous Windows ; les tests ne le remplacent pas.

## Interdit ici

- Affaiblir la sécurité Electron : `contextIsolation`, `sandbox`, `nodeIntegration: false`, le retrait du preload et de Node.js pour les pages distantes, la validation des URL (http/https, sans identifiants).
- Élargir le pont `browserAPI` : il ne transmet qu'une notification de nouvel onglet validée.
- Contourner les protections anti-iframe des sites, ajouter un proxy ou un serveur de navigation distant.
- Retirer l'attribut `sandbox` des iframes de la version Web, ou lire le contenu d'une page ouverte.
- Présenter les binaires comme signés ou vérifiés, ou conseiller de désactiver une protection de Windows (WL-HONEST-001).
- Charger un fichier dans `index.html` sans l'ajouter à `build.files` de `package.json` : le paquet Windows ne le contiendrait pas (le test le vérifie).
- Laisser diverger la version de `package.json` et celle de `script/preload.js`.
- Lancer le workflow de paquet Windows sans demande du propriétaire (WL-CI-001).
- Un script ou un style écrit dans la page, un `onclick="…"`, un script d'un autre site : la politique de l'interface est `script-src 'self'`, `style-src 'self'` (WL-WEB-004).

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer, publier un binaire ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
