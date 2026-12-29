# Compatibilité Odin 3 : flycast (Dreamcast/Naomi)

Notre propre liste de compatibilité, tenue d'après nos tests sur l'AYN Odin 3 (Snapdragon 8 Elite, Adreno 830) avec notre build de la branche `odin3`. Chaque test met à jour la ligne du jeu : statut, mesure, date et commit testé. Amont : https://github.com/flyinghead/flycast

## Échelle

| Statut | Sens |
|---|---|
| 🟢 Parfait | vu en partie, plein régime, aucun défaut vu |
| 🔵 Jouable | vu en partie, défauts mineurs |
| 🟡 Problèmes | vu en partie, défauts gênants (fps, graphismes, son) |
| 🟠 Menus/intro | démarre, pas encore vu en partie |
| 🔴 Ne marche pas | crash, écran noir ou blocage |
| ⚪ Non testé | présent sur la console, jamais lancé |

## Comment on teste

Labo commun `odin3-lab` (VM ARM64 pages 4 Ko + profil Vulkan de l'Adreno 830) pour le CPU et la logique, puis l'Odin 3 par adb pour le GPU, les fps et la chauffe.

## Jeux

| Jeu | Statut | Vu jusqu'à | Mesure | Notes | Testé le | Build |
|---|---|---|---|---|---|---|
| Power Stone (Europe) | 🔵 Jouable | Combat arcade (Falcon contre Wang-Tang, 30 s), démo d'attraction, menus | 29/12 après la fusion amont fca27f0ac : 60,0 images/s en combat (état repris), environ 2,8 W, images lentes 0 à 0,7 % ; 12/12 après la fusion amont 3ca60892c : 60 images/s affichées en démo et au choix des persos (44-51 sur 10 s au lancement de la démo), rendu correct ; avant : Vitesse 100 % (chrono du combat : 10,00 s de jeu par 10 s), 46-49 images/s affichées pour 50 (jeu PAL, écran 120 Hz), 12/s au chargement de la démo | Vulkan, rendu 1920 lignes, rendu threadé, réglages copiés de l'app officielle ; ~3 images/s jamais affichées (cause à chercher) ; banc odin3-lab validé (même démo et mêmes menus VM/Odin) ; changement de jeu depuis le frontend (Power Stone, Home, Sonic Adventure, Home, Power Stone) : chaque autre jeu démarre dans un processus neuf, le même jeu reprend là où il était (2cf99058, 26/10) | 2026-10-26 ; lancé par ES-DE, Select+Start ou Home d'une manette (Odin) ramène à ES-DE, testé en combat (e9629fc9, 30/10) ; plan vert du combat transparent depuis la fusion (accumulateur secondaire en Vulkan) ; Select+Start ferme aussi le processus, état repris | 2026-12-29 | b4026b2d7 |
| Power Stone 2 (Europe) | 🔵 Jouable | Combat à 4 sur le pont du navire (état repris, 60 s) | 29/12 : 60,0 images/s, environ 3,3 W ; Joueurs façon Switch vérifiés (logcat « plays as player N ») : manette externe seule J1 et pilote le menu, 2e manette (dongle Xbox simulé) J2, Odin en plus J3 ; Odin seule J1, curseur déplacé à la croix | Les manettes rejoignent à l'appui, ports d'emu.cfg ignorés, J1 rendu à l'Odin à la sortie du dock ou au départ de sa manette | 2026-12-29 | b4026b2d7 |
| Crazy Taxi 2 (Europe) | 🟠 Menus/intro | Écran de choix du VMU et création de la sauvegarde | 60,0 images/s sur l'état repris, environ 2,0 W | Démarrage à froid et reprise d'état vérifiés, pas encore vu en course | 2026-12-29 | b4026b2d7 |
