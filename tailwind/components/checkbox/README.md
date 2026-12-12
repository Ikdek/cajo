# Case à cocher Tailwind

Composant accessible fondé sur une vraie entrée HTML type checkbox. Il utilise
Tailwind via @reference et @apply ; son état fonctionne sans JavaScript.

## Variantes

- Couleurs : exactement primary (Violet Nebula), secondary (Arctic Cyan),
  success (Emerald Pulse) et warning (Solar Amber).
- Tailles : sm, md, lg.
- Polices : sans (Plus Jakarta Sans), mono (JetBrains Mono).
- Valeurs par défaut : primary, md, sans.
- Préfixe : ui-checkbox--.

La case est associée à son libellé par un label englobant. Les états coché,
décoché et désactivé utilisent les états natifs du navigateur. Le focus
clavier reste visible. En mode de contraste forcé, le contrôle natif est
restauré pour conserver les couleurs système.

## Démonstration

La page Tailwind /tailwind/#checkbox présente les quatre couleurs, trois
tailles, deux polices, les états coché et désactivé, et une combinaison.
Chaque démonstration est accompagnée de son HTML.

## Vérification manuelle

Vérifier le clic sur le libellé, la navigation et l’activation avec Tab/Espace,
le focus visible, les quatre couleurs, trois tailles, deux polices et l’état
désactivé. Comparer les 24 combinaisons avec Sass lorsque le composant Sass
sera disponible.