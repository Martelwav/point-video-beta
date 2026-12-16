# Point Vidéo Bêta — mapping vidéo

Version de test de [Point Vidéo](https://github.com/Martelwav/point-video) avec un **mode Mapping** pour la projection : une seule image (la composition) répartie sur jusqu'à 4 projecteurs, avec zones, rotation, déformation par grille, fondus de recouvrement (soft edge) et masques.

*Test version of Point Vidéo with a **Mapping mode** for projection: one picture (the composition) spread over up to 4 projectors, with zones, rotation, grid warping, edge blending and masks.*

> ⚠️ Version bêta : à tester avant de l'utiliser en show. Elle s'installe **à côté** de Point Vidéo (autre nom, autres réglages) et ne touche pas à la version normale.
> *Beta: test it before using it in a show. It installs **alongside** Point Vidéo and does not touch the regular version.*

## Télécharger / Download

Dans **Releases** (à droite) : `Point-Video-Beta-…-Windows.zip`, `…-Mac-Apple-Silicon.zip`, `…-Mac-Intel.zip`.

## Le mapping en bref

1. **Paramètres → Diffusion → Mapping (bêta)**, puis **Ouvrir les réglages du mapping** (ou le bouton **Mapping** en haut).
2. **Assistant** : nombre de projecteurs (1 à 4), disposition (en ligne, en colonne, 2 × 2, indépendants), résolution des projecteurs et recouvrement en pixels → **Appliquer**. La composition, les zones, les fondus et les écrans sont calculés.
3. Pour chaque projecteur : l'**écran** (sortie de la carte graphique), la **zone** de la composition, la **rotation** et les **miroirs**, les **fondus** (gauche, droite, haut, bas), la **courbe**, le **gamma** et le **niveau du noir**.
4. **Déformation** : glisser les points de la grille (2 × 2 = trapèze, jusqu'à 9 × 9 pour une surface bombée ou irrégulière). Flèches pour le réglage fin.
5. **Masques** : dessiner des zones à éteindre (clics, puis Entrée).
6. **Mire** et **Repères** pour caler les projecteurs. Tout est appliqué en direct et enregistré sur ce PC (le mapping dépend de la salle, pas du show).

La vidéo n'est décodée **qu'une seule fois** et une seule fenêtre couvre tous les projecteurs : ils restent parfaitement synchronisés, même dans les zones de recouvrement.

**Conseils** : écrans des projecteurs à la même fréquence et à la même échelle d'affichage (100 %) dans Windows. Sur Mac, désactiver « Les écrans disposent d'espaces distincts » (Réglages Système > Bureau et Dock). Un boîtier comme le Datapath Fx4 ou NVIDIA Mosaic / AMD Eyefinity fonctionne aussi : Point Vidéo voit alors un seul grand écran.

## Publier une version / Releasing

Changer `version` dans `package.json` (ex. `3.0.0-beta.2`) et les nouveautés dans `.github/release-notes.md`, puis pousser sur `main` : GitHub Actions construit les installeurs et crée la pré-version.

## Licence

GPL-3.0-or-later — made by French AV 🇫🇷
