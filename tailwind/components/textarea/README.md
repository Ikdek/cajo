# Zone de texte Tailwind

Composant autonome pour saisir un texte sur plusieurs lignes. Il utilise Tailwind
via @reference et @apply et ne requiert aucun JavaScript.

## Variantes

- Couleurs : primary, secondary, success, warning, danger et neutral.
- Tailles : sm, md, lg.
- Polices : sans (Plus Jakarta Sans) et mono (JetBrains Mono).
- Valeurs par défaut : primary, md, sans.
- Préfixe : ui-textarea--.

Le label est associé au id du textarea. Le redimensionnement vertical reste
natif ; disabled le désactive. L’état d’erreur est indiqué par aria-invalid=true
et doit toujours être accompagné d’un message explicite, relié au champ avec
aria-describedby. Aucun texte essentiel ne doit être transmis uniquement par
la couleur.

## Démonstration

La page Tailwind /tailwind/#textarea montre les six couleurs, trois tailles,
deux polices et les états accessibles. Chaque exemple inclut son code HTML.

## Vérification manuelle

Vérifier le rendu à 320 px et 375 px, la saisie longue, le redimensionnement,
le focus clavier, les six couleurs, les trois tailles, les deux polices,
l’état désactivé et l’état d’erreur.