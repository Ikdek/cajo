# Case à cocher Tailwind

Composant accessible fondé sur une vraie entrée HTML type checkbox. Il utilise
Tailwind via @reference et @apply ; son état fonctionne sans JavaScript.

## Variantes

- Couleurs : primary, secondary, success, warning, danger et neutral.
- Tailles : sm, md, lg.
- Polices : sans (Plus Jakarta Sans), mono (JetBrains Mono).
- Valeurs par défaut : primary, md, sans.
- Préfixe : ui-checkbox--.

La case est associée à son libellé par un label englobant. Comme en Sass,
utiliser `ui-checkbox__input` suivi de `ui-checkbox__box` avec
`aria-hidden="true"`. L'ancien contrôle `ui-checkbox__control` reste pris en
charge. Les états natifs, le focus clavier et les couleurs système restent
accessibles.

## Démonstration

La page Tailwind /tailwind/#checkbox présente les six couleurs, trois
tailles, deux polices et les états coché et désactivé.
Chaque démonstration est accompagnée de son HTML.

## Vérification manuelle

Vérifier le clic sur le libellé, la navigation et l’activation avec Tab/Espace,
le focus visible, les six couleurs, trois tailles, deux polices et l’état
désactivé. Vérifier également l'ancien contrôle `ui-checkbox__control`.