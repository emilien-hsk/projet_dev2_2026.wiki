# Application

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Base :** [cahier des charges](Jeu-Scout) et [modélisation](Mod%C3%A9lisation). Les identifiants cités (F-xx, EF-xx.y, RM-xx, ENF-xx, QO-xx) renvoient au cahier des charges. Les spécifications des méthodes sont sur la page [Spécifications](Sp%C3%A9cifications).
- **Code :** dépôt [emilien-hsk/projet_dev2_2026](https://github.com/emilien-hsk/projet_dev2_2026), fichiers `domaine.py`, `tui.py` et `gui.py`, et tests `test_*.py`.
- **Version décrite :** itération 2, qui couvre [F-01](Jeu-Scout#f-01) à [F-05](Jeu-Scout#f-05), sans les postes duels, et première version de l’interface graphique (itération 3, en cours).
- **État du dépôt au 01/12/2026 :** F-01 à F-05 et les 12 spécifications PRE/POST sont sur `main`, avec les tests unitaires de William et de Théo (page [Validation](Validation)) et une première version de l’interface graphique (`gui.py`). Les corrections de l’interface graphique et l’enregistrement du planning sont proposés dans la [PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6), en attente de relecture.

### Déclaration d’usage de l’IA

| Élément | Outil | Usage |
|---|---|---|
| Code de l’itération 2 (F-03, F-04, F-05, heure de fin par défaut) | Claude Opus 5.5 (Anthropic), via Claude Code | Génération du code ; identifiée dans les en-têtes des fichiers et dans les messages de commit. |
| Cette page | Claude Opus 5.5 (Anthropic), via Claude Code | Rédaction de la page à partir du code du dépôt et du cahier des charges ; les exemples ont été vérifiés en exécutant le code. |

---

## Sommaire

1. [Versions](#versions)
2. [Périmètre réalisé](#perimetre)
3. [Lancer et utiliser l’application](#utilisation)
4. [Organisation du code](#code)
5. [Algorithme de rotation](#rotation)
6. [Statut des exigences](#statut)
7. [Lien avec la modélisation](#modelisation)
8. [Limites connues et suite](#suite)

---

<a id="versions"></a>

## 1. Versions

| Version | Date | Contenu |
|---|---|---|
| MVP | Code du 03/11/2026, démonstration au TP de la semaine 7 | F-01 Préparer un grand jeu ; F-02 Établir la rotation, sans les postes duels : planning par équipe et par poste, export dans `planning.txt`. |
| Itération 2 | 12/11/2026, démonstration au client le 16/11/2026 | F-05 Classement ; F-03 Suivi du jeu ; F-04 Encodage et correction des scores ; heure de fin proposée par défaut à 17h30 (EF-01.8) ; spécifications PRE/POST dans le code. |
| Itération 3 (en cours) | Depuis le 01/12/2026 | Interface graphique Tkinter (`gui.py`), première version, puis corrections et enregistrement du planning ([PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6)) ; tests unitaires (page [Validation](Validation)) ; README du dépôt. |

Les comptes-rendus des démonstrations sont sur la page [Comptes-rendus des démos](Comptes-rendus-des-d%C3%A9mos).

Dans le dépôt, chaque étudiant commite lui-même sa partie de l’itération 2 (voir l’historique des commits).

---

<a id="perimetre"></a>

## 2. Périmètre réalisé

| Fonctionnalité | Réalisée | Remarque |
|---|---|---|
| F-01 Préparer un grand jeu | Oui (MVP) | Sans le type de poste (simple ou duel) ; voir le [statut des exigences](#statut). |
| F-02 Établir la rotation des équipes | Oui (MVP), sans les postes duels | Planning consultable par équipe et par poste, et enregistrable dans un fichier texte prêt à imprimer. |
| F-03 Suivre le déroulement du jeu en direct | Oui (itération 2) | Situation affichée à la demande ; pas encore de rafraîchissement automatique (EF-03.4). |
| F-04 Encoder et corriger le score d’une équipe | Oui (itération 2) | — |
| F-05 Consulter le classement | Oui (itération 2) | Équipes à égalité ex aequo, en attendant QO-02. |
| F-06 Gérer un imprévu | Non | Itération suivante. |
| F-07 Masquer le classement en fin de jeu | Non | Optionnelle, sous réserve de QO-11. |

L’application fonctionne dans un terminal (interface textuelle) et, depuis le 01/12/2026, dans une première version d’interface graphique ; les deux s’appuient sur la même logique métier (contrainte C-07). Elle donne à Fennec :
- une rotation sans collision calculée automatiquement (O-01) ;
- une fiche par poste pour les animateurs ;
- la position de chaque équipe à tout moment (O-04) ;
- un classement calculé automatiquement à partir des scores encodés (O-02).

---

<a id="utilisation"></a>

## 3. Lancer et utiliser l’application

**Prérequis.** Python 3, sans bibliothèque externe : seuls des modules standard sont utilisés (`datetime` et `enum`, plus `tkinter` pour l’interface graphique et `unittest` pour les tests). Aucune connexion Internet n’est nécessaire (ENF-01).

```
git clone https://github.com/emilien-hsk/projet_dev2_2026.git
cd projet_dev2_2026
python tui.py        # interface en terminal
python gui.py        # interface graphique
```

La suite de cette section décrit l’interface en terminal ; l’interface graphique est décrite à la [fin de la section](#gui).

**Menu principal.**

```
========== Grands jeux des Hérons ==========
 1. Préparer un nouveau grand jeu
 2. Charger l'exemple (7 équipes, 6 postes)
 3. Voir le planning des équipes
 4. Voir le planning des postes
 5. Enregistrer le planning dans un fichier
 6. Voir le classement
 7. Suivre le jeu (où est chaque équipe)
 8. Encoder ou corriger un score
 0. Quitter
Ton choix :
```

| Choix | Effet |
|---|---|
| 1 | Demande le nom du jeu, l’heure de début et l’heure de fin (Entrée = 17h30), puis les équipes et les postes un par un (une ligne vide termine la liste). La rotation est calculée aussitôt. |
| 2 | Charge le jeu « La malédiction du capitaine Barbe-Grise » : 7 équipes (Loups, Aigles, Castors, Renards, Faucons, Ours, Lynx) et 6 postes (Corde, Boussole, Énigme, Course, Nœuds, Trésor), de 14h00 à 17h30. La rotation est calculée aussitôt. |
| 3 | Affiche, pour chaque équipe, ses créneaux et ses postes. |
| 4 | Affiche, pour chaque poste (poste d’attente compris), l’équipe attendue à chaque créneau, ou « (libre) ». |
| 5 | Écrit le nom du jeu et les deux plannings dans `planning.txt` (UTF-8), dans le dossier depuis lequel le programme est lancé. |
| 6 | Affiche le classement : rang, équipe et total des points. Il est recalculé à chaque affichage à partir des scores encodés. |
| 7 | Demande l’heure (Entrée = l’heure de l’ordinateur). Affiche, pour chaque équipe, où elle est, où elle va ensuite, et l’état de chacune de ses épreuves : jouée, en cours ou à venir. |
| 8 | Demande l’heure (Entrée = l’heure de l’ordinateur), liste les épreuves commencées sans score, puis celles déjà notées, et demande le numéro de l’épreuve puis le score. Choisir une épreuve déjà notée affiche son score et permet de le corriger. |
| 0 | Quitte le programme. |

Les choix 3 à 8 sont refusés tant qu’aucune rotation n’a été calculée.

**Saisie.**
- Les heures s’écrivent `14:00`, `14h00`, `14H00` ou `14h`. Une heure non comprise est redemandée. Pendant une démonstration, on peut taper une heure fictive (par exemple `14h25`) au lieu de l’heure réelle.
- Si l’heure de fin n’est pas après l’heure de début, un message l’explique et les deux heures sont redemandées.
- Un nom d’équipe ou de poste vide, ou déjà utilisé (sans tenir compte des majuscules ni des espaces autour du nom), est refusé avec un message, et la saisie continue.
- Un score doit être un nombre entier de 0 à 10. Un score refusé laisse l’épreuve inchangée.

**Exemples (sortie réelle, après le choix 2).**

Choix 7 à 14h25 :

```
===== SUIVI À 14h25 : créneau 14h20-14h40 =====

Loups : maintenant Boussole, ensuite Énigme à 14h40
  14h00-14h20  Corde          jouée
  14h20-14h40  Boussole       en cours
  14h40-15h00  Énigme         à venir
  15h00-15h20  Course         à venir
  15h20-15h40  Nœuds          à venir
  15h40-16h00  Trésor         à venir
  16h00-16h20  Attente (QG)   à venir
...
```

Choix 8 à 14h25 : épreuve 1 (Loups à Corde), score 7. Puis de nouveau le choix 8 : épreuve 12, pour corriger ce 7 en 9.

```
Épreuves à noter :
   1. 14h00-14h20  Aigles au poste Boussole
   ...
  11. 14h20-14h40  Lynx au poste Corde
Épreuves déjà notées (pour corriger) :
  12. 14h00-14h20  Loups au poste Corde : 7 pts
Numéro de l'épreuve (Entrée pour annuler) : 12
Score actuel : 7. Tape le nouveau score pour le corriger.
Score (0 à 10) : 9
Score corrigé.
```

Choix 6 :

```
===== CLASSEMENT =====
   1. Loups          9 pts
   2. Aigles         0 pts
   2. Castors        0 pts
   ...
```

<a id="gui"></a>

**Interface graphique (première version, 01/12/2026).** `python gui.py` ouvre une fenêtre en trois zones, au-dessus d’une zone de texte où s’affichent les plannings, le classement et le suivi.

| Zone | Ce qu’elle permet |
|---|---|
| 1. Préparer le jeu | Saisir le nom, l’heure de début et l’heure de fin (vide = 17h30), puis cliquer sur « Créer le jeu ». Ajouter les équipes et les postes un par un, ou cliquer sur « Charger l’exemple ». Cliquer ensuite sur « Calculer la rotation ». Une équipe ou un poste ajouté après le calcul efface la rotation, qu’il faut recalculer ; dès qu’un score est encodé, plus aucun ajout n’est possible. Recalculer la rotation alors que des scores sont encodés les efface : une confirmation est demandée. |
| 2. Voir | Boutons « Planning équipes », « Planning postes », « Enregistrer le planning », « Classement » et « Suivi ». « Enregistrer le planning » demande où enregistrer le fichier texte (par défaut `planning.txt`), avec le même contenu que le choix 5 de l’interface en terminal. Le champ « Heure » (vide = l’heure de l’ordinateur) sert au suivi et à l’encodage des scores. |
| 3. Encoder ou corriger un score | « Encoder les scores » ouvre le créneau de l’heure choisie (le premier avant le jeu, le dernier après la fin) ; ◀ et ▶ passent au créneau précédent ou suivant. Chaque équipe du créneau (hors poste d’attente) a une case pour son score : taper le score puis cliquer sur OK ou appuyer sur Entrée. Un score déjà encodé est affiché dans sa case et peut être corrigé de la même façon. |

Sous les zones, un message confirme l’action en vert, ou explique l’erreur en rouge (« Oups, … »). Les heures et les scores suivent les mêmes règles que dans l’interface en terminal. La zone des scores est vidée à chaque nouveau jeu et à chaque nouvelle rotation ([PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6)).

---

<a id="code"></a>

## 4. Organisation du code

| Fichier | Rôle |
|---|---|
| `domaine.py` | Logique métier : classes du domaine, calcul de la rotation, suivi, scores et classement. Ne fait ni `print` ni `input` : en cas de problème, il lève une `ErreurJeu` dont le message est destiné à Fennec. |
| `tui.py` | Interface textuelle : menu, saisies et affichages. Elle intercepte les `ErreurJeu` et affiche leur message. |
| `gui.py` | Interface graphique (Tkinter), première version. Elle appelle `domaine.py` et réutilise les fonctions d’affichage de `tui.py` (`lignes_par_equipe`, `lignes_par_poste`, `lignes_classement`, `lignes_suivi`) ainsi que le jeu d’exemple et l’écriture du planning (`ecrire_planning`). Elle intercepte aussi les `ErreurJeu` et affiche leur message. |
| `test_suivi.py`, `test_preparation.py`, `test_classement.py`, `test_planning.py` | Tests unitaires (voir la page [Validation](Validation)). |

Cette séparation suit la contrainte C-07 : l’interface graphique s’appuie sur `domaine.py` sans le modifier. Le diagramme des classes se trouve dans la [Modélisation, section 3.1](Mod%C3%A9lisation#31-classes-du-code-actuel).

| Méthode | Rôle | Exigences |
|---|---|---|
| `GrandJeu(nom, debut, fin)` | Crée le jeu ; refuse une heure de fin qui n’est pas après l’heure de début. | EF-01.3, EF-01.4, RM-07 |
| `ajouter_equipe(nom)`, `ajouter_poste(nom)` | Ajoutent une équipe ou un poste, après contrôle du nom par `verifier_nom`. Une rotation déjà calculée est effacée (elle ne correspondrait plus) ; l’ajout est refusé dès qu’un score est encodé ([PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6)). | EF-01.1, EF-01.2, EF-01.5, EF-01.6 |
| `verifier_nom(nom, deja_la)` | Retire les espaces autour du nom, refuse un nom vide ou déjà présent (sans tenir compte des majuscules) et renvoie le nom nettoyé. | EF-01.1, EF-01.2 |
| `calculer_rotation()` | Contrôle la configuration, ajoute le poste d’attente si nécessaire, découpe le jeu en créneaux et crée les passages (voir la [section 5](#rotation)). | EF-02.1, EF-02.2, EF-02.5 à EF-02.8 |
| `passages_de(equipe)`, `equipe_au_poste(poste, creneau)` | Planning par équipe et par poste. | EF-02.3 |
| `creneau_a`, `passage_actuel`, `passage_suivant`, `Passage.etat` | Suivi : où est une équipe, où elle va, état de chaque épreuve. | EF-03.1, EF-03.2, EF-03.3, EF-03.5 |
| `passages_a_noter`, `encoder_score`, `corriger_score`, `Passage.peut_recevoir_score` | Scores : épreuves à noter, encodage, correction, refus au poste d’attente et avant le début de l’épreuve. | EF-04.1 à EF-04.6 |
| `classement()`, `Classement.lignes()` | Totaux, tri, rangs (ex aequo). | EF-05.1 à EF-05.3 |

---

<a id="rotation"></a>

## 5. Algorithme de rotation

`calculer_rotation()` procède en quatre étapes.

1. **Contrôle de la configuration** ([EF-02.7](Jeu-Scout#ef-02-7)). Il faut au moins une équipe et un poste, et au plus une équipe de plus que de postes. Sinon, une `ErreurJeu` indique la cause.
2. **Positions.** La liste des positions reprend les postes. Si les équipes sont plus nombreuses que les postes, un poste « Attente (QG) » est ajouté ([RM-08](Jeu-Scout#rm-08)). On note *n* le nombre de positions.
3. **Créneaux.** Des créneaux de 20 minutes se suivent à partir de l’heure de début ([RM-06](Jeu-Scout#rm-06), [RM-07](Jeu-Scout#rm-07)) : au plus *n*, et aucun ne se termine après l’heure de fin ([EF-02.6](Jeu-Scout#ef-02-6)). Si aucun créneau ne tient avant l’heure de fin, une `ErreurJeu` l’indique.
4. **Passages.** Au créneau *t* (0, 1, 2…), l’équipe *i* va à la position **(*i* + *t*) mod *n*** : c’est une rotation en décalage.

**Pourquoi les règles sont respectées.**

- **Aucune collision** ([EF-02.2](Jeu-Scout#ef-02-2), O-01). Sur un même créneau, deux équipes différentes *i* et *j* reçoivent des positions différentes, puisque *i* et *j* sont tous deux inférieurs à *n* (il y a au plus *n* équipes).
- **Aucun poste refait** ([EF-02.8](Jeu-Scout#ef-02-8), RM-09). Une même équipe occupe à chaque créneau une position différente, puisqu’il y a au plus *n* créneaux.
- **Poste d’attente au plus une fois** ([EF-02.5](Jeu-Scout#ef-02-5), RM-08). C’est une position comme les autres : la propriété précédente s’applique, et il n’accueille jamais plus d’une équipe à la fois.
- **Une position par équipe et par créneau** ([EF-02.1](Jeu-Scout#ef-02-1)). Chaque équipe a exactement un poste, ou le poste d’attente, à chaque créneau.

**Conséquences.**

- Si les équipes sont moins nombreuses que les postes, certains postes sont libres sur certains créneaux (« (libre) » dans le planning des postes).
- La rotation dure au plus un tour, soit *n* créneaux, même s’il reste du temps avant l’heure de fin. Par exemple, 6 équipes et 6 postes de 14h00 à 17h30 donnent 6 créneaux, jusqu’à 16h00. Aller plus loin obligerait une équipe à refaire un poste, ce qu’exclut RM-09 (sous réserve de QO-07).
- Si le jeu est trop court pour un tour complet, chaque équipe ne fait qu’une partie des postes, ce que RM-09 autorise. Certaines équipes peuvent alors ne pas passer par le poste d’attente. Par exemple, 12 équipes et 11 postes de 14h00 à 17h30 donnent 10 créneaux pour 12 positions.

**Exemple : rotation calculée pour le jeu d’exemple** (7 équipes, 6 postes, donc 7 positions et 7 créneaux). Le poste d’attente remonte d’une ligne à chaque créneau.

| Équipe | 14h00 | 14h20 | 14h40 | 15h00 | 15h20 | 15h40 | 16h00 |
|---|---|---|---|---|---|---|---|
| **Loups** | Corde | Boussole | Énigme | Course | Nœuds | Trésor | Attente (QG) |
| **Aigles** | Boussole | Énigme | Course | Nœuds | Trésor | Attente (QG) | Corde |
| **Castors** | Énigme | Course | Nœuds | Trésor | Attente (QG) | Corde | Boussole |
| **Renards** | Course | Nœuds | Trésor | Attente (QG) | Corde | Boussole | Énigme |
| **Faucons** | Nœuds | Trésor | Attente (QG) | Corde | Boussole | Énigme | Course |
| **Ours** | Trésor | Attente (QG) | Corde | Boussole | Énigme | Course | Nœuds |
| **Lynx** | Attente (QG) | Corde | Boussole | Énigme | Course | Nœuds | Trésor |

---

<a id="statut"></a>

## 6. Statut des exigences

**Légende.** *Réalisée* : l’exigence est satisfaite. *Partielle* : elle l’est en partie. *Non réalisée* : elle n’est pas encore codée. *Hors MVP* : elle est prévue à une itération suivante.

### F-01 : Préparer un grand jeu

| Exigence | Statut | Remarque |
|---|---|---|
| [EF-01.1](Jeu-Scout#ef-01-1) | Réalisée | Équipes encodées une à une ; un nom vide ou déjà utilisé (sans tenir compte des majuscules) est refusé. |
| [EF-01.2](Jeu-Scout#ef-01-2) | Réalisée | Postes encodés un à un, avec les mêmes contrôles. L’état ouvert ou fermé d’un poste n’existe pas encore (F-06). |
| [EF-01.3](Jeu-Scout#ef-01-3) | Réalisée | Le premier créneau commence à l’heure de début. |
| [EF-01.4](Jeu-Scout#ef-01-4) | Réalisée | Le nom du jeu est affiché dans le message de confirmation de la rotation et en tête de `planning.txt`. |
| [EF-01.5](Jeu-Scout#ef-01-5) | Réalisée | Aucune limite sur le nombre d’équipes. Pour obtenir une rotation, 12 équipes demandent toutefois au moins 11 postes (voir EF-02.7). |
| [EF-01.6](Jeu-Scout#ef-01-6) | Réalisée | Aucune limite sur le nombre de postes ; 12 équipes et 12 postes de 14h00 à 17h30 donnent 10 créneaux. |
| [EF-01.7](Jeu-Scout#ef-01-7) | Hors MVP | Tous les postes sont simples ; en attendant, un duel peut être encodé comme poste simple. |
| [EF-01.8](Jeu-Scout#ef-01-8) | Réalisée (itération 2) | L’heure de fin est proposée à 17h30 : il suffit d’appuyer sur Entrée. |

### F-02 : Établir la rotation des équipes

| Exigence | Statut | Remarque |
|---|---|---|
| [EF-02.1](Jeu-Scout#ef-02-1) | Réalisée | Chaque équipe a exactement un poste, ou le poste d’attente, à chaque créneau. |
| [EF-02.2](Jeu-Scout#ef-02-2) | Réalisée | Garantie par la rotation en décalage ([section 5](#rotation)). |
| [EF-02.3](Jeu-Scout#ef-02-3) | Réalisée | Planning par équipe (choix 3), par poste (choix 4) et dans `planning.txt` (choix 5). |
| [EF-02.4](Jeu-Scout#ef-02-4) | Hors MVP | Postes duels. |
| [EF-02.5](Jeu-Scout#ef-02-5) | Réalisée | Au plus une équipe par créneau au poste d’attente, et chaque équipe y passe au plus une fois. Avec la situation du critère d’acceptation (7 équipes, 6 postes, de 14h00 à 16h20), chaque équipe y passe exactement une fois. |
| [EF-02.6](Jeu-Scout#ef-02-6) | Réalisée | Aucun créneau ne se termine après l’heure de fin. Situation du critère d’acceptation (10 équipes, 10 postes, de 14h00 à 17h30) : 10 créneaux, le dernier de 17h00 à 17h20. La rotation dure toutefois au plus un tour ([section 5](#rotation)). |
| [EF-02.7](Jeu-Scout#ef-02-7) | Partielle | Un message donne la cause dans trois cas : aucune équipe ou aucun poste, plus d’une équipe de plus que de postes, jeu trop court pour un créneau. La situation du critère d’acceptation (12 équipes, 10 postes, de 14h00 à 17h30) est bien refusée. L’application refuse toutefois aussi des configurations réalisables : son poste d’attente n’accueille qu’une équipe par créneau, alors que l’hypothèse de QO-13 ne limite pas sa capacité (par exemple 12 équipes, 10 postes et un seul créneau). |
| [EF-02.8](Jeu-Scout#ef-02-8) | Réalisée | Garantie par la rotation en décalage ([section 5](#rotation)). |

### F-03 : Suivre le déroulement du jeu en direct

| Exigence | Statut | Remarque |
|---|---|---|
| [EF-03.1](Jeu-Scout#ef-03-1) | Réalisée | Choix 7 : « maintenant » donne le poste actuel de chaque équipe. Exemple à 14h25 : Loups est à Boussole (créneau 14h20-14h40). |
| [EF-03.2](Jeu-Scout#ef-03-2) | Réalisée | « ensuite » donne le poste suivant et son heure, ou « plus rien » au dernier créneau. |
| [EF-03.3](Jeu-Scout#ef-03-3) | Réalisée | Chaque épreuve est marquée « jouée », « en cours » ou « à venir ». L’état « score en attente » proposé dans QO-08 n’existe pas encore. |
| [EF-03.4](Jeu-Scout#ef-03-4) | Non réalisée | Pas de rafraîchissement automatique : l’interface `input()`/`print()` ne peut pas se mettre à jour pendant qu’elle attend une saisie. La situation est recalculée à chaque choix 7. La première version de l’interface graphique ne se rafraîchit pas encore non plus : la situation est recalculée à chaque clic sur « Suivi ». |
| [EF-03.5](Jeu-Scout#ef-03-5) | Réalisée | Une équipe au poste d’attente est affichée « maintenant Attente (QG) ». |

### F-04 : Encoder et corriger le score d’une équipe

| Exigence | Statut | Remarque |
|---|---|---|
| [EF-04.1](Jeu-Scout#ef-04-1) | Réalisée | Choix 8 : un score peut être encodé dès que le créneau de l’épreuve a commencé. |
| [EF-04.2](Jeu-Scout#ef-04-2) | Réalisée | -1 est refusé : « le score doit être un nombre entier de 0 à 10. » ; 0 est accepté. |
| [EF-04.3](Jeu-Scout#ef-04-3) | Réalisée | 11 est refusé avec le même message ; 10 est accepté. |
| [EF-04.4](Jeu-Scout#ef-04-4) | Réalisée | Les épreuves déjà notées sont listées à part, avec leur score ; en choisir une propose la correction. Le domaine refuse aussi un second encodage, avec un message qui donne le score existant. |
| [EF-04.5](Jeu-Scout#ef-04-5) | Réalisée | La correction remplace le score, avec les mêmes contrôles de plage ; le total de l’équipe en tient compte. |
| [EF-04.6](Jeu-Scout#ef-04-6) | Réalisée | Les passages au poste d’attente ne sont jamais proposés, et le domaine les refuse. |

### F-05 : Consulter le classement

| Exigence | Statut | Remarque |
|---|---|---|
| [EF-05.1](Jeu-Scout#ef-05-1) | Réalisée | Total des scores encodés de chaque équipe. |
| [EF-05.2](Jeu-Scout#ef-05-2) | Réalisée | Tri par total décroissant ; des équipes à égalité ont le même rang (1, 2, 2, 4), en attendant une règle de départage (QO-02). |
| [EF-05.3](Jeu-Scout#ef-05-3) | Réalisée | Le classement est recalculé à chaque affichage (choix 6) à partir des scores actuels : il tient toujours compte du dernier score encodé ou corrigé. |

### F-06 et F-07

Toutes les exigences de F-06 et F-07 sont *hors MVP*.

### Exigences non fonctionnelles

| Exigence | Statut | Remarque |
|---|---|---|
| [ENF-01](Jeu-Scout#enf-01) | Réalisée | Python et bibliothèque standard uniquement ; aucun accès au réseau. |
| [ENF-02](Jeu-Scout#enf-02) | Réalisée | Classement de 12 équipes (120 passages) calculé en moins d’une milliseconde, lors d’une mesure ponctuelle. |
| [ENF-03](Jeu-Scout#enf-03) | Réalisée pour l’établissement du planning | Rotation calculée en moins d’une milliseconde pour 12 équipes et 12 postes (10 créneaux). Le recalcul après imprévu (F-06) n’est pas encore codé. |
| [ENF-04](Jeu-Scout#enf-04) | Non réalisée | Aucune sauvegarde : le jeu et ses scores sont perdus à la fermeture du programme. `planning.txt` est un export et ne peut pas être rechargé. |
| [ENF-05](Jeu-Scout#enf-05) | Non vérifiée | L’encodage d’un score demande trois saisies (heure, numéro, score) ; le test chronométré avec trois personnes reste à faire. |

---

<a id="modelisation"></a>

## 7. Lien avec la modélisation

Le diagramme de classes de la [Modélisation](Mod%C3%A9lisation#3-diagramme-de-classes) est aligné sur ce code : la section 3.1 décrit exactement `domaine.py`, la section 3.2 ce qu’il faudra ajouter pour F-06 et les postes duels. Les diagrammes de séquence SD-F01 à SD-F04 décrivent le déroulement réel du code. Comme prévu par la modélisation, le domaine ne fait ni `print` ni `input` et signale les erreurs par une seule exception, `ErreurJeu`.

**Choix d’interface.** L’interface textuelle utilise `input()` et `print()`. Ce choix suffit pour F-01 à F-05, mais il empêche le rafraîchissement automatique du suivi (EF-03.4). L’interface graphique peut le permettre, mais ce n’est pas encore codé.

---

<a id="suite"></a>

## 8. Limites connues et suite

**Limites connues.**

- Il ne peut pas y avoir plus d’une équipe de plus que de postes (voir EF-02.7).
- La rotation s’arrête après un tour complet, même s’il reste du temps avant l’heure de fin (voir la [section 5](#rotation)).
- Le suivi ne se rafraîchit pas tout seul (EF-03.4).
- Rien n’est sauvegardé : fermer le programme fait perdre le jeu et ses scores (ENF-04).
- Dans l’interface en terminal, `planning.txt` est écrasé à chaque enregistrement et créé dans le dossier depuis lequel le programme est lancé (l’interface graphique demande où l’enregistrer).
- Si la rotation est impossible après la saisie d’un jeu (choix 1), il faut ressaisir tout le jeu.
- Les tests unitaires couvrent 78 % de `domaine.py` ; les scores (F-04) et les cas d’erreur de la rotation ne sont pas encore testés (voir la page [Validation](Validation)).
- Une fois un score encodé, on ne peut plus ajouter d’équipe ni de poste : changer le jeu en cours relève de F-06 (imprévus), pas encore codé.

**Suite.** D’après les modalités du cours et le cahier des charges (sections 3.1 et 6.2) :
- tests unitaires d’Emilien et de Jason (semaine 11) ;
- relecture et fusion de la [PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6) (corrections de l’interface graphique et enregistrement du planning), pour la deuxième démonstration (semaine 12) ;
- comptes-rendus des démonstrations à compléter (page [Comptes-rendus des démos](Comptes-rendus-des-d%C3%A9mos)) ;
- puis F-06, les postes duels et la sauvegarde.
