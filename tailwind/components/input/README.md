# Champ texte Tailwind

Module lié dans tailwind/index.html et aligné sur la version Sass.

Variantes : six couleurs (primary, secondary, success, warning, danger, neutral),
trois tailles (sm, md, lg) et deux polices (sans, mono). Les classes BEM
correspondent à celles de Sass.

L’état d’erreur prend le dessus sur la couleur choisie. Les labels sont visibles et les
messages d’aide ou d’erreur sont reliés au champ avec aria-describedby.

Le navigateur expose :user-invalid après saisie ; aria-invalid="true" permet
à l’application hôte d’exprimer cet état. readonly reste sélectionnable ;
disabled est retiré de l’ordre de tabulation. Aucun JavaScript n’est utilisé.
