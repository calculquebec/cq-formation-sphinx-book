Survol du dépôt Git
===================

`English <../en/01-git_repos.html>`_

Nos besoins
-----------

Il y a plusieurs façons de créer des sites Web statiques hébergés sur GitHub :

- Outils génériques et flexibles, mais beaucoup est à faire pour arriver au
  présent résultat :

  - `Astro <https://astro.build/>`__
  - `Hugo <https://gohugo.io/>`__
  - `Jekyll <https://jekyllrb.com/>`__

- Outils davantage orientés vers la documentation technique et scientifique :

  - `Jupyter Book <https://jupyterbook.org/>`__ (notebooks)
  - `Quarto <https://quarto.org/>`__
    (notebooks ou fichiers `MarkDown <https://markdown.org/>`__)
  - `Sphinx <https://www.sphinx-doc.org/fr/master/index.html>`__
    (fichiers `reStructuredText
    <https://www.sphinx-doc.org/fr/master/usage/restructuredtext/>`__)

Puisque ce ne sont pas tous les ateliers qui utilisent intensivement des bouts
de code Python ou R, l’utilisation de notebooks que pour du texte formatté
n’est pas un choix optimal. Sachant que plusieurs sites de documentation
technique utilisent plutôt des fichiers reStructuredText (``*.rst``), le choix
semblait approprié pour nos matériels d’atelier à publier en ligne. Ceci dit,
ce choix n’enlève rien aux autres solutions utilisant des fichiers MarkDown.

Autre requis : pouvoir publier du matériel en français et en anglais. Sphinx
prend en charge la documentation en plusieurs langues, mais une infime
fraction de cette fonctionnalité est utilisée. On y reviendra.

Enfin, un même dépôt Git devrait contenir à la fois les exercices et les
fichiers du site Web bilingue de l’atelier. La structure du dépôt Git a donc
été choisie en conséquence.

Le dépôt Git
------------

Tel que mentionné dans la page d’accueil, le dépôt Git du présent site Web se
trouve à l’adresse suivante :

- https://github.com/calculquebec/cq-formation-sphinx-book
