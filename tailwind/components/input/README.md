# Champ texte Tailwind

Référence : Sass sc/feat/champTexte, commit 7fa43e6. Module lié dans
tailwind/index.html.

Variantes : exactement quatre couleurs (primary, secondary, success, warning),
trois tailles (sm, md, lg) et deux polices (sans, mono). Les classes BEM
correspondent à celles de Sass.

Danger est réservé à l’état d’erreur et prend le dessus sur la couleur choisie.
Neutre n’est pas une variante du champ texte. Les labels sont visibles et les
messages d’aide ou d’erreur sont reliés au champ avec aria-describedby.

Le navigateur expose :user-invalid après saisie ; aria-invalid="true" permet
à l’application hôte d’exprimer cet état. readonly reste sélectionnable ;
disabled est retiré de l’ordre de tabulation. Aucun JavaScript n’est utilisé.
