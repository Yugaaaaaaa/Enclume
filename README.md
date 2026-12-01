<p align="center"><img src="icon-256.png" width="128" alt=""></p>

# Enclume

Éditeur de maps moderne pour **Garry’s Mod**, compatible avec Hammer : il ouvre et enregistre les fichiers `.vmf`, compile avec les outils du jeu ou les Tools++ de ficool2, et lance la map dans GMod.

## Télécharger

**[Dernière version pour Windows](../../releases/latest)** : téléchargez `Enclume-Setup-….exe` et lancez-le. L’installation se fait en un clic, avec un raccourci sur le bureau, et les fichiers `.vmf` s’ouvrent avec Enclume.

Enclume se met ensuite à jour tout seul : au démarrage, il cherche une nouvelle version ici, vérifie sa signature et l’empreinte de l’installeur, puis propose de l’installer. Les nouveautés s’affichent au premier lancement de chaque version.

Il faut Windows 10 ou 11 et Garry’s Mod installé par Steam (détecté automatiquement).

## Ce qu’il sait faire

- **Interface Hammer++** (Affichage › Interface) : thème clair ou sombre, menus, palette d’outils complète (Loupe, Caméra, Décalques, Overlays, Chemin, Cordon, Sprinkle…) et fenêtres de Hammer (Object Properties, Face Edit Sheet, Texture Browser, Run Map…), avec un menu Enclume pour nos outils ; on revient à l’interface Enclume d’un clic.
- **Outils de Chisel** : blocs tracés et faces tirées directement dans la vue 3D sur une grille 3D (droite, tournée ou posée sur une face), formes de l’outil Bloc (cylindre, pointe, sphère, arche, coin, **cylindre en displacement**), **découpe dans la vue 3D**, blocs posés sur une pente, **carve en direct** (la sélection creuse ce qu’elle traverse quand on la déplace) et carve propre, pinceau de relief coloré, chemins en displacements tracés point par point, cut de displacement qui garde le relief, nodraw automatique, extruder, extruder en arc, arrondir les arêtes (à la souris, avec aperçu en direct), fusionner des brushes, rampe d’escalier, **décompiler un BSP** en VMF éditable, câbles dessinés, noms des entités, visleaves, image en 4K ou 8K.
- **Assistant Claude** : demandez en français de poser des props, meubler une pièce, créer des entités reliées ou vérifier la map ; il cherche dans vos modèles, mesure la map, regarde la vue 3D et agit, le tout annulable d’un Ctrl+Z. Avec votre propre clé API Anthropic (payée à l’usage), ou sans clé, avec **Claude Code** et votre abonnement Claude.
- **Éclairage et optimisation en jeu** : passe d’éclairage après VRAD (occlusion ambiante, lissage), lightmaps optimisées, reflets placés et générés, décor en func_detail et portails de zone aux portes.
- **Terrain** : créer un terrain (dalles, relief, image de relief, boîte de ciel automatique), sculpter (terrasses, érosion…) et peindre le sol avec n’importe quelle texture, sans rien sélectionner.
- **Herbe** : faire pousser ou enlever l’herbe de GMod au pinceau, zone verte où elle poussera, aperçu avec les modèles de détail.
- **Ciel, brume et heure** : ciels en vignettes, brume réglée en direct, heure du jour (soleil et brume), **rendu jeu** pour voir la map comme dans GMod.
- **Vue joueur** (F6) : marcher dans la map comme dans GMod, avec collisions, saut, accroupi et noclip.
- **Outils de map** : texture automatique du terrain (herbe, roche, neige, sable), forêt automatique, pinceaux Aplanir et Rampe, nodes pour les PNJ, nodraw automatique, vignette de la map pour le menu de GMod, historique des actions.
- **Eau** : lacs et rivières au pinceau, terrain creusé, berges, terre mouillée, préréglages.
- **Chemins, routes et murs** : chemin peint au pinceau, routes avec jonctions, murs avec portes.
- **Props** : bibliothèque avec favoris et récents, pose et enfoncement, conversion prop ↔ brushes.
- **Compilation** : un bouton « Compiler et tester », vérifications de la map, erreurs expliquées, contenu des joueurs intégré au BSP ou en addon.
- **Confort** : interface violette en français, vue 3D plus fluide (carte graphique dédiée, caméra fluide), sauvegarde automatique et récupération après plantage, vol ZQSD (F2 ou ²), taille d’interface, présence Discord, mode avancé avec les outils de Hammer.

## Signaler un problème

Ouvrez une [issue](../../issues) en décrivant ce que vous faisiez, avec une capture et, si possible, le fichier `.vmf`.

---

Le code source n’est pas publié ; ce dépôt contient seulement cette page et les versions.
