# Infobulles Tailwind

Référence : module Sass de la branche sc/feat/infobulle (8481dbe).
Le module utilise Tailwind via @reference et @apply, sans JavaScript applicatif.
Les noms de classes BEM reprennent la convention Sass. Le déclencheur
circulaire i suit la référence visuelle Nova UI.

## Variantes

- Couleurs : primary (Violet Nebula), secondary (Arctic Cyan), success (Emerald Pulse), warning (Solar Amber).
- Tailles : sm, md, lg.
- Polices de la bulle : sans (Plus Jakarta Sans), mono (JetBrains Mono).
- Positions : au-dessus par défaut, bottom, left, right.
- Préfixe de chaque modificateur : ui-tooltip--.
- Défauts : primary, md, sans, au-dessus.

Chaque déclencheur est une icône i dans un vrai bouton type="button".
Son aria-label décrit le sujet et son aria-describedby
pointe vers l’identifiant unique de la bulle role="tooltip". L’identifiant
doit rester unique lorsqu’un exemple est recopié plusieurs fois.

## Interactions et limites héritées de Sass

- Le survol du conteneur ou le focus sur son bouton ouvre la bulle.
- Un pont CSS invisible permet de déplacer le pointeur jusqu’à la bulle.
- Tab et Maj+Tab permettent d’entrer et de sortir du déclencheur.
- Après un clic, le focus peut maintenir la bulle ouverte : quitter aussi
  le focus pour fermer, pas seulement le survol.
- Échap n’est pas géré par cette version CSS ; aucun gestionnaire clavier
  JavaScript n’est ajouté. Ne pas annoncer une conformité d’accessibilité
  complète des infobulles sur ce seul composant.
- Aucun repositionnement automatique : prévoir assez d’espace pour la
  position choisie. Largeur maximale de la bulle : 16rem, comme dans Sass.
- Ne pas mettre de bouton, lien, information indispensable ou chaîne très
  longue sans espaces dans la bulle.
- Les transitions respectent prefers-reduced-motion.

## Essai manuel

À la racine : npm run dev, puis ouvrir /tailwind/#tooltip.
Tester les quatre couleurs, trois tailles, deux polices et quatre positions,
puis le passage du
pointeur dans la bulle, puis Tab/Maj+Tab. Les démonstrations incluent
leur HTML exact. Vérifier également l’affichage à 320 et 375 px.

La référence Sass est testée dans une copie séparée de sa branche ;
les fichiers Sass et les autres composants ne sont pas importés ici.
