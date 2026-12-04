# Jeux

Tous mes jeux, au même endroit.

| Jeu | Dossier | Genre |
|---|---|---|
| **Azur Horizons** | [`azur-horizons/`](azur-horizons/) | Battle royale 3D dans le navigateur (Three.js) |

## Azur Horizons

Battle royale sur une île côtière : construction, armes, véhicules, tempête,
événements en direct et mode Titan Gauntlet.

### Jouer

Le jeu tourne directement dans le navigateur. Servez le dossier en local
(les modèles 3D ne se chargent pas en `file://`) :

```sh
cd azur-horizons
python3 -m http.server 8000
```

puis ouvrez <http://localhost:8000>.

### Tests

```sh
node tests/unit/midas/midas-gold.test.cjs   # test unitaire
node tools/azur/sim-smoke.cjs solo 7 3      # simule une partie de 3 min sans affichage
```

### Crédits

- Personnages et animations : [Quaternius](https://quaternius.com), CC0 1.0
- Moteur 3D : [three.js](https://threejs.org), licence MIT (`azur-horizons/vendor/THREE-LICENSE.txt`)
- Polices : Barlow, SIL Open Font License (`azur-horizons/fonts/OFL.txt`)
- Illustrations du menu : voir `azur-horizons/assets/ART-CREDITS.md`
