# Démo de Web_3d / Web_3d demo

[Français](#français) | [English](#english)

[![Promenade sur la plage de PalmIsland / Walking on the beach of PalmIsland](https://raw.githubusercontent.com/Klaatou/Web_3d/main/docs/images/PalmIsland_demo.gif)](https://klaatou.github.io/Web_3d_demo/)

## Français

Six "régions" à visiter dans le navigateur (quatre régions OpenSim, dont deux en tuiles, une galerie de photos en 3D et une salle de concert), sans rien installer : [**ouvrir la démo**](https://klaatou.github.io/Web_3d_demo/).

[**Menu des "régions" en démo**](https://klaatou.github.io/Web_3d_demo/carte.html)

- **Le projet** : [Web_3d](https://github.com/Klaatou/Web_3d) (présentation, documentation, code sous licence MIT).
- **Les régions** : PalmIsland (une île), Hobbit (un **fragment** de région : seule une partie a été sauvée dans l'OAR d'origine), ShowRoom3D (une galerie de photos en 3D, avec ses panneaux cliquables, du même genre que `galerie-photos.zip`), **Houses** : une **grande région découpée en tuiles** (une galerie de maisons sur 4 x 4 régions), **Sandbox_BMoG** (voir plus bas) et la **Salle de concert** (voir plus bas). PalmIsland et Hobbit sont reliées par des portails, et `carte.html` affiche la carte des six.
- **À essayer (nouveau, version 1.17.0)** :
  - **votre avatar** : dans les Réglages (touche `O`), une femme, un homme, un renard ou des formes simples, à la taille voulue ; ou **votre propre avatar**, un fichier GLB ou VRM, vu aussi par les autres visiteurs ;
  - **s'asseoir** : en promenade, un clic sur un objet proche, puis **S'asseoir** ;
  - **les feux et les lampes** : dans [**Hobbit**](https://klaatou.github.io/Web_3d_demo/index.html?region=hobbit/hobbit#spawn=default), un clic éteint ou rallume un feu, pour tous les visiteurs ; un clic long sur une lampe règle sa couleur, sa force et sa portée ;
  - **vos modifications** : **Menu**, puis **Versions**, enregistre sur votre disque ce que vous avez changé dans la région, et le restaure plus tard ;
  - **la vie des régions OpenSim** : lumières, flammes et particules, sons d'ambiance, objets qui tournent ou se déplacent, portes qui s'ouvrent au clic, surtout dans [**Houses**](https://klaatou.github.io/Web_3d_demo/index.html?region=houses/houses#spawn=default) et [**Hobbit**](https://klaatou.github.io/Web_3d_demo/index.html?region=hobbit/hobbit#spawn=default). La case **Nuit** des Réglages (touche `O`) montre les lampes ; chaque animation lourde peut y être coupée ;
  - **revenir en arrière** : `Retour arrière` ramène à l'endroit d'avant le dernier saut, même dans une autre région ; **Menu**, puis **Lieux**, donne la liste des endroits visités ;
  - **prendre, déplacer ou importer un objet** : en promenade, un clic sur un objet ouvre son menu ; les autres visiteurs voient le résultat.
- [**PalmIsland**](https://klaatou.github.io/Web_3d_demo/index.html?region=PalmIsland/PalmIsland#spawn=default) : une série de musiques a été ajoutée en démo de la nouvelle zone Audio disponible dans Web 3D.
- [**ShowRoom3D**](https://klaatou.github.io/Web_3d_demo/index.html?region=ShowRoom3D/ShowRoom3D#spawn=default) : sonorisé avec une série de flux réseau de plusieurs radios. Un petit **poste de radio en 3D** (un fichier `.glb` posé à part) est placé sur la zone radio : un clic dessus ouvre la fenêtre Son.
- [**Hobbit**](https://klaatou.github.io/Web_3d_demo/index.html?region=hobbit/hobbit#spawn=default) : la même petite radio en 3D, deux **écrans vidéo** (chacun joue deux clips à la suite, avec précédent / suivant, et le son à portée) et des exemples de **zones image** qui ouvrent un lien : une page web ou une vidéo YouTube dans le **mini lecteur**, une petite fenêtre flottante, sans quitter la région.
- [**Houses**](https://klaatou.github.io/Web_3d_demo/index.html?region=houses/houses#spawn=default), **une grosse région en "tuiles"** : la page affiche d'abord une vue d'ensemble légère, puis charge au fur et à mesure les morceaux (les "tuiles") proches du promeneur ; on ne télécharge jamais toute la région. Avec un lien `hop://` vers la région OpenSim SandBox de la grille BloodMoon.
- **Sandbox_BMoG, pour les PBR** : une région de la grille OpenSim **BloodMoon**, ajoutée pour montrer les **matériaux PBR** d'OpenSim 0.9.3 et leur nouvel éclairage. [**Ouvrir Sandbox_BMoG**](https://klaatou.github.io/Web_3d_demo/index.html?region=Sandbox_BMoG/Sandbox_BMoG#spawn=default). Au centre de la région, un cercle est une zone de saut : on marche dessus (ou clic, ou `E`) pour ouvrir un lien `hop://` vers la région équivalente dans la grille BloodMoon (il faut un viewer OpenSim enregistré pour `hop://` ; le navigateur demande confirmation). Merci à Vlad, propriétaire de la grille.
- **Salle de concert** : [**ouvrir la salle de concert**](https://klaatou.github.io/Web_3d_demo/index.html?region=concert/concert#spawn=default) : un **spectacle à jouer soi-même** (touche P pour entrer, bouton **DJ**, puis ▶ Jouer : écran géant, douze projecteurs, dix scènes), cinq grands tableaux et une **console DJ** (un modèle `.glb` posé à part) qui joue **53 radios**. Un clic sur la console ouvre la fenêtre Son, où l'on choisit une radio dans la liste numérotée ; chaque radio a sa pochette (un clic ouvre son site), sa description et son volume. C'est le contenu du paquet `salle-concert.zip` (voir plus bas).
- **Utilisation** : touche `P` pour se promener, `H` pour l'aide, `Retour arrière` pour revenir, `?` pour la présentation d'une région quand elle en a une.
- **Présence** : un serveur de présence, hébergé par l'auteur, permet de voir les autres visiteurs en promenade et de tchatter (la voix entre visiteurs, touche `X` pour parler, existe aussi quand le serveur la propose) ; la carte indique combien de visiteurs sont en promenade dans chaque région.
- **Téléchargement** : la première ouverture télécharge les modèles (environ 7 Mo pour PalmIsland, 18 Mo pour Hobbit, 7 Mo pour ShowRoom3D, 6 Mo pour la salle de concert, puis les images, les pochettes et les sons). Houses et Sandbox_BMoG sont en tuiles : une vue d'ensemble légère (moins de 5 Mo), puis les tuiles autour du promeneur (jusqu'à environ 200 Mo gardés en mémoire à la fois).
- **Navigateurs** : Edge et Chromium (Chrome) sont ceux avec lesquels le projet est testé ; Firefox affiche aussi les régions, avec des essais plus courts ; Safari n'a pas été essayé.
- **Origine des contenus** : les modèles viennent du site [Outworldz](https://www.outworldz.com/cgi/freesculpts.plx?q=OAR-). Ils ne sont pas couverts par la licence MIT du code. Si tu es l'auteur d'un contenu et souhaites son retrait, ouvre une *issue* sur ce dépôt : il sera retiré.

### Chez vous, sans lire toute la documentation

Trois paquets prêts à l'emploi, à télécharger sur la [page des versions](https://github.com/Klaatou/Web_3d/releases/latest) :

- **`region-simple.zip`** : votre région OpenSim (un fichier GLB) dans un navigateur.
- **`galerie-photos.zip`** : une galerie de 30 photos en 3D.
- **`salle-concert.zip`** : une salle de concert en 3D, avec une console DJ et 53 radios.

Dézipper, lire `README.txt`, double-cliquer sur le lanceur (Windows, macOS) ou taper `sh lancer-region.sh` dans un terminal (Linux). Pour aller plus loin : le [guide](https://github.com/Klaatou/Web_3d/blob/main/docs/fr/GUIDE.md) du projet [Web_3d](https://github.com/Klaatou/Web_3d).

[![Carte des régions de la démo / Map of the demo regions](https://raw.githubusercontent.com/Klaatou/Web_3d/main/docs/images/carte.jpg)](https://klaatou.github.io/Web_3d_demo/carte.html)

## English

Six "regions" to visit in the browser (four OpenSim regions, two of them tiled, a 3D photo gallery and a concert hall), with nothing to install: [**open the demo**](https://klaatou.github.io/Web_3d_demo/).

[**Demo "regions" menu**](https://klaatou.github.io/Web_3d_demo/carte.html)

- **The project**: [Web_3d](https://github.com/Klaatou/Web_3d) (overview, documentation, MIT-licensed code).
- **The regions**: PalmIsland (an island), Hobbit (a **fragment** of a region: only a part was saved in the original OAR), ShowRoom3D (a 3D photo gallery with clickable panels, of the same kind as `galerie-photos.zip`), **Houses**: a **large region split into tiles** (a gallery of houses over 4 x 4 regions), **Sandbox_BMoG** (see below) and the **Concert hall** (see below). PalmIsland and Hobbit are linked by portals, and `carte.html` shows the map of the six.
- **To try (new, version 1.17.0)**:
  - **your avatar**: in the Settings (`O` key), a woman, a man, a fox or simple shapes, at the size you want; or **your own avatar**, a GLB or VRM file, also seen by the other visitors;
  - **sitting**: when walking, a click on a nearby object, then **Sit**;
  - **fires and lamps**: in [**Hobbit**](https://klaatou.github.io/Web_3d_demo/index.html?region=hobbit/hobbit#spawn=default), a click puts a fire out or lights it again, for all the visitors; a long click on a lamp adjusts its colour, strength and range;
  - **your changes**: **Menu**, then **Versions**, saves on your disk what you changed in the region, and restores it later;
  - **the life of OpenSim regions**: lights, flames and particles, ambient sounds, objects that turn or move, doors that open on click, above all in [**Houses**](https://klaatou.github.io/Web_3d_demo/index.html?region=houses/houses#spawn=default) and [**Hobbit**](https://klaatou.github.io/Web_3d_demo/index.html?region=hobbit/hobbit#spawn=default). The **Night** box of the Settings (`O` key) shows the lamps; each heavy animation can be turned off there;
  - **going back**: `Backspace` returns to the place before the last jump, even in another region; **Menu**, then **Places**, gives the list of the places visited;
  - **taking, moving or importing an object**: when walking, a click on an object opens its menu; the other visitors see the result.
- [**PalmIsland**](https://klaatou.github.io/Web_3d_demo/index.html?region=PalmIsland/PalmIsland#spawn=default): A series of music tracks has been added as a demo for the new Audio zone available in Web 3D.
- [**ShowRoom3D**](https://klaatou.github.io/Web_3d_demo/index.html?region=ShowRoom3D/ShowRoom3D#spawn=default): equipped with sound via a series of network streams from various radio stations. A small **3D radio set** (a separately placed `.glb` file) sits on the radio zone: click it to open the Sound window.
- [**Hobbit**](https://klaatou.github.io/Web_3d_demo/index.html?region=hobbit/hobbit#spawn=default): the same small 3D radio, two **video screens** (each plays two clips in a row, with previous / next buttons, and sound within range) and examples of **picture zones** that open a link: a web page or a YouTube video in the **mini player**, a small floating window, without leaving the region.
- [**Houses**](https://klaatou.github.io/Web_3d_demo/index.html?region=houses/houses#spawn=default), **a "tiled" big region**: the page first shows a light overview, then loads the pieces (the "tiles") near the walker as they go; the whole region is never downloaded. With a `hop://` link to the OpenSim SandBox region on the BloodMoon grid.
- **Sandbox_BMoG, for PBR**: a region of the **BloodMoon** OpenSim grid, added to show OpenSim 0.9.3 **PBR materials** and their new lighting. [**Open Sandbox_BMoG**](https://klaatou.github.io/Web_3d_demo/index.html?region=Sandbox_BMoG/Sandbox_BMoG#spawn=default). In the middle of the region, a circle is a hop zone: walk onto it (or click it, or press `E`) to open a `hop://` link to the equivalent region in the BloodMoon grid (you need an OpenSim viewer registered for `hop://`; the browser asks for confirmation). Thanks to Vlad, the grid's owner.
- **Concert hall**: [**open the concert hall**](https://klaatou.github.io/Web_3d_demo/index.html?region=concert/concert#spawn=default): a **show to play yourself** (P key to walk in, **DJ** button, then ▶ Play: giant screen, twelve spotlights, ten scenes), five large pictures and a **DJ console** (a separately placed `.glb` model) that plays **53 radios**. A click on the console opens the Sound window, where you pick a radio from the numbered list; each radio has its cover (a click opens its website), its description and its volume. It is the content of the `salle-concert.zip` package (see below).
- **Use**: press `P` to walk around, `H` for help, `Backspace` to go back, `?` for the presentation of a region when it has one.
- **Presence**: a presence server, hosted by the author, lets you see the other visitors who are walking and chat (voice between visitors, the `X` key to talk, is also there when the server offers it); the map shows how many visitors are walking in each region.
- **Download**: the first opening downloads the models (about 7 MB for PalmIsland, 18 MB for Hobbit, 7 MB for ShowRoom3D, 6 MB for the concert hall, then the pictures, covers and sounds). Houses and Sandbox_BMoG are tiled: a light overview (less than 5 MB), then the tiles around the walker (up to about 200 MB kept in memory at once).
- **Browsers**: Edge and Chromium (Chrome) are the ones the project is tested with; Firefox shows the regions too, with shorter tests; Safari has not been tried.
- **Origin of the content**: the models come from the [Outworldz](https://www.outworldz.com/cgi/freesculpts.plx?q=OAR-) site. They are not covered by the MIT licence of the code. If you are the author of a piece of content and want it removed, open an *issue* on this repository: it will be removed.

### At home, without reading all the documentation

Three ready-to-use packages, to download from the [releases page](https://github.com/Klaatou/Web_3d/releases/latest):

- **`region-simple.zip`**: your OpenSim region (a GLB file) in a browser.
- **`galerie-photos.zip`**: a 3D gallery of 30 photos.
- **`salle-concert.zip`**: a 3D concert hall, with a DJ console and 53 radios.

Unzip, read `README.txt`, double-click the launcher (Windows, macOS) or type `sh lancer-region.sh` in a terminal (Linux). To go further: the [guide](https://github.com/Klaatou/Web_3d/blob/main/docs/en/GUIDE.md) of the [Web_3d](https://github.com/Klaatou/Web_3d) project.

[![Map of the demo regions](https://raw.githubusercontent.com/Klaatou/Web_3d/main/docs/images/carte.jpg)](https://klaatou.github.io/Web_3d_demo/carte.html)
