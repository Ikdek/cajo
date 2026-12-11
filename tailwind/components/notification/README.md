# Notifications Tailwind

Implémentation reprise de `origin/sc/feat/notification` (commit `1c4c968`).
La feuille `notification.css` est liée dans `tailwind/index.html` après `docs.css`.
`docs.css` importe Tailwind ; le module utilise `@reference` et `@apply`.
Aucun JavaScript applicatif n'est nécessaire.

## Variantes

- Couleurs : `--primary`, `--secondary`, `--success`, `--warning`, `--danger`, `--neutral`.
- Tailles : `--sm`, `--md`, `--lg`.
- Polices : `--sans` (Plus Jakarta Sans), `--mono` (JetBrains Mono).
- Valeurs par défaut : primary, md, sans.
- Chaque modificateur se préfixe par `ui-notification`, par exemple `ui-notification--sm`.

L'icône, le message et la fermeture sont facultatifs. Le conteneur de contenu
reste présent. Le texte long et les chaînes sans espaces peuvent revenir à
la ligne. Les polices sont chargées par la page mère.

## Fermeture sans JavaScript

La croix est le label d'une case à cocher accessible et visuellement masquée.
Un clic ou Tab puis Espace coche le contrôle. Le sélecteur
`:has(.ui-notification__dismiss:checked)` masque uniquement sa notification.
La case reste cochée : pour recommencer la démonstration, recharger la page.
Le navigateur expose une case à cocher, pas un bouton ; ne pas lui attribuer
un rôle de bouton qui annoncerait un comportement clavier différent.

Le texte visible explique le sens du message. `role="status"` convient aux
informations ; réserver `role="alert"` aux messages urgents. Les exemples
statiques ne simulent ni requête réseau ni apparition dynamique.

## Vérification

À la racine du projet : `npm run dev`, puis `/tailwind/#notification`.
La section présente couleurs, tailles, polices, fermeture et combinaisons,
avec le HTML exact de chaque démonstration.

La référence Sass se trouve sur la branche `sc/feat/notification`, dans
`sass/components/notification/notification.scss`. Comparer dans des conteneurs
de même largeur, avec les mêmes polices et le même contenu ; la mise en page
des deux documentations est différente.

Avant intégration : compiler avec `npm run build`, comparer les 36 combinaisons
(6 couleurs × 3 tailles × 2 polices), vérifier une largeur mobile, le texte long,
la fermeture souris/clavier, le focus et la réduction des animations.


## Résultats de validation — 11 décembre 2026

- 36 combinaisons comparées avec la référence Sass à 448 px et 280 px :
  72 comparaisons d'images, sans différence de pixels dans Edge (Chromium).
- Même contenu long, même position et même fond pour les deux versions.
- 16 démonstrations dans la page Tailwind, toutes accompagnées de leur HTML.
- Fermeture souris et Tab/Espace, focus visible, fermeture limitée à la
  notification ciblée et réduction des animations vérifiés.
- Page vérifiée à 320 px et 375 px sans débordement horizontal.
- Les valeurs et la notation des mélanges Sass sont conservées dans le CSS
  Tailwind pour éviter les écarts de rendu dus aux arrondis et transparences.

Ce contrôle porte sur Edge/Chromium ; il ne constitue pas une garantie
de comparaison pixel par pixel entre tous les moteurs de navigateur.
La version Sass a été testée dans une copie séparée de sa branche : ses
fichiers et sa nouvelle documentation ne sont pas importés par ce travail.
