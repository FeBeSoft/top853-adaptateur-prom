**Français** | [English](settings.en.md)

# Réglages des interrupteurs

Carte v1-01R0. Chaque ligne donne les positions à mettre sur ON ; toutes les autres restent sur OFF. Les 22 réglages ont été vérifiés par calcul sur les liaisons du circuit imprimé. La carte est en fabrication et rien n'a encore été mesuré.

Pour un même contact du support, un seul interrupteur doit être fermé. Deux interrupteurs fermés sur le même contact peuvent mettre une alimentation en court-circuit.

## Les 22 circuits

La colonne « Broche 1 » donne le numéro du contact du support ZIF (J3) où va la broche 1 de la puce.

| Circuit | Organisation | Boîtier | Broche 1 | SW1 | SW2 | SW3 | SW4 | SW5 |
|---|---|---|---|---|---|---|---|---|
| 82S123 | 32 x 8 | DIP-16 0,3" | 13 | 4, 6, 8 | - | 2, 5, 8 | - | - |
| 82S129 | 256 x 4 | DIP-16 0,3" | 6 | 1, 3 | 3, 5 | 6 | 2, 3, 6 | 2, 4 |
| 82S131 | 512 x 4 | DIP-16 0,3" | 6 | 1, 3 | 3, 8 | 6 | 2, 3, 6 | 2, 4 |
| 82S135 | 256 x 8 | DIP-20 0,3" | 6 | 2, 3, 5, 7 | 1, 7 | 1, 5, 8 | 1, 4, 8 | 2, 4 |
| 82S137 | 1024 x 4 | DIP-18 0,3" | 6 | 1, 3, 6 | 3, 8 | 3, 6 | 2, 3, 7 | 2, 4 |
| 82S141 | 512 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 5 |
| 82S147 | 512 x 8 | DIP-20 0,3" | 6 | 2, 3, 5, 7 | 2, 8 | 1, 5, 8 | 1, 4, 7 | 2, 4 |
| 82S181 | 1024 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 5 |
| 82S185 | 2048 x 4 | DIP-18 0,3" | 6 | 1, 3, 6 | 3, 8 | 3, 7 | 2, 3, 7 | 2, 4 |
| 82S191 | 2048 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 7 |
| 82S195 | 4096 x 4 | DIP-20 0,3" | 6 | 2, 3, 5, 7 | 1, 8 | 1, 4, 7 | 2, 3, 7 | 2, 4 |
| 82S321 | 4096 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 5 | 1, 7 |
| 82S641 | 8192 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C261 | 8192 x 8 | DIP-24 0,3" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C263 | 8192 x 8 | DIP-24 0,3" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C264 | 8192 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 8 | 3, 8 | 1, 4, 7 | 1, 7 |
| CY7C291 | 2048 x 8 | DIP-24 0,3" | 3 | 1, 3, 5 | 3, 4 | 3, 8 | 1, 4, 5 | 1, 7 |
| 2516 | 2048 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 7 | 3, 8 | 1, 4, 6 | 1, 4 |
| 2532 | 4096 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 7 | 3, 8 | 1, 4, 8 | 1, 4 |
| 2564 | 8192 x 8 | DIP-28 0,6" | 1 | 1, 3, 5 | 3, 7 | 3, 8 | 1, 4, 8 | 1, 8 |
| 2708 | 1024 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 6 | 3, 8 | 1, 4, 6 | 1, 6 |
| TMS2716 | 2048 x 8 | DIP-24 0,6" | 3 | 1, 3, 5 | 3, 6 | 3, 8 | 1, 4, 6 | 3, 6 |

## 2708 et TMS2716 : ordre des tensions

Ces deux puces demandent du +12 V et du -5 V, et le -5 V doit arriver avant les autres tensions. La carte le fabrique à partir du 12 V, donc avec un petit retard. C'est SW2 n° 6 qui donne le bon ordre.

1. Tout débranché, mettre JP1 sur PROG et régler les interrupteurs, sauf SW2 n° 6 qui reste sur OFF. Poser la puce.
2. Brancher le 12 V sur J2 et mesurer le -5 V entre les contacts 35 et 2 : entre -4,75 et -5,25 V.
3. Mettre SW2 n° 6 sur ON et lancer la lecture.
4. Attendre que le programmateur ait coupé le +5 V, remettre SW2 n° 6 sur OFF, débrancher J2, retirer la puce.
5. Remettre SW5 n° 6 sur OFF.

Une 2716 alimentée en +5 V seul se règle comme la 2516. Avec le réglage de la TMS2716, elle serait très probablement détruite.

## Rôle de chaque interrupteur

« Contact » est le numéro du contact du support ZIF, « Relié à » la liaison établie sur ON.

| Position | Contact | Relié à |
|---|---|---|
| SW1 n° 1 | 30 | D6 |
| SW1 n° 2 | 30 | masse |
| SW1 n° 3 | 28 | D4 |
| SW1 n° 4 | 28 | +5 V |
| SW1 n° 5 | 27 | D3 |
| SW1 n° 6 | 27 | masse |
| SW1 n° 7 | 26 | D7 |
| SW1 n° 8 | 26 | A7 |
| SW2 n° 1 | 31 | masse |
| SW2 n° 2 | 31 | A10 |
| SW2 n° 3 | 31 | D7 |
| SW2 n° 4 | 33 | +5 V |
| SW2 n° 5 | 33 | masse |
| SW2 n° 6 | 33 | +12 V |
| SW2 n° 7 | 33 | A10 |
| SW2 n° 8 | 33 | A11 |
| SW3 n° 1 | 15 | masse |
| SW3 n° 2 | 15 | D3 |
| SW3 n° 3 | 14 | masse |
| SW3 n° 4 | 14 | A8 |
| SW3 n° 5 | 14 | D6 |
| SW3 n° 6 | 13 | masse |
| SW3 n° 7 | 13 | A6 |
| SW3 n° 8 | 13 | D2 |
| SW4 n° 1 | 12 | D1 |
| SW4 n° 2 | 12 | A7 |
| SW4 n° 3 | 11 | A10 |
| SW4 n° 4 | 11 | D0 |
| SW4 n° 5 | 32 | +5 V |
| SW4 n° 6 | 32 | masse |
| SW4 n° 7 | 32 | A12 |
| SW4 n° 8 | 32 | A11 |
| SW5 n° 1 | 34 | masse |
| SW5 n° 2 | 34 | A9 |
| SW5 n° 3 | 34 | A10 |
| SW5 n° 4 | 35 | +5 V |
| SW5 n° 5 | 35 | masse |
| SW5 n° 6 | 35 | -5 V |
| SW5 n° 7 | 35 | A10 |
| SW5 n° 8 | 35 | A12 |
