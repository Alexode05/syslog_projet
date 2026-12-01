# syslog_projet

Réveil de voyage sur carte DE10-Lite (logisim-evolution 3.7.2) – projet de fin de semestre Systèmes logiques, EPFL BA3.

**Statut : projet terminé et fonctionnel sur la carte.**

## Fonctionnalités (vs barème de la consigne)

| Fonction | Type (barème) | Module(s) |
|---|---|---|
| Heure + affichage + réglage | base (5.0) | `Horloge`, `Field_select` |
| Réveil (réglage, armement, alarme sonore) | base (5.0) | `Alarm`, `Field_select`, `Music_Manager` |
| Chronomètre | simple | `stopwatch` |
| Minuteur (compte à rebours + sonnerie) | simple | `countdown`, `Field_select_3` |
| Musique : choix et écoute de 3 mélodies, mélodie jouée par l'alarme | complexe | `Music_Manager` |
| Jeu de mémoire (séquence de LEDs aléatoire, score) | complexe | `J1_random_8bits_mem` |
| LCD 16x2 (nom du mode, EDIT, titre de la musique, score) + buzzer | périphérique obligatoire | `display_manager`, `Music_Manager` |

→ 2 fonctions simples + 2 fonctions complexes + LCD + buzzer : note cible maximale 6.0.

## Structure du projet

```
reveil.circ (main)                                   fichier
│
├── clock_manager      ticks 100/4/2/1 Hz + blink       clock_manager.circ
├── input_manager      Debouncer x2 + Event_Decoder     input_manager.circ
├── FSM_Main           FSM générale (12 états, Moore)   FSM_main.circ
│   └── out_mode       décodeur de mode (one-hot)
├── Field_select       choix h/min (Horloge, Alarme)    reveil.circ
├── Field_select_3     choix h/min/s (Minuteur)         reveil.circ
├── Horloge            Time_Setting + 3 compteurs       horloge.circ
├── Alarm              Alarm_setting, comparateur, Alarm_FSM   alarm.circ
├── stopwatch          Stopwatch_Counter + Stopwatch_FSM       stopwatch.circ
├── countdown          Countdown_Setting/Counter/FSM    countdown.circ
├── Music_Manager      Music_Control, Music_Selector, Note_Sequencer,
│                      Melody_1..3, Note_Generator      Music_Manager.circ
├── J1_random_8bits_mem  J1_FSM, random_8bits_creator, count_3s,
│                        point_counter                  J1_random_led_memories.circ
└── display_manager    MUX 17 bits, Binary_to_BCD, BCD_to_7Segment,
                       BCD_to_ASCII, LCD_Message, Music_Display,
                       LCD_Driver                       display_manager.circ
```

`Sound_Manager.circ` existe mais n'est pas utilisé : le buzzer est piloté directement par `Music_Manager.Tone`.

## Conventions générales

- **Une seule horloge globale `clk`**, partout. Les fréquences lentes sont des **ticks** (impulsions d'un cycle) branchés sur les **enable**, jamais sur une entrée d'horloge (une horloge dérivée de la logique crée des décalages et des glitches sur FPGA).
- **Fréquence réelle de `clk` sur la carte : 1,000 MHz** (mesurée). Avant correction (diviseur calculé pour 1,0417 MHz), l'horloge prenait ≈ 2 min de retard par heure.
  - Diviseur : Maximum Value = N − 1, N = f_clk / f_tick. Pour 100 Hz : N = 10 000 → Max `0x270F`.
- `rst` actif haut, sur les entrées R. Au MAIN il vient de la pin `RESET` (DIP-switch SW9).
- **Boutons** : actifs bas sur la carte, mais Logisim les inverse d'après la définition de la carte : une pin bouton vaut **1 quand appuyé**.
- **Même mécanisme pour les afficheurs** : Logisim inverse les HEX (actifs bas) d'après la définition de la carte et **ignore l'attribut « Active On High »** de l'afficheur. Sur la carte, un **1 allume le segment** → ROM 7 segments **active haute**.
- **Bascule D avec enable** : celle de logisim-evolution n'en a pas → **Register 1 bit** (entrée WE).
- **Mode SIM** : réduire la Maximum Value des gros compteurs pour simuler, puis remettre la vraie valeur avant le téléchargement.
- Noms de sous-circuits uniques entre fichiers (pas de `main` dans les modules).
- **Ordre des ports d'un sous-circuit = ordre vertical des pins** (entrées à gauche, sorties à droite, triées par y). Déplacer ou supprimer une pin **décale les ports** dans les circuits parents (les fils restent en place mais se retrouvent sur d'autres signaux). Ajouter une pin **sous** les autres pour ne rien décaler.
- **Tunnels** : reliés uniquement par nom exact (attention aux fautes de frappe et aux largeurs).
- Pour chaque module : **une impulsion d'un cycle** pour une action (start/stop, +1, check), **un niveau** pour un mode (set_x, edit).

