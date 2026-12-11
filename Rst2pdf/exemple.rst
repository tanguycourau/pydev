Exmple de document rst2pdf
==========================

**Author :** Tanguy Courau

**Date :** |thedate|

.. sectnum::
.. contents:: Sommaire
   :depth: 3

.. role:: red

.. footer:: ###Page###

.. |thedate| date:: %d/%m/%Y

============

|

Introduction
------------

L'utilitaire ``rst2pdf`` permet de taduire documents au format ``rst`` vers le format ``pdf``.
C'est moins riche que latex ou sphinx mais c'est pas mal et très direct.

Le présent document  montre un certains nombre de possibilités de l'outil, à commencer par la gestion des références bibliographiques.
Il se base sur la version 0.103.1 de ``rst2pdf`` et s'exécute à l'aide de ``rst2pdf exemple.rst -s mystyle  -v``.

Bibliographie
-------------

Par exemple, la méthode décrite par Knuth `[1] <ref1_>`_ reste une référence importante. On peut également citer
plusieurs sources [`1 <ref1_>`_, `2 <ref2_>`_].

Math
----

On peut faire des  ``:math:`` inline : :math:`e^{i\pi}+1=0`. La directive ``:math:`` produit des images et ce n'est
pas très joli, il est préférable d'utiliser l'alphabet grec quand c'est possible : e\ :sup:`iπ` +1=0, avec  |pi| > 1.


On peut écrire également des équations sur plusieurs lignes si besoin :

.. math::

   \sin^2\theta+\cos^2\theta=1 \quad \mathrm{ et } \quad \int_0^1 xdx=1/2

   E = mc^2

.. raw:: pdf
	 
   PageBreak

Il est possible de numéroter les équations à l'aide d'un compteur et d'un tableau sans bordure.

.. class:: borderlesstable
	   
   +-------------------------------------------+--------------------+	   
   | .. math::                                 |  \(:counter:`eq`\) |
   |                                           |                    |
   |    E= mc^2                                |                    |
   |                                           |                    |
   +-------------------------------------------+--------------------+
   | .. math::                                 |                    |
   |                                           |  \(:counter:`eq`\) |
   |    e^{i\pi}+1=0                           |                    |
   |                                           |                    |
   +-------------------------------------------+--------------------+

.. |pi|  unicode:: U+03C0 
.. |Delta| unicode:: U+0394
.. |Phi|  unicode:: U+03A6
.. |varphi| unicode:: U+03C6		    
.. |phi| unicode:: U+03D5
	  
.. note::
   
   Il y a un problème avec (\\pi, \\Delta, \\Phi, \\varphi, \\phi)  : π, Δ, Φ, φ, ϕ   ou (|pi|, |Delta|, |Phi|, |varphi|, |phi|) selon
   l'environnement informatique et le choixde la fonte associée à ``matplotlib`` :

   | ``import matplotlib.font_manager as fm``
   | ``fonts = sorted(set(f.name for f in fm.fontManager.ttflist))``

   La fonte **arial** est satisfaisante, la commande ``pdffont exemple.pdf`` permet d'identifier les fontes dans un document pdf.

Formattage et configuration
---------------------------

On peut forcer les espaces verticaux entre des lignes à l'aide du caractère ``|``.

|

et insérer des sauts de page avec la directive ::

   .. raw:: pdf
	    
      PageBreak

.. class:: red

   Ceci est un paragraphe en rouge qui peut

   s'étaler sur plusieurs lignes !

On peut aussi ecrire des mots :red:`en rouge` sous réserve d'avoir déclaré dans le fichier ``rst`` ::

  ..role:: red
  
et d'avoir créé un fichier style ``mystyle`` qui contient :

.. code-block:: yaml

   styles:
     red:
      textColor: red
      fontSize: 11

et enfin un fichier de config ``~/.rsr2pdf/config`` qui contient :

.. code-block:: ini

   [general]
   # Language to be used for hyphenation support
   language="fr"

Tout cela permet de traduire le fichier ``exemple.rst`` à l'aide de la commande :

.. code-block:: bash

   # le fichier mystyle contient les éléments personnalisés
   rst2pdf exemple.rst -s mystyle -v 

.. raw:: pdf

   PageBreak

Listes
------

Des listes imbriquées mais rendues avec un unique symbole

 - Ligne 1
 - Ligne 2
 - Ligne 3

    + Sous item 1
    + Sous item 2
   
|

Une liste *énumérée* **automatiquement**

 #. Un
 #. Deux
 #. Trois


Hyperliens
----------

 - La page web `github <https://gist.github.com/jwodder/5a9264db8c3c81dad4c01e082515a9f1#intra-document-links>`_ explicite la  gestion  des liens en détail.
 - Les titres de section du document sont accessibles directement : `Hyperliens`_, il n'est donc pas necessaire de créer une référence interne telle que  ::

    .. _hyperliensec:

Compteurs
---------

Il est possible de définir un compteur tels que l'initialisation du compteur Figure :counter:`figures`, on peut y référer à l'aide du
lien `Figure 1 <#figures-1>`_. Si on créee une seconde figure, alors le compteur s'incrémente automatiquement Figure :counter:`figures`
et on peut y référeer  à l'aide du lien `Fig. 2 <#figures-2>`_.

.. note::
   
   Le lien vers un compteur doit préciser la valeur du compteur, il n'est pas mis à jour automatiquement.

Tableaux
--------

.. table:: Table :counter:`tables:3` - Comparatif de voiliers

   +-----------+--------+--------+
   | Modèle    | LC (m) | TE (m) |
   +===========+========+========+
   | Dufour 34 | 10.28  | 1.90   |
   +-----------+--------+--------+
   | X-37      | 11.35  | 2.10   |
   +-----------+--------+--------+
   | Salona 37 | 11.29  | 2.28   |
   +-----------+--------+--------+

Le référence à `Tab. 3 <#tables-3>`_  utilise un compteur  initialisé à 3 en l'occurence. 

Codeblock
---------


L'usage du python et de tabulate permet de générer des tableaux of format ``rst`` !



.. code-block:: python
   :linenos:

   from tabulate import tabulate
   import numpy as np
   table = [["Sun",696000,1989100000],["Earth",6371,5973.6],
            ["Moon",1737,73.5],["Mars",3390,641.85]]
   head = ["Planet","R (km)", "mass (x 10^29 kg)"]
   print(tabultate(table, headers=head, tablefmt='grid'))


Note et Warning
---------------

.. note::

   Une petite note !

.. warning::

   Un joli saut de page suivi d'un trait

Et encore un lien vers le tableau `3  <#tables-3>`_ pour fin de test, on peut également accéder
à la section `8 <Tableaux_>`_  et aussi à l'équation `1 <#eq-1>`_.

Emacs
-----

Le mode ``rst`` de emacs offre des possibilités d'édition

 -  ``C-=`` permet de souligner un titre ou changer le style de décoration
 -  ``Tab`` permet de se dépalcer de façon intelligente
 -  ``M-x rst`` liste les commandes du mode ``rst``
 -  ``M-x table`` permet de gérer les options de tableaux de emacs
   
    - ``M-x table-insert`` crée un tableau, le menu table apprait après alors dans ``Tools``
    - ``M-x table-capture`` transforme un tableau saisi à la main en tableau ``rst``

-------------------------

Références
----------

.. _ref1:

[1] Knuth, D. E. The TeXbook. Addison-Wesley, 1984.

.. _ref2:

[2] Lamport, L. LaTeX: A Document Preparation System. Addison-Wesley, 1994.


