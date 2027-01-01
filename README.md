# Site de Nassim Tayabi

Portfolio / CV en ligne, centré sur les applications mises en production.
Fichier unique, **statique** (HTML + CSS + JS). Aucune dépendance, aucun serveur → hébergement **gratuit**.

## Voir le site
Double-clique sur `index.html`.

## Mettre en ligne gratuitement
Le site étant 100 % statique :
- **Cloudflare Pages** ou **Netlify** : glisse-dépose le dossier `site-nassim`, c'est en ligne (URL gratuite, HTTPS).
- **GitHub Pages** : pousse ce dossier sur un dépôt GitHub, puis `Settings → Pages → Branch: main`.
  - Domaine perso (ex. `nassimtayabi.fr`, ~10 €/an) branchable ensuite.

## À garder à jour
- **Les deux liens « en production »** pointent vers Azure :
  - https://rfifiler.azurewebsites.net
  - https://agent-lvmh.azurewebsites.net
  ⚠️ **Vérifie qu'ils répondent** avant de partager le site (un App Service arrêté = lien mort = mauvais signal recruteur).
- `Nassim_Tayabi_CV.pdf` : le CV téléchargeable. Remplace le fichier pour le mettre à jour.
- Profil/compétences/parcours : section par section dans `index.html`.

## Notes
- Thème clair/sombre automatique (suit le système) + bouton de bascule.
- Responsive (téléphone compris).