### Bus de temps (17 bits)

Chaque mode envoie son temps au display sur un bus de 17 bits construit par un splitter :

| Bits  | Contenu  | Largeur |
|-------|----------|---------|
| 0–5   | secondes | 6       |
| 6–11  | minutes  | 6       |
| 12–16 | heures   | 5       |

- `clk_time` = Horloge, `alm_time` = Alarme (secondes = constante 0), `chr_time` = Chrono, `tmr_time` = Minuteur.
- Certains splitters du MAIN sont câblés « à l'envers » (heures sur la branche 0) : c'est correct tant que la répartition des bits suit le tableau.

### Brochage du compteur Logisim

| Entrée / sortie       | Rôle                                               |
|-----------------------|----------------------------------------------------|
| R                     | Reset asynchrone                                   |
| M1[load] / M2[count]  | 0 = comptage                                       |
| M3[up] / M4[down]     | 1 = comptage croissant                             |
| G5                    | Enable                                             |
| `2,3,5+/C6`           | Entrée d'horloge                                   |
| `3CT=max`             | 1 quand le compteur est au max (indépendant de G5) |

## Mode d'emploi (rapport, page 1)

### Commandes

| Action          | Événement | Rôle général          |
|-----------------|-----------|-----------------------|
| Bouton 1 seul   | `next`    | suivant / +1          |
| Bouton 2 seul   | `enter`   | valider / agir        |
| Boutons 1 + 2   | `back`    | retour / quitter      |

