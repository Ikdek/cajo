# Notifications Tailwind

Implémentation reprise de `origin/sc/feat/notification` (commit `1c4c968`).
La feuille `notification.css` est liée dans `tailwind/index.html` après `docs.css`.
`docs.css` importe Tailwind ; le module utilise `@reference` et `@apply`.
Aucun JavaScript applicatif n'est nécessaire.

## Variantes

- Couleurs : primary (Violet Nebula), secondary (Arctic Cyan), success (Emerald Pulse), warning (Solar Amber).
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

Avant intégration : compiler avec `npm run build`, comparer les 24 combinaisons
(4 couleurs × 3 tailles × 2 polices), vérifier une largeur mobile, le texte long,
la fermeture souris/clavier, le focus et la réduction des animations.


## État de validation

Le rapport de validation précédent portait sur six couleurs, dont danger et
neutral. Ces variantes ont été retirées de cette version afin de respecter
les quatre palettes imposées par la référence. Les anciens résultats ne
valident donc pas le code actuel.

Après cette correction, comparer les 24 combinaisons (4 couleurs × 3 tailles ×
2 polices) avec la référence Sass, puis revérifier fermeture, focus clavier,
contenu long, mise en page mobile et réduction des animations. Aucun résultat
visuel n'est déclaré pour cette nouvelle version avant ces contrôles.
