# Roblox game: debugging & bug fixing (mobile UI, camera, mounts)
### Jeu Roblox : débogage et correction de bugs (interface mobile, caméra, montures)

**English** · [Français](#-version-française)

Debugging and fixing the mobile interface, camera and mounts of my Roblox game
**La Légende de l'Étoile des Mers** (Luau), from version 6.9.6 to 7.0.

> This repository only contains the **fixes** (one `.diff` per change), the screenshots and the post-mortem,
> not the full game code.

## The problems (v6.9.6)

| # | Symptom | Screenshot |
|---|---------|------------|
| 1 | The level panel ("Niv. 15") is hidden under Roblox's top-left buttons on phones | `screenshots/01-hud-clipping.png` |
| 2 | The "Frayeurs: ON" button sits under the fixed joystick, impossible to tap | `screenshots/01-hud-clipping.png` |
| 3 | 3D world markers ("Bateaux", "48 m") show through the mission panel | `screenshots/01-hud-clipping.png` |
| 4 | The winged companion overlaps the player; on a roof, the camera sticks to the tiles | `screenshots/02-mount-camera-roof.png` |
| 5 | Two Griffins appear side by side when riding | — |

![HUD clipping](screenshots/01-hud-clipping.png)
![Mount and camera on a roof](screenshots/02-mount-camera-roof.png)

## Root causes

1. **HUD:** fixed pixel positions (`y = 62`) while the mobile Roblox bar is taller and the UI is scaled (`UIScale`).
   The reserved area `GuiService.TopbarInset` was ignored.
2. **Button:** placed bottom-left before the switch to a **fixed joystick**, which now occupies that area.
3. **Mission panel:** background 30 % transparent, so world `BillboardGui`s stayed readable behind it.
4. **Companion:** fixed offset `(3.5, -3, 3.5)` whatever the creature's size. **Camera:** default occlusion mode
   (*Zoom*) pushes the camera against the roof.
5. **Double Griffin:** the server hid the companion with `LocalTransparencyModifier`, a **local** property that
   Roblox never replicates from server to players, so the companion stayed visible next to the new mount.

## Fixes

| Version | Fix | Side |
|---------|-----|------|
| 6.9.7 | "Safe area" block: HUD, stamina bar, mission panel and button placed under `GuiService.TopbarInset` ÷ UI scale, recomputed when the screen rotates or resizes | client |
| 6.9.7 | Button moved right of the HUD, out of the joystick area; panels almost opaque (0.3 → 0.06) | client |
| 6.9.7 | Companion distance proportional to its real size (`GetExtentsSize`), higher for winged creatures, `CanCollide = false`; camera in **Invisicam** mode (roofs turn transparent) | server |
| 6.9.8 | NPC names shown only within 35 studs; smaller scenery signs; compass in the safe area; minimum camera distance 18 when riding | client + server |
| 6.9.9 | 8 left-side menu icons grouped in a foldable **☰ drawer**; mission panel folded to **one line**, details on tap | client |
| 7.0 | **Double Griffin fixed**: the companion is removed from the world during the ride and comes back on dismount; any orphan mount is destroyed first | server |
| 7.0 | **Dynamic joystick** (appears under the thumb); action buttons on a **thumb arc** around the weapon button, jump integrated | client + server |
| **7.0.1** | **Regression fixes:** mount no longer clips through walls, trees and roofs (Spherecast anti-penetration + solid hitbox, wall sliding); JUMP button works again (`ChangeState`, the Roblox ControlModule was resetting `Humanoid.Jump`); double jump only in the air; fixed bottom-left joystick; cooldown text bounded inside the button; combat HUD hidden every frame while riding | client + server |

Line-by-line changes: the `fixes/` folder (`fix-client.diff`, `fix-server.diff`, `fix-v698-*`, `fix-v699-*`, `fix-v700-*`, `fix-v701-*`).

### v7.0.1 — regressions found after v7.0

![Cooldown text overflowing (v7.0)](screenshots/06-v700-cooldown-deborde.jpg)
![Mount going under a roof (v7.0)](screenshots/04-v700-monture-sous-le-toit.jpg)
Every fix was compiled with `luau-compile` without errors. Full write-up (French): [POSTMORTEM.fr.md](POSTMORTEM.fr.md),
design references: [REFERENCES.fr.md](REFERENCES.fr.md).

## Method

Game screenshot → list of gaps → root cause → **one targeted fix per file, as a diff** → test checklist.

## What I learned

- Never place UI elements in fixed pixels near screen edges: start from the platform's safe area.
- When a control changes (joystick), re-check everything that lived in its area.
- A `Local…` property set on the server has no effect for players: to hide an object for everyone, change its
  `Parent` or `Transparency`.
- Sizes of objects that follow the player must depend on their real size, not a hard-coded value.

## Tech

Roblox Studio · Luau · GuiService / UIScale · Camera (Invisicam) · client/server replication

---

## 🇫🇷 Version française

**Problème résolu :** sur téléphone, l'interface du jeu était cachée, des boutons étaient impossibles à toucher, la caméra se coinçait et deux Griffons apparaissaient. Tout est corrigé de la v6.9.7 à la v7.0.

Diagnostic et correction de l'interface mobile, de la caméra et des montures de mon jeu Roblox
**La Légende de l'Étoile des Mers** (Luau), de la version 6.9.6 à la 7.0.

> Ce dépôt contient uniquement les **correctifs** (un `.diff` par modification), les captures et le post-mortem,
> pas le code complet du jeu.

### Les problèmes (v6.9.6)

1. Le panneau de niveau (« Niv. 15 ») est caché sous les boutons de la barre Roblox sur téléphone.
2. Le bouton « Frayeurs : ON » est sous le joystick fixe : impossible à toucher.
3. Les repères 3D du monde (« Bateaux », « 48 m ») se lisent à travers le panneau de mission.
4. Le compagnon ailé chevauche le personnage ; sur un toit, la caméra se colle aux tuiles.
5. Deux Griffons apparaissent côte à côte quand on monte en selle.

### Les causes

1. **HUD :** positions en pixels fixes (`y = 62`) alors que la barre Roblox mobile est plus haute et que l'interface
   est mise à l'échelle (`UIScale`). La zone réservée `GuiService.TopbarInset` n'était pas prise en compte.
2. **Bouton :** placé en bas à gauche avant le passage au **joystick fixe**, qui occupe désormais cette zone.
3. **Panneau de mission :** fond transparent à 30 %, les `BillboardGui` du monde restaient lisibles derrière.
4. **Compagnon :** décalage fixe `(3.5, -3, 3.5)` quelle que soit sa taille. **Caméra :** mode d'occlusion par défaut
   (*Zoom*) qui avance la caméra contre le toit.
5. **Double Griffon :** le serveur cachait le compagnon avec `LocalTransparencyModifier`, une propriété **locale** que
   Roblox ne réplique pas du serveur vers les joueurs : le compagnon restait visible à côté de la monture.

### Les correctifs

| Version | Correctif | Côté |
|---------|-----------|------|
| 6.9.7 | Bloc « zone sûre » : HUD, barre d'endurance, panneau de mission et bouton placés sous `GuiService.TopbarInset` ÷ échelle, recalculé quand l'écran tourne ou change de taille | client |
| 6.9.7 | Bouton déplacé à droite du HUD, hors du joystick ; panneaux presque opaques (0,3 → 0,06) | client |
| 6.9.7 | Distance du compagnon proportionnelle à sa taille (`GetExtentsSize`), plus haute pour les créatures ailées, `CanCollide = false` ; caméra en mode **Invisicam** (les toits deviennent transparents) | serveur |
| 6.9.8 | Noms des PNJ visibles seulement à moins de 35 studs ; panneaux du décor réduits ; boussole dans la zone sûre ; caméra à 18 minimum en selle | client + serveur |
| 6.9.9 | Les 8 icônes de menu rangées dans un **tiroir ☰** repliable ; mission repliée sur **une ligne**, détail au toucher | client |
| 7.0 | **Double Griffon corrigé** : le compagnon quitte le monde pendant la balade et revient au démontage ; toute monture orpheline est détruite avant | serveur |
| 7.0 | **Joystick dynamique** (apparaît sous le pouce) ; boutons d'action en **arc de pouce** autour du bouton d'arme, saut intégré | client + serveur |
| **7.0.1** | **Correction de régressions :** la monture ne traverse plus murs, arbres et toits (anti-pénétration par Spherecast + hitbox solide, glissement le long des murs) ; bouton SAUT réparé (`ChangeState`, le ControlModule de Roblox remettait `Humanoid.Jump` à false) ; double saut seulement en l'air ; joystick fixe en bas à gauche ; compte à rebours borné dans le bouton ; HUD de combat masqué à chaque image en selle | client + serveur |

Détail ligne par ligne : dossier `fixes/`. Chaque correctif a été compilé avec `luau-compile` sans erreur.
Post-mortem complet : [POSTMORTEM.fr.md](POSTMORTEM.fr.md) · références de conception : [REFERENCES.fr.md](REFERENCES.fr.md).

### Méthode

Capture du jeu → liste des écarts → cause → **un correctif ciblé par fichier, sous forme de diff** → liste de tests.

### Ce que j'en retiens

- Ne jamais placer un élément d'interface en pixels fixes près des bords : partir de la zone sûre de la plateforme.
- Quand on change un contrôle (joystick), revérifier tout ce qui se trouvait dans sa zone.
- Une propriété « Local… » réglée côté serveur n'a aucun effet chez les joueurs : pour cacher un objet à tous,
  changer son `Parent` ou sa `Transparency`.
- La taille des objets qui suivent le joueur doit dépendre de leur taille réelle, pas d'une valeur codée en dur.

### Technologies

Roblox Studio · Luau · GuiService / UIScale · caméra (Invisicam) · réplication client/serveur

## Auteur · Author

**jcs-cloud** · [LinkedIn](https://www.linkedin.com/in/jeancharles-simeon-8a33361b2/)

## Licence

MIT