Les événements sont émis **au relâchement** (permet de détecter l'appui simultané).

| DIP-switch | Rôle |
|---|---|
| SW9 | `RESET` général |
| SW0 | Alarme armée (LED allumée) ; le baisser coupe la sonnerie |
| SW1–SW8 | Saisie de la séquence dans le jeu de mémoire |

Les DIP-switches ne pilotent pas la FSM générale (exigence de la consigne).

### Modes

`next` en VIEW : Horloge → Réveil → Chronomètre → Minuteur → Musique → Jeu de mémoire → Horloge. `enter` en VIEW : entrer dans le mode (EDIT, « EDIT » affiché sur le LCD). `back` en EDIT : revenir en VIEW. `back` en VIEW : sans effet.

| Mode | En EDIT : `next` | En EDIT : `enter` | En EDIT : `back` |
|---|---|---|---|
| Horloge | +1 sur le champ choisi | champ suivant (h ↔ min) | quitter (secondes figées pendant le réglage) |
| Réveil | +1 sur le champ choisi | champ suivant (h ↔ min) | quitter |
| Chronomètre | – | start / pause | remise à zéro + quitter |
| Minuteur | +1 sur le champ choisi | champ suivant (h → min → s) | lance le décompte + quitter |
| Musique | mélodie suivante | écouter / arrêter la mélodie | quitter |
| Jeu de mémoire | – | `check` (vérifier la réponse) | quitter le jeu |

- **Réveil** : SW0 en haut = alarme armée. À l'heure réglée, la mélodie choisie dans le mode Musique est jouée sur le buzzer. Baisser SW0 coupe la sonnerie ; le remonter réarme l'alarme.
- **Minuteur** : revenir en réglage annule le décompte. À 00:00:00 il sonne ; n'importe quel bouton coupe la sonnerie.
- **Chronomètre** : quitter son écran avec `back` le remet à zéro.
- **Jeu de mémoire** : baisser tous les switches SW1–SW8 → une séquence aléatoire s'affiche ≈ 3 s sur les LEDs → la recopier avec les switches → `enter` : +1 point si juste, score remis à 0 sinon (score max 10, affiché « Points: XX » sur le LCD). Rebaisser tous les switches pour la manche suivante.
- **LCD** : ligne 1 = nom du mode ; ligne 2 = « EDIT » en réglage, le titre de la mélodie en mode Musique (« EDIT » passe alors sur la ligne 1), « Points: XX » dans le jeu.

## FSM générale : FSM_Main (rapport, page 2)

- FSM de **Moore**, méthode du cours (diagramme → table de transition → Karnaugh → équations).
- État sur 4 bits `E M2 M1 M0` : `M` = mode affiché, `E` = 1 en réglage (EDIT). 12 états : VIEW_x = `0 M`, EDIT_x = `1 M`.

| Mode           | M2 M1 M0 | Sortie one-hot |
|----------------|----------|----------------|
| Horloge        | 000      | H              |
| Réveil         | 001      | A              |
| Chronomètre    | 010      | C              |
| Minuteur       | 011      | M              |
| Musique        | 100      | J1_Mus         |
| Jeu de mémoire | 101      | J2_Mem         |

- Transitions : VIEW_x —`next`→ VIEW_(x+1 mod 6), VIEW_x —`enter`→ EDIT_x, EDIT_x —`back`→ VIEW_x, sinon on reste.
- Codes 110 / 111 : retour inconditionnel à 000 (sécurité, jamais atteints en usage normal).
- Découpage du calcul : le mode n'avance que sur `A = N·¬E` (en EDIT, `next` appartient au sous-module) → Karnaugh 4 variables (A, M2, M1, M0) pour M, petite table pour E.
- Équations :
  - `D2 = M2·¬M1·¬A + M2·¬M1·¬M0 + ¬M2·M1·M0·A`
  - `D1 = ¬M2·M1·¬A + ¬M2·M1·¬M0 + ¬M2·¬M1·M0·A`
  - `D0 = (A ⊕ M0)·¬(M2·M1)`
  - `DE = V + E·¬B` (V = enter, B = back ; B·V impossible → don't care)
- Logique de sortie : `out_mode` décode `M` en one-hot ; sorties `M2 M1 M0` (sélection du display) et `E`.
- Au MAIN : `set_x = E · x` (une porte AND par module) = « ce module a la main » → `set_H`, `set_A`, `set_C`, `set_M`, `set_Music`, `set_J_Mem`.
- Principe d'interface : la FSM générale ne connaît que le mode et VIEW/EDIT ; chaque module gère seul ses actions internes. Les modules filtrent eux-mêmes `next`/`enter` avec leur `set_x`.

## FSM secondaires intéressantes (rapport, pages 2–3)

### Event_Decoder (Input_Manager) – Mealy, 4 états

Transforme 2 boutons en 3 commandes.

| État | C1 C0 | Signification            |
|------|-------|--------------------------|
| IDLE | 00    | Aucun bouton             |
| P1   | 10    | Bouton 1 a été appuyé    |
| P2   | 01    | Bouton 2 a été appuyé    |
| PB   | 11    | Les deux ont été appuyés |

- `D1 = b1 + b2·C1`, `D0 = b2 + b1·C0`
- `next = C1·¬C0·¬b1·¬b2`, `enter = ¬C1·C0·¬b1·¬b2`, `back = C1·C0·¬b1·¬b2`
- Mealy par structure, mais comportement synchrone (b1, b2 sortent de registres). Une version Moore demanderait 7 états.
- Précédé d'un **Debouncer** par bouton (schéma du cours) : `key → FF1 → FF2 → FF3 (Register, WE = 3CT) → b` ; `XOR(FF1, FF2) + rst` sur le R d'un compteur 15 bits (Max `0x7FFF` ≈ 33 ms à 1 MHz), G5 = `¬3CT`.

### Field_select (Horloge, Alarme) – Moore, 2 états

- Entrées `En` (enter), `Set_x`, `Nex` (next). `sel` = 0 : heures, 1 : minutes (Register 1 bit).
- `D_sel = Set_x · (sel ⊕ En)` ; `inc_h = Nex·¬sel`, `inc_m = Nex·sel`.
- Le `enter` qui fait entrer en EDIT n'est pas vu (E vaut encore 0 à ce cycle) → on commence toujours par les heures.

### Field_select_3 (Minuteur) – compteur mod 3

- Ordre des pins : `Nex`, `En`, `Set_x` (différent de Field_select).
- `D1 = Set·(En·S0 + ¬En·S1)`, `D0 = Set·(En·¬S1·¬S0 + ¬En·S0)` ; `inc_h = Nex·¬S1·¬S0`, `inc_m = Nex·¬S1·S0`, `inc_s = Nex·S1·¬S0`.

### Alarm_FSM – 3 états

| État (Q1 Q0) | Rôle                               | Ringing |
|--------------|------------------------------------|---------|
| 00 IDLE      | attend                             | 0       |
| 10 RING      | sonne (indéfiniment)               | 1       |
| 01 STOPPED   | coupée, attend la fin de `Match`   | 0       |

- `Match` = heures et minutes égales, secondes = 0 (dure 1 s).
- IDLE → RING si `Match · Alarm_ON` ; RING → STOPPED si `¬Alarm_ON` ; STOPPED → IDLE quand `Match` = 0 (évite un redéclenchement dans la même seconde).

### Countdown_FSM – 4 états

| État  | Code | Rôle                        |
|-------|------|-----------------------------|
| IDLE  | 00   | arrêté                      |
| RUN   | 01   | décompte (`Run` = 1)        |
| PAUSE | 10   | en pause                    |
| RING  | 11   | sonne                       |

- Tout est piloté par l'impulsion `Start_Stop` : IDLE → RUN (+ `Load` de la durée réglée), RUN → PAUSE, PAUSE → RUN, RING → IDLE ; RUN → RING sur `Done` (00:00:00).
- `Set_Mode` = 1 force IDLE. L'entrée `alarm_ON` (SW0) intervient aussi dans la sonnerie.

### J1_FSM (jeu de mémoire) – Moore, 3 états

| État  | S1 S0 | LEDs              | Rôle                              |
|-------|-------|-------------------|-----------------------------------|
| IDLE  | 00    | éteintes          | attend que tous les switches soient à 0 |
| SHOW  | 01    | séquence          | affichage pendant 3 s             |
| INPUT | 10    | DIP-switches      | saisie, attend `check`            |

- Entrées : `en` (= `set_J_Mem`), `check` (= `enter · set_J_Mem`), `t3` (3 s écoulées), `z` (tous les switches à 0, NOR à 8 entrées).
- Transitions : IDLE → SHOW si `en·z` ; SHOW → INPUT si `t3` ; INPUT → IDLE sur `check` ; retour en IDLE si `en` = 0.
- `D0 = en·(¬S1·¬S0·z + S0·¬t3)`, `D1 = en·(S0·t3 + S1·¬check)`
- Sorties : `show = S0`, `player_input = S1`, `load = en·¬S1·¬S0·z` (capture d'une nouvelle séquence), `check_ok = S1·check`.
- LEDs : `LED_i = show·rand_i + player_input·DP_i`.
- `count_3s` : compteur 2 bits, EN = `show·tick_1Hz·¬3CT`, R = `rst + ¬show`, `t3 = 3CT`.
- `random_8bits_creator` : compteur 6 bits libre (EN = `tick_100Hz`) ; registre 6 bits avec WE = `load` (l'instant d'appui du joueur rend la valeur imprévisible) ; réseau de XOR → 8 bits tous distincts.
- `point_counter` : compteur 4 bits, EN = `check_ok·egal·¬3CT` (sature à 10), R = `rst + check_ok·¬egal` ; `egal` = sortie « = » d'un comparateur 8 bits (séquence / switches).

### Music_Manager – musique et alarme sonore

- `Music_Control` : `Music_Next = J1·N` (mélodie suivante), `Music_Preview` = bascule T basculée par `J1·V` (écoute on/off), remise à 0 hors du mode Musique.
- `Music_Selector` : compteur 2 bits (3 mélodies), EN = `Music_Next` → `Music_Select`.
- `Play = Music_Preview + Alarm_Ringing` (`Alarm_Ringing` = sonnerie de l'alarme OU du minuteur).
- `Note_Sequencer` : compteur 5 bits (32 notes), EN = `Play·Tick_4Hz` (4 notes/s), R = `rst + ¬Play`.
- `Melody_1..3` : ROM 32 × 4 bits (code de note). MUX selon `Music_Select`. Mélodies : Frère Jacques, Au clair de la lune, Ode à la joie.
- `Note_Generator` : ROM code de note → demi-période ; compteur (registre + additionneur) remis à 0 à la demi-période, bascule T → signal carré à la fréquence de la note (f = f_clk / (2N)) ; code de silence → sortie à 0.
- `Tone` → pin `Buzzer` (buzzer passif sur GPIO), pin `gnd` sur l'autre broche.

## Logique de liaison dans le MAIN (reveil.circ)

- `set_x = E · x` pour chaque mode.
- Horloge, Alarme : `Field_select` → `Inc_Hour` / `Inc_Minute` ; `Set_Mode` = `set_H` / `set_A`.
- Chronomètre : `Start_Stop = enter · set_C` (impulsion ; un niveau ferait basculer `Run` à chaque cycle) ; `Stopwatch_Clear = back · set_C`.
- Minuteur : `Countdown_Set_Mode = set_M` ; démarrage par une bascule D, `D = back · set_M` → impulsion **retardée d'un cycle** (au cycle du `back`, Set_Mode vaut encore 1 et forcerait IDLE) ; `Start_Stop = Q + Countdown_Ringing·(next + enter + back)`.
- Alarme : `Alarm_ON` ← `SW_Alarm_ON` (aussi vers `LED_Alarm_ON` et `countdown.alarm_ON`).
- Musique : `Music_Manager.J1 = set_Music` ; `Alarm_Ringing = Ringing_A + Ringing_C`.
- Jeu : `start = set_J_Mem`, `check = enter · set_J_Mem`, DIP SW1–SW8, `player_score` → `display_manager.score_jeu`.

## Solution périphérique : Display_Manager (rapport, pages 2–3)

| Entrée | Rôle |
|---|---|
| `clk_time`, `alm_time`, `chr_time`, `tmr_time` | bus de temps 17 bits par mode |
| `score_jeu` (4 bits) | score du jeu de mémoire |
| `mode` (3 bits), `Edit`, `J_Music`, `Music_Select` | sélection des messages |
| `CLK`, `Reset` | |

Sorties : `Diz/Unit_Hours`, `Diz/Unit_Minutes`, `Diz/Unit_Seconds` (7 bits), `SCL`, `SDA`.

### Afficheurs 7 segments

- MUX 8:1 de 17 bits (sel = `mode`, entrées 4–7 = 0) → splitter → 3 × `Binary_to_BCD` (heures complétées à 6 bits) → 6 × `BCD_to_7Segment`.
- `Binary_to_BCD` (0–59) : comparateurs ≥ 10/20/30/40/50 + soustracteurs + MUX en cascade pour les unités ; Priority Encoder pour les dizaines.
- `BCD_to_7Segment` : ROM 16 × 7, bit 0 = a … bit 6 = g, **active haute** :

| Chiffre | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | 10–15 |
|---------|----|----|----|----|----|----|----|----|----|----|-------|
| ROM     | 3F | 06 | 5B | 4F | 66 | 6D | 7D | 07 | 7F | 6F | 00    |

### LCD 16x2 (I2C)

- Driver fourni `lcd1602i2c_driver` (encapsulé dans `LCD_Driver`), 4 entrées de 64 bits = 4 × 8 caractères ASCII (poids forts = caractère de gauche, pas d'accents : police A00).
- `LCD_Message` :
  - ligne 1 : 2 MUX 8:1 (sel = `mode`) sur des constantes 64 bits ; en mode Musique + EDIT, 2 MUX 2:1 remplacent le titre par « Musique     EDIT » ;
  - ligne 2 : « EDIT » si `edit` (MUX 2:1), titre de la mélodie (`Music_Display`, ROM de constantes selon `Music_Select`) si `J_Music`.
- Ligne « Points: XX » (dans `display_manager`) : `score_jeu` → `Binary_to_BCD` → 2 × `BCD_to_ASCII` (+ 0x30) → splitter 64 bits (fan-out 8 : dizaines, unités, 6 espaces) ; constante « Points: » ; 2 MUX 2:1 avant le driver, sel = `Edit · (mode = 101)`.
- **Rafraîchissement** : le driver n'écrit le texte qu'une fois après son reset. Trois détecteurs de changement (Register + Comparator) sur `{edit, mode}`, `Music_Select` et `score_jeu` ; `¬(=)` OR `Reset` → `Reset_n` du driver → impulsion d'un cycle à chaque changement.

| Mode           | R1C0                 | R1C8                 |
|----------------|----------------------|----------------------|
| Horloge        | `0x20202020486f726c` | `0x6f67652020202020` |
| Reveil         | `0x2020202020526576` | `0x65696c2020202020` |
| Chronometre    | `0x20204368726f6e6f` | `0x6d65747265202020` |
| Minuteur       | `0x202020204d696e75` | `0x7465757220202020` |
| Musique (EDIT) | `0x4d75736971756520` | `0x2020202045444954` |
| Jeu de memoire | `0x204a657520646520` | `0x6d656d6f69726520` |
| ligne 2 EDIT   | `0x2020202020204544` | `0x4954202020202020` |
| « Points: »    | `0x506f696e74733a20` | (dynamique)          |

### Buzzer

- Buzzer passif sur GPIO : signal carré à la fréquence de la note, généré par `Note_Generator` (voir Music_Manager).

## Brochage carte (FPGA Commander)

| Pin Logisim | Carte |
|---|---|
| `Btn_1`, `Btn_2` | les 2 boutons poussoirs |
| `RESET` | DIP-switch SW9 |
| `SW_Alarm_ON` | DIP-switch SW0 |
| `DipSwitch_1` (jeu, 8 bits) | DIP-switches SW1–SW8 |
| `LED_Alarm_ON` | LED rouge la plus à gauche |
| LEDs du jeu (`LED_1…8`) | les 8 LEDs rouges suivantes |
| `L_7_Segment_Display_1…6` | HEX5 … HEX0 (heures → secondes) |
| `GPIO1` (SDA), `GPIO3` (SCL) | GPIO, LCD I2C |
| `Buzzer`, `gnd` | GPIO, buzzer |

Tous les DIP-switches (SW0–SW9) sont utilisés.

## Problèmes rencontrés et solutions (rapport, page 3)

| Problème | Cause | Solution |
|---|---|---|
| 2 boutons pour piloter 6 modes | peu d'entrées | Event_Decoder : appui simultané = `back`, événements au relâchement |
| Rebonds des boutons | contacts mécaniques | Debouncer à compteur (stabilité ≈ 33 ms) |
| Régler h/min/s avec 2 boutons | un seul `next` pour plusieurs champs | Field_select (FSM 2 états) et Field_select_3 (mod 3) |
| Horloge en retard de 2 min/h | diviseur calculé pour 1,0417 MHz | fréquence mesurée (1 MHz), Max `0x270F` |
| Chiffres « en négatif » sur la carte | ROM active basse + inversion automatique de Logisim vers les HEX | ROM active haute |
| Dizaines / unités échangées | pins de `Binary_to_BCD` déplacées → ordre des ports changé | pin `Tens` replacée au-dessus |
| Chrono sans pause | `Start_Stop` sur un niveau → bascule à chaque cycle | impulsion `enter · set_C` |
| Minuteur qui ne démarre pas | `Set_Mode` force IDLE au cycle du `back` | impulsion retardée d'un cycle (bascule D) |
| « 88 » sur le minuteur | 2 entrées de `Field_select_3` inversées → +1 à chaque cycle | rebranchement |
| LCD figé | le driver n'écrit qu'après un reset | détecteurs de changement → impulsion sur `Reset_n` |
| Séquence du jeu qui change pendant l'affichage | registre capturé tant que `start` = 1 | capture sur l'impulsion `load` de J1_FSM |
| LEDs du jeu identiques / constantes | réseau de XOR mal formé (termes qui s'annulent) | XOR revérifiés, 8 bits distincts |

## Plan conseillé du rapport (consigne : 3 pages A4)

**Page 1 – description générale et mode d'emploi**
- Présentation : réveil de voyage, 2 boutons, DIP-switches, 6 afficheurs 7 segments, LCD 16x2, buzzer.
- Tableau des fonctionnalités (base, simples, complexes).
- Commandes (`next` / `enter` / `back`, DIP-switches) et tableau du mode d'emploi par mode.

**Pages 2–3 – solutions techniques**
- **Schéma-bloc** de l'architecture : `input_manager` → `FSM_Main` → modules ; modules → `display_manager` / `Music_Manager` ; `clock_manager` (ticks) vers tous.
- **FSM générale** : diagramme d'états (6 VIEW / 6 EDIT, forme compacte X ↔ Edit X), codage `E M2 M1 M0`, équations, sortie `set_x`.
- **FSM secondaires** (au choix, les plus intéressantes) : Event_Decoder (2 boutons → 3 commandes), J1_FSM (jeu), Countdown_FSM ou Field_select.
- **Périphériques** : LCD (messages, rafraîchissement par détection de changement), buzzer (générateur de notes, séquenceur).
- **Solutions originales / problèmes rencontrés** : extrait du tableau ci-dessus.
- **Diagrammes temporels** utiles :
  - Debouncer + Event_Decoder : `key` avec rebonds → `b` → impulsion `next` au relâchement ; appui des 2 boutons → `back` seul ;
  - démarrage du minuteur : `back`, `set_M`, `Q` (retard d'un cycle), `Start_Stop`, `Run` ;
  - rafraîchissement LCD : `mode` change → `Reset_n` (impulsion) ;
  - jeu : `show` (3 s) → `player_input` → `check` → `check_ok`, `load`.
- Schémas inspirés de logisim-evolution, simplifiés pour rester lisibles.

## Vidéo (3 min max, 100 MB)

Suggestion d'ordre : réglage de l'heure → réglage et déclenchement du réveil (mélodie, arrêt avec SW0) → chronomètre (start, pause, remise à zéro) → minuteur (réglage, décompte, sonnerie) → musique (choix, écoute) → jeu de mémoire (une manche juste, une fausse). Expliquer brièvement chaque commande en la faisant.

## Barème (rappel)

- Base 5.0 ; 2 fonctions simples → 5.5 ; 1 complexe → 5.75 ; 2 complexes → 6.0.
- Sans LCD ni buzzer : −1.5 ; buzzer seul : −1.0.
- Notation : fonctionnalité, rapport (qualité, précision des explications), développement modulaire et hiérarchique, présentation (vidéo claire et préparée).

## Rendu (07.12.2026, 08:00, déposé par un seul étudiant)

- Un seul fichier `.circ` contenant tout le projet, dernière version fonctionnelle sur la carte
- Vidéo de démonstration (3 min max, 100 MB)
- Rapport de 3 pages A4
- Retour de la carte le même jour, 15:15–17:00, CM-1
