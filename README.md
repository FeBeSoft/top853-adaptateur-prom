**Français** | [English](README.en.md)

# Adaptateur PROM bipolaires et EPROM anciennes pour TOP853

<p align="center">
  <img src="images/carte-v1-01R0.png" alt="Circuit imprimé de l'adaptateur, vu côté composants" width="800">
</p>

> **Carte v1-01R0 en fabrication, pas encore testée.** Les réglages ont été vérifiés par calcul sur les liaisons du circuit imprimé. Aucune puce n'a encore été lue avec cette carte.

Le programmateur TOP853 ne sait pas lire les vieilles PROM bipolaires ni des EPROM comme la 2708. Cet adaptateur se pose dessus et présente la puce comme une 2764. Cinq blocs de DIP switches aiguillent les broches selon le modèle. Il sert uniquement à lire, jamais à programmer.

## Circuits prévus

| Famille | Modèles |
|---|---|
| PROM bipolaires | 82S123, 82S129, 82S131, 82S135, 82S137, 82S141, 82S147, 82S181, 82S185, 82S191, 82S195, 82S321, 82S641 |
| PROM CMOS | CY7C261, CY7C263, CY7C264, CY7C291 |
| EPROM | 2516, 2532, 2564, 2708, TMS2716 |

Les positions des interrupteurs sont dans [docs/reglages.md](docs/reglages.md). Le [rapport PDF](docs/adaptateur-prom.pdf) donne une fiche par circuit, avec le brochage. La page [docs/adaptateur-prom.html](docs/adaptateur-prom.html), à télécharger puis à ouvrir dans un navigateur, montre les réglages sur un dessin. Elle remet aussi en ordre les fichiers lus : sur les petites PROM, les données sortent mélangées.

## Avant de s'en servir

- Dans TopWin6, choisir une 2764 et désactiver le contrôle d'identifiant, qui peut envoyer environ 12 V sur une broche. Dans GravéoCraft, choisir la CAT28C64 tant que la 2764 n'y est pas disponible. Ne jamais lancer d'écriture ni d'effacement.
- Pour la 2708 et la TMS2716, SW2 n° 6 (+12 V) se ferme en dernier et s'ouvre en premier. L'ordre complet est dans les [réglages](docs/reglages.md#2708-et-tms2716--ordre-des-tensions).
- Une 2716 alimentée en +5 V seul se règle comme la 2516, pas comme la TMS2716.
- La masse de presque toutes les puces passe par un seul interrupteur, jusqu'à 175 mA. Vérifier ce que supportent vos DIP switches.
- Si le TOP853 ne fournit pas assez de courant, le cavalier JP1 sur EXT utilise le régulateur de la carte, alimenté en 12 V continu par J2.

## Fabriquer la carte

Circuit imprimé de 100 x 75 mm, deux couches, composants traversants. L'archive à envoyer au fabricant est dans [gerber](gerber/). Elle contient les fichiers Gerber et de perçage de la version mise en fabrication le 1er janvier 2027.

Les références utilisées pour le prototype sont dans [docs/liste-composants.csv](docs/liste-composants.csv), ou au [format tableur ODS](docs/liste-composants.ods).

| Repère | Qté | Composant |
|---|---|---|
| R1 à R13 | 13 | 100 Ω, 1/4 W |
| R14 | 1 | 1 Ω, 1/4 W |
| R15 | 1 | 1,2 kΩ, 1/4 W |
| R16, R17 | 2 | 1,8 kΩ, 1/4 W |
| RS1 | 1 | Réseau 4 x 10 kΩ avec point commun |
| RS2 | 1 | Réseau 5 x 10 kΩ avec point commun |
| C1, C2, C3, C5, C11 | 5 | 100 nF, pas 5,08 mm |
| C10 | 1 | 330 nF, pas 5,08 mm |
| C9 | 1 | 470 pF céramique |
| C4 | 1 | 22 µF, 16 V, chimique radial |
| C6 | 1 | 10 µF, 25 V, chimique radial |
| C7 | 1 | 100 µF, 16 V, chimique radial |
| C8 | 1 | 470 µF, 16 V, chimique radial |
| D1 | 1 | 1N5819 |
| L1 | 1 | 100 µH radiale |
| F1 | 1 | Fusible réarmable 200 mA, RXEF020 |
| IC1 | 1 | MC34063A en DIP-8, avec support |
| IC2 | 1 | 7805 en TO-220, avec petit radiateur |
| J1, J4 | 2 | Barrette mâle 20 broches, pas 2,54 mm, montée sous la carte |
| J2 | 1 | Bornier 2 contacts, pas 5,08 mm |
| J3 | 1 | Support ZIF 40 broches universel, qui accepte les boîtiers étroits et larges |
| JP1, JP2 | 2 | Barrette 3 broches et cavalier, pas 2,54 mm |
| SW1 à SW5 | 5 | DIP switch 8 voies |

## Contenu du dépôt

- `altium/` : schéma, circuit imprimé et projet Altium Designer
- `gerber/` : archive de fabrication
- `docs/` : schéma PDF, réglages, liste des composants, rapport et page interactive

Le fichier projet Altium a été allégé de ses liens vers des bibliothèques personnelles. Les composants restent présents dans le schéma et le circuit imprimé.

La carte peut aussi être [commandée depuis sa fiche PCBWay](https://www.pcbway.com/project/shareproject/%5BIN_TESTING%5D_TOP853_PROM_and_vintage_EPROM_adapter_6f4afd60.html). Elle est encore en test : la commander maintenant se fait à vos risques.

## Licence et remerciements

Adaptateur conçu par FIRRE Emmanuel (FeBe), sous licence [Creative Commons BY-NC-SA 4.0](LICENSE) : partage et modification autorisés en citant l'auteur, sans usage commercial et sous la même licence.

L'idée d'un adaptateur unique pour ces mémoires vient du [BPROM Read Adapter v0.2 de Team Europe](https://team-europe.blogspot.com/2022/06/bprom-read-adapter-v02-21in1.html). Le câblage de cette carte est différent.

Site : [graveocraft.fe-be.fr](https://graveocraft.fe-be.fr) - Contact : graveocraft@fe-be.fr
