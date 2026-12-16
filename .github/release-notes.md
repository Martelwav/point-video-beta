## Point Vidéo Bêta __VERSION__

Version de test avec le **mode Mapping**. Elle s'installe à côté de Point Vidéo, sans y toucher. / *Test version with the **Mapping mode**. Installs alongside Point Vidéo without touching it.*

| Fichier / File | Pour / For |
|---|---|
| `Point-Video-Beta-__VERSION__-Windows.zip` | Windows 10 / 11, 64 bits |
| `Point-Video-Beta-__VERSION__-Mac-Apple-Silicon.zip` | Mac M1, M2, M3, M4… — macOS 12+ |
| `Point-Video-Beta-__VERSION__-Mac-Intel.zip` | Mac Intel — macOS 12+ |
| `frenchav-pointvideo-1.0.0.tgz` | Module Companion (Mirabox N4 Pro, Stream Deck…) — aussi dans le dossier « Companion » des zips |

**Windows** : dézipper, lancer l'installateur ; si « Windows a protégé votre ordinateur » : « Informations complémentaires », puis « Exécuter quand même ».
**Mac** : dézipper, glisser l'app dans Applications ; au premier lancement : Réglages Système > Confidentialité et sécurité > « Ouvrir quand même ».

### Correctif bêta 3 / Fix in beta 3

- **Mapping : l'écran de la régie est protégé.** Il ne peut plus être choisi comme projecteur ; si un ancien réglage l'utilise, ce projecteur n'est simplement pas affiché, et si les projecteurs entourent l'écran de la régie, le mapping s'affiche en aperçu dans une fenêtre. Plus de fenêtre noire qui bloque la régie.
- Raccourci de secours **Ctrl+Maj+F12** (Cmd+Maj+F12 sur Mac) : masquer / réafficher la fenêtre du mapping.

### Nouveau dans la bêta 2 / New in beta 2

- **Mirabox N4 Pro et Companion** : module Companion « Point Vidéo » (dossier « Companion » du zip, à importer dans Companion > Modules > Importer). Molettes de la barre tactile : choisir le cue (nom du cue suivant affiché, appui = GO), défiler dans le cue ±2 s (temps restant et barre de progression), choisir un endroit du cue et y aller, volume. Touches : GO, pause, noir, cues avec leur nom (rouge à l'antenne, vert = prochain GO, orange dans les 10 dernières secondes).
- Nouvelles commandes de télécommande HTTP et OSC : `/select/N`, `/seek/±s`, `/seek/pct/N`, `/volume/N|up|down`, `/live|test|bg/on|off|toggle`, et `/state` (état en direct en JSON).
- **Mapping** : vérification des écrans des projecteurs — fréquences différentes (correction en un clic sous Windows, avec retour automatique au bout de 12 s si l'image disparaît), échelle d'affichage différente (ouverture des paramètres d'affichage de Windows), et sur Mac l'option « Les écrans disposent d'espaces distincts » (désactivée après confirmation, prise en compte après fermeture de session).

### Dans cette bêta / In this beta

- Mode de diffusion **Mapping** : composition virtuelle, jusqu'à 4 projecteurs, décodage unique et synchronisation parfaite.
- Par projecteur : zone, rotation 0/90/180/270, miroirs, grille de déformation 2 × 2 à 9 × 9, fondus de recouvrement (courbe, gamma, niveau du noir), masques.
- Assistant de recouvrement (en ligne, en colonne, 2 × 2, indépendants), mire de mapping, repères de couleur.

Merci de remonter tout problème (avec PC/Mac, carte graphique et projecteurs utilisés). / *Please report any issue (with your computer, graphics card and projectors).*

made by French AV 🇫🇷
