# Atelier de maquettes NOVA WEB

Deux modèles illustratifs : électricien et plombier chauffagiste. Déploiement dans un Worker Cloudflare séparé du site principal. `worker.mjs` est autonome et inclut les images WebP.

## Personnalisation

L'atelier à la racine génère les liens de démonstration. Routes : `/electricien` et `/plombier`.

Paramètres (facultatifs) : `nom`, `ville`, `logo` (HTTPS), `photo` (HTTPS), `tel`, `email`, `accroche`, `description`, `couleur` (#RRGGBB). Les valeurs sont échappées avant rendu. Aucun envoi de formulaire, aucun paiement, aucune collecte de données par l'atelier. Ces aperçus publics portent une mention explicite de démonstration et noindex ; un lien n'est pas un mécanisme d'accès privé. Ne renseigner que des données professionnelles destinées à être partagées. Valider le contenu, les prestations, les coordonnées, le droit d'utiliser le logo et les photos du prospect avant publication définitive.

## Visuels

- Électricité : Pixabay, [Pexels](https://www.pexels.com/photo/electrician-fixing-an-opened-switchboard-257736/), photographie prise en 2013.
- Plomberie : Anıl Karakaya, [Pexels](https://www.pexels.com/photo/plumber-installs-pipe-fittings-6419128/), photographie prise en 2017.
- [Licence Pexels](https://www.pexels.com/license/) : les images illustrent les métiers ; elles ne représentent pas les réalisations du prospect. Remplacer par des photographies appartenant à l'entreprise dès que disponibles.

## Contrôle

`node --check worker.mjs`. Vérifier les routes et assets, la largeur 390 px, les CTA vers la section contact et la génération d'URL sur l'atelier. Ce prototype ne dispose pas encore d'une interface d'administration authentifiée ni de création automatique de fiches persistantes.

## Version 2027

Sites complets responsive. Les prestations sont configurables dans l'atelier via `service1` à `service3` et `desc1` à `desc3`. Accordéons de prestations et de FAQ, menu mobile, navigation persistante, CTA mobile, animations respectant la préférence de réduction de mouvement. Le simulateur de demande de devis ne transmet aucune donnée.

Photographies supplémentaires, toutes issues de Pexels (illustrations, non réalisations revendiquées) : [installation de prises](https://www.pexels.com/photo/an-electrician-using-pliers-to-repair-the-ac-power-plugs-and-sockets-5691590/), [éclairage](https://www.pexels.com/photo/round-shaped-lamps-in-a-living-room-4064449/), [salle de bain](https://www.pexels.com/photo/modern-bathroom-interior-with-bathtub-and-minimalist-furniture-6538889/), [raccord](https://www.pexels.com/photo/a-person-holding-brown-doorknob-7220892/).

Tests locaux sous Chromium à 390 et 1440 px : menu mobile, accordéons, parcours devis local, chargement des images, absence de débordement horizontal et erreurs JS. 
