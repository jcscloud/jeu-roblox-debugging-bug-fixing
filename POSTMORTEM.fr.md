# Post-mortem — HUD tronqué et caméra/compagnon en collision (jeu Roblox, mobile)

**Projet :** La Légende de l'Étoile des Mers (jeu Roblox, Luau)
**Version concernée :** v6.9.6 → **corrigé en v6.9.7**
**Plateformes :** mobile (tactile) en priorité, PC
**Statut :** correctif écrit et compilé (`luau-compile` sans erreur) — **re-test en jeu à faire**

---

## 1. Symptômes

| # | Symptôme | Capture |
|---|----------|---------|
| 1 | Le panneau de niveau (« Niv. 15 ») est recouvert par les boutons de la barre Roblox en haut à gauche. | `screenshots/01-hud-clipping.png` |
| 2 | Le bouton « Frayeurs : ON » est caché sous le joystick fixe (bas gauche). | `screenshots/01-hud-clipping.png` |
| 3 | Les repères 3D du monde (« Bateaux », « 48 m ») se lisent à travers le panneau de mission, trop transparent. | `screenshots/01-hud-clipping.png` |
| 4 | Le compagnon ailé se superpose au personnage ; sur un toit, la caméra se colle aux tuiles. | `screenshots/02-mount-camera-roof.png` |

## 2. Impact

- Perte d'information en jeu (niveau, mission, réglage).
- Bouton inaccessible au doigt sur téléphone.
- Angle mort pendant les déplacements et les combats.

## 3. Causes

1. **HUD :** positions en pixels fixes (`y = 62`) alors que la barre Roblox mobile est plus haute et que l'interface est mise à l'échelle (`UIScale`). La zone réservée (`GuiService.TopbarInset`) n'était pas prise en compte.
2. **Bouton Frayeurs :** placé en bas à gauche avant le passage au **joystick fixe** (`DevTouchMovementMode = Thumbstick`), qui occupe maintenant cette zone.
3. **Panneau de mission :** fond à 30 % de transparence → les `BillboardGui` du monde restent lisibles derrière.
4. **Compagnon :** décalage fixe `(3.5, -3, 3.5)` quelle que soit la taille de la créature → les grandes créatures ailées recouvrent le joueur. **Caméra :** mode d'occlusion par défaut (*Zoom*) → la caméra avance contre le toit.

## 4. Correctifs (v6.9.7)

| # | Correctif | Fichier |
|---|-----------|---------|
| 1 | Bloc « zone sûre » : HUD, barre d'endurance, panneau de mission et bouton Frayeurs se placent sous `GuiService.TopbarInset`, divisé par l'échelle de l'interface. Le placement est recalculé quand l'écran tourne ou change de taille. | client |
| 2 | Bouton Frayeurs déplacé à droite du HUD, hors de la zone du joystick. | client |
| 3 | Fond du panneau de mission et du HUD presque opaque (`BackgroundTransparency` 0.3 → 0.06). | client |
| 4 | Distance du compagnon proportionnelle à sa taille (`GetExtentsSize`), altitude plus haute pour les créatures ailées, `CanCollide = false`. Caméra en mode **Invisicam** : les toits deviennent transparents au lieu de coincer la caméra. | serveur |

Détail ligne par ligne : `fixes/fix-client.diff` et `fixes/fix-server.diff`.

## 4 bis. Itérations suivantes

| Version | Correctif | Fichier |
|---------|-----------|---------|
| v6.9.8 | Noms et barres de vie des PNJ affichés seulement à moins de 35 studs (`NameDisplayDistance`) ; panneaux du décor réduits (180×30, visibles à 70 studs max). | serveur |
| v6.9.8 | Boussole replacée dans la zone sûre ; en selle ou à la barre, distance mini de la caméra portée à 18 (recul automatique). | client |
| v6.9.9 | Les 8 icônes de menu de gauche sont rangées dans un **tiroir ☰** repliable, sous le HUD, qui se referme après un choix. | client |
| v6.9.9 | Panneau de mission replié par défaut sur **une ligne** (titre + barre fine) ; un toucher affiche le détail. | client |

| v7.0 | **Bug « 2 Griffons »** corrigé : le compagnon est retiré du monde pendant la balade et revient au démontage ; toute monture orpheline du joueur est détruite avant d'en créer une. | serveur |
| v7.0 | Joystick gauche **dynamique** (`DynamicThumbstick` : apparaît sous le pouce, invisible au repos). | serveur |
| v7.0 | Boutons d'action en **arc de pouce** autour d'ARME (4 compétences sur un arc, COURIR/MONTURE/ORBE/ÉVEIL sur un 2e arc), bouton SAUT intégré, fond semi-transparent ; en selle, ▲ ▼ remplacent les compétences et ne couvrent jamais ORBE ; bandeau « En selle… » masqué sur téléphone ; boussole un peu plus basse. | client |

Diffs : `fixes/fix-v698-client.diff`, `fixes/fix-v698-server.diff`, `fixes/fix-v699-client.diff`, `fixes/fix-v700-client.diff`, `fixes/fix-v700-server.diff`.

### Cause exacte du double Griffon
1. Au montage, le serveur créait un **nouveau** modèle Griffon (la monture) et voulait cacher le Griffon compagnon.
2. Il le cachait avec `LocalTransparencyModifier`, une propriété **locale** que Roblox ne réplique pas du serveur vers les joueurs.
3. Le compagnon restait donc visible à côté de la monture → deux Griffons côte à côte. Références de conception : `REFERENCES.md`.

## 5. Vérification (à faire)

- [ ] Téléphone en paysage : « Niv. » entièrement visible, rien sous la barre Roblox.
- [ ] Bouton Frayeurs cliquable, joystick libre.
- [ ] Panneau de mission lisible devant les repères 3D.
- [ ] Compagnon ailé à côté du personnage, sans chevauchement.
- [ ] Sur un toit : la caméra reste à distance, les tuiles deviennent transparentes.
- [ ] Test en fenêtre PC réduite (autre taille d'écran).
- [ ] Noms des PNJ invisibles de loin, lisibles de près.
- [ ] En selle près d'une maison : la caméra recule et ne colle pas au toit.
- [ ] Tiroir ☰ : s'ouvre, chaque icône ouvre son menu, le tiroir se referme.
- [ ] Mission sur une ligne ; un toucher la déplie.
- [ ] En selle : un seul Griffon visible ; au démontage le compagnon réapparaît.
- [ ] Téléphone : joystick qui apparaît sous le pouce, aucun bouton superposé, SAUT et double saut OK.

## 6. Leçons retenues

- Ne jamais placer un élément d'interface en pixels fixes près des bords : partir de la zone sûre de la plateforme.
- Quand on change un contrôle (joystick fixe), revérifier tout ce qui se trouvait dans sa zone.
- Une propriété « Local… » réglée côté serveur n'a aucun effet chez les joueurs : pour cacher un objet à tous, changer son `Parent` ou sa `Transparency`.
- Les tailles d'objets qui suivent le joueur doivent dépendre de leur taille réelle, pas d'une valeur codée en dur.
