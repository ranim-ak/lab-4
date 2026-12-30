TEK-UP CODE CLUB — TP 4 CSS3
================================

Ce dossier reprend les quatre pages du TP 3 et ajoute le TP 4 CSS3.

Fichiers principaux
------------------
- index.html
- activites.html
- inscription.html
- merci.html
- css/style.css       : feuille de style externe commune aux quatre pages
- debug-css.html      : exercice de débogage avec les 7 défauts expliqués et corrigés

Conformité aux consignes du TP 4
-------------------------------
- Une seule feuille CSS externe, reliée aux quatre pages.
- Aucun attribut style ajouté dans les pages du site.
- Aucun sélecteur utilisant un id dans css/style.css.
- Le HTML du TP 3 est conservé, à l'exception de l'ajout du lien vers css/style.css.
- La règle temporaire <style> du tableau dans activites.html a été déplacée dans la feuille externe.
- Le menu principal utilise inline-block pour les éléments li.
- Les états des liens sont ordonnés : link, visited, hover, active, puis focus-visible.

Médias à ajouter
----------------
Le ZIP TP 3 fourni ne contenait pas les médias suivants. Ajoutez-les dans les chemins
déjà utilisés par le HTML si vous les avez sur votre ordinateur :
- images/logo.png
- images/video-poster.jpg
- images/atelier-web.jpg
- images/atelier-programmation.jpg
- images/hackathon.jpg
- videos/presentation.mp4
- docs/reglement.pdf

Le fichier images/separateur.svg est déjà présent.

Test
----
1. Ouvrir le dossier dans VS Code.
2. Ouvrir index.html avec Live Server.
3. Vérifier les quatre pages et les liens du menu.
4. Ouvrir F12 > Éléments > Styles / Calculé.
5. Tester la navigation au clavier avec Tab.
6. Valider les quatre pages avec le validateur HTML et css/style.css avec le validateur CSS du W3C.

Remarque
--------
Le formulaire du TP 3 reste une démonstration HTML utilisant GET ; il ne stocke
pas réellement les inscriptions. Le TP 4 porte sur la présentation CSS, pas sur
la mise en place d'un serveur.
