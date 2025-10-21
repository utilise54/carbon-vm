# Calculateur d'Empreinte CO2 pour VM (carbon-vm)

Un outil simple en HTML/JS pour estimer l’empreinte carbone annuelle d’une machine virtuelle (VM), en combinant l’empreinte opérationnelle (selon l’intensité carbone horaire RTE) et l’empreinte de fabrication amortie.

## Démo locale

- Ouvrez le fichier public/index.html dans un navigateur moderne.
- Le fichier public/carbon.csv (intensité carbone par pas de 15 min pour 2023) est chargé automatiquement.

Aucune installation n’est nécessaire (tout est en front, via CDN: TailwindCSS, Chart.js et KaTeX).

## Fonctionnalités

- Deux modes d’utilisation:
  - Mode simple: vous saisissez vCPU et heures actives moyennes par jour.
  - Mode avancé: paramètres détaillés VM/serveur et planificateur d’activité.
- Planificateur d’activité (heures, jours, mois) avec boutons:
  - Tout sélectionner / Tout désélectionner pour chaque section (heures, jours, mois).
- Graphique de l’empreinte journalière (Chart.js).
- Affichage des équations en LaTeX rendu avec KaTeX pour une présentation lisible.

## Paramètres principaux (mode avancé)

- vCPUs de la VM, vCPUs physiques du serveur et vCPUs alloués (pour le facteur d’amortissement).
- Puissance serveur (W) et PUE du datacenter.
- Durée de vie du serveur (ans) et empreinte de fabrication (kgCO2eq).
- Planificateur d’activité par heures/jours/mois.

## Formules utilisées (résumé)

- Empreinte opérationnelle: somme sur les pas de 15 minutes: (Puissance serveur kW × PUE × clé d’allocation VM) × Intensité carbone × 0.25 h
- Empreinte de fabrication amortie: (Empreinte fabrication / durée de vie en heures) × Heures actives × (vCPU_VM / vCPU_alloués)

Les formules sont affichées en LaTeX et rendues avec KaTeX dans la section “Équations utilisées”.

## Astuces

- Les boutons “Tout sélectionner / Tout désélectionner” permettent de configurer rapidement un profil d’activité.
- Les valeurs par défaut correspondent à une VM de bureau (9h–17h, jours ouvrés) pour démarrer rapidement.

## Dépendances CDN

- Tailwind CSS
- Chart.js
- KaTeX (katex.min.css, katex.min.js et auto-render.min.js)

Si les équations ne s’affichent pas, vérifiez la connexion réseau (CDN) et que le navigateur n’empêche pas le chargement des scripts distants.

## Déploiement CI/CD

Ce projet est configuré pour un déploiement continu sur GitLab Pages et GitHub Pages.

- **GitLab Pages**: Le déploiement est géré par le fichier `.gitlab-ci.yml`. À chaque push sur la branche `main`, le contenu du répertoire `public` est publié.

- **GitHub Pages**: Le déploiement est géré par le workflow GitHub Actions défini dans `.github/workflows/deploy-pages.yml`. De même, à chaque push sur la branche `main`, le site est construit et déployé.

Cette double configuration assure que le site est toujours à jour sur les deux plateformes.

## Licence

MIT
