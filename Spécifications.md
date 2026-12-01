# Spécifications

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

- **Consigne :** chaque étudiant spécifie trois méthodes non triviales du projet, différentes pour chacun : signature, lien vers le code, tableau des valeurs d’entrée et de sortie, spécification PRE/POST.
- **Code :** dépôt [emilien-hsk/projet_dev2_2026](https://github.com/emilien-hsk/projet_dev2_2026), fichiers `domaine.py` et `tui.py`, version de l’itération 2 (F-01 à F-05). Les mêmes spécifications figurent dans les docstrings du code.
- **Répartition :** chacun spécifie les méthodes du thème de sa fiche de cas d’utilisation (voir la [Modélisation](Mod%C3%A9lisation)).

### Déclaration d’usage de l’IA

| Élément | Outil | Usage |
|---|---|---|
| Cette page | Claude Opus 5.5 (Anthropic), via Claude Code | Rédaction de la page ; chaque ligne des tableaux a été vérifiée en exécutant le code (102 vérifications). |

---

## Sommaire

- [Conventions](#conventions)
- [Emilien Henskens](#emilien-henskens) : rotation (F-02)
- [Jason Nanwoung Keuzoh](#jason-nanwoung-keuzoh) : scores (F-04)
- [William Tala Tawembe](#william-tala-tawembe) : suivi en direct (F-03)
- [Théo Vanroy](#théo-vanroy) : préparation du jeu (F-01) et classement (F-05)

---

## Conventions

- **Format.** Chaque spécification suit le même format, repris tel quel dans la docstring de la méthode : `PRE` (ce qui doit être vrai avant l’appel), `POST` (ce qui est garanti après l’appel quand la PRE est respectée), `RAISES` (les exceptions levées et dans quels cas).
- **Heures.** Les heures du jeu sont des `datetime` lus sans date par `datetime.strptime(..., "%H:%M")` : ils sont tous le 1er janvier 1900. Dans les tableaux, « 14h25 » signifie `datetime.strptime("14:25", "%H:%M")`. Le paramètre `maintenant` désigne l’heure à laquelle Fennec consulte ou encode.
- **Erreurs.** « ErreurJeu : *message* » signifie que la méthode lève `ErreurJeu` avec ce message exact.
- **Jeu d’exemple.** Plusieurs tableaux utilisent le jeu du choix 2 du menu : « La malédiction du capitaine Barbe-Grise », 7 équipes (Loups, Aigles, Castors, Renards, Faucons, Ours, Lynx), 6 postes (Corde, Boussole, Énigme, Course, Nœuds, Trésor), de 14h00 à 17h30, rotation calculée. Sa rotation complète est donnée sur la page [Application](Application#rotation). Par exemple, Loups fait Corde, Boussole, Énigme, Course, Nœuds, Trésor puis le poste d’attente, et Lynx commence au poste d’attente.
- **Liens vers le code.** Depuis le 01/12/2026, les 12 spécifications sont dans les docstrings du code sur `main`. Les liens sont des liens permanents vers le commit [`63cf89d`](https://github.com/emilien-hsk/projet_dev2_2026/commit/63cf89da0140ce7b0692c0c1ebed863b6fad090e) du 01/12/2026 : leurs numéros de ligne restent justes même quand le code change ensuite. Pour la version la plus récente d’une méthode, ouvrir le même fichier sur `main`.
- **Tests.** Chaque ligne d’un tableau devient un test unitaire : `test_suivi.py` (William), `test_preparation.py` et `test_classement.py` (Théo). L’état des tests de chacun et la couverture de code sont sur la page [Validation](Validation).

---

## Emilien Henskens

### 1. `GrandJeu.calculer_rotation`

**Signature :** `def calculer_rotation(self)` → `None` (modifie le jeu).

**Code :** [`domaine.py`, lignes 206 à 261](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L206-L261)

**Spécification**

```
PRE : les noms des équipes et des postes sont uniques et
      self.debut < self.fin (garanti par ajouter_equipe,
      ajouter_poste et le constructeur).
POST : avec E équipes et P postes, si 1 <= E <= P + 1 et si au moins
       un créneau de 20 minutes tient entre self.debut et self.fin :
       - self.positions = les P postes, suivis d'un poste
         « Attente (QG) » si E = P + 1 ; self.postes est inchangé ;
       - self.creneaux = k créneaux consécutifs à partir de self.debut,
         où k = le plus petit entre le nombre de positions et le
         nombre de créneaux de 20 minutes qui finissent au plus tard
         à self.fin ;
       - self.passages = k × E passages : au créneau t, l'équipe i est
         à la position (i + t) modulo le nombre de positions. Deux
         équipes ne sont donc jamais au même endroit sur un créneau,
         et une équipe ne passe jamais deux fois au même endroit.
       Les résultats d'un calcul précédent sont remplacés.
       En cas d'erreur, positions, creneaux et passages sont inchangés.
RAISES : ErreurJeu si E = 0 ou P = 0 ; ErreurJeu si E > P + 1 ;
         ErreurJeu si aucun créneau de 20 minutes ne tient.
```

**Tableau des valeurs d’entrée/sortie** (entrée : l’état du jeu avant l’appel)

| # | Équipes / postes / heures | Sortie attendue |
|---|---|---|
| 1 | Jeu d’exemple : 7 / 6, de 14h00 à 17h30 | `positions` : les 6 postes puis « Attente (QG) » ; 7 créneaux, de 14h00-14h20 à 16h00-16h20 ; 49 passages ; à 14h00, Loups est à Corde et Lynx au poste d’attente |
| 2 | 6 / 6, de 14h00 à 16h00 | 6 créneaux, 36 passages, pas de poste d’attente |
| 3 | 10 / 10, de 14h00 à 17h30 | 10 créneaux, le dernier de 17h00 à 17h20 |
| 4 | 2 / 4, de 14h00 à 17h00 | 4 créneaux, 8 passages : 2 postes libres à chaque créneau |
| 5 | 7 / 6, de 14h00 à 15h00 | 3 créneaux seulement, 21 passages |
| 6 | 0 équipe, 3 postes | ErreurJeu : il faut au moins une équipe et un poste. |
| 7 | 3 équipes, 0 poste | ErreurJeu : il faut au moins une équipe et un poste. |
| 8 | 8 / 6 | ErreurJeu : 8 équipes pour 6 postes, c'est trop. Il faut au maximum une équipe de plus que de postes. |
| 9 | 2 / 2, de 14h00 à 14h10 | ErreurJeu : le jeu est trop court pour un créneau de 20 minutes. |
| 10 | Jeu d’exemple, rotation calculée deux fois de suite | Toujours 49 passages, 6 postes et 7 positions : rien n’est dupliqué |
| 11 | 8 / 6, calcul refusé (cas 8) | `positions`, `creneaux` et `passages` restent vides |

Dans tous les cas valides (1 à 5, ainsi que 12 / 11 et 1 / 1), aucun couple (poste, créneau) et aucun couple (équipe, poste) n’apparaît deux fois.

### 2. `GrandJeu.equipe_au_poste`

**Signature :** `def equipe_au_poste(self, poste, creneau)` → `Equipe` ou `None`. Types : `poste` : `Poste`, `creneau` : `Creneau`.

**Code :** [`domaine.py`, lignes 269 à 284](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L269-L284)

**Spécification**

```
PRE : poste est un objet de self.positions et creneau un objet de
      self.creneaux (comparés par identité, pas par nom).
POST : renvoie l'équipe du passage qui a ce poste et ce créneau,
       ou None si le poste est libre pendant ce créneau (moins
       d'équipes que de postes) ou si la rotation n'est pas calculée.
       Il y a au plus un tel passage (aucune collision, F-02).
       Le jeu n'est pas modifié.
RAISES : rien.
```

**Tableau des valeurs d’entrée/sortie** (jeu d’exemple, sauf indication contraire)

| # | `poste` | `creneau` | Sortie attendue |
|---|---|---|---|
| 1 | Corde | 14h00-14h20 | Loups |
| 2 | Corde | 14h20-14h40 | Lynx |
| 3 | Attente (QG) | 14h00-14h20 | Lynx |
| 4 | Trésor | 16h00-16h20 | Lynx |
| 5 | P3 d’un jeu à 2 équipes et 4 postes | 14h00-14h20 | `None` (poste libre) |
| 6 | Un nouvel objet `Poste("Corde")`, qui n’est pas celui du jeu | 14h00-14h20 | `None` (comparaison par identité) |
| 7 | Un poste d’un jeu dont la rotation n’est pas calculée | `Creneau(14h00)` | `None` |

### 3. `tui.lignes_par_poste`

**Signature :** `def lignes_par_poste(jeu)` → `list` de `str`. Type : `jeu` : `GrandJeu`.

**Code :** [`tui.py`, lignes 107 à 132](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/tui.py#L107-L132)

**Spécification**

```
PRE : jeu est un GrandJeu dont la rotation est calculée
      (jeu.a_une_rotation() vaut True).
POST : renvoie une liste de chaînes : le titre
       « ===== PLANNING PAR POSTE ===== », puis, pour chaque position
       de jeu.positions (poste d'attente compris), une ligne vide, le nom
       du poste et une ligne « <créneau>  <équipe> » par créneau, où
       <équipe> vaut « (libre) » si personne n'occupe le poste.
       La liste compte donc 1 + nb de positions × (2 + nb de créneaux)
       lignes. Rien n'est affiché et le jeu n'est pas modifié.
RAISES : rien.
```

**Tableau des valeurs d’entrée/sortie**

| # | `jeu` | Sortie attendue |
|---|---|---|
| 1 | Jeu d’exemple | 64 lignes (1 + 7 × (2 + 7)). Les quatre premières : `"===== PLANNING PAR POSTE ====="`, `""`, `"Corde"`, `"  14h00-14h20  Loups"`. Les huit dernières : `"Attente (QG)"` puis ses 7 créneaux, le dernier étant `"  16h00-16h20  Loups"` |
| 2 | 2 équipes, 4 postes, de 14h00 à 17h00 | 25 lignes (1 + 4 × (2 + 4)), dont 8 lignes « (libre) » |
| 3 | 1 équipe « E1 », 1 poste « P1 », de 14h00 à 14h20 | `["===== PLANNING PAR POSTE =====", "", "P1", "  14h00-14h20  E1"]` |

---

## Jason Nanwoung Keuzoh

### 1. `Passage.encoder_score`

**Signature :** `def encoder_score(self, valeur)` → `None` (modifie le passage). Type attendu : `valeur` : `int`.

**Code :** [`domaine.py`, lignes 88 à 100](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L88-L100)

**Spécification**

```
PRE : le passage n'est pas au poste d'attente et son créneau a commencé
      (GrandJeu.encoder_score le vérifie avec peut_recevoir_score).
POST : si valeur est un entier de 0 à 10 et que le passage n'avait pas
       encore de score, self.score vaut valeur.
       Sinon, self.score n'est pas modifié.
RAISES : ErreurJeu si valeur n'est pas un entier de 0 à 10 (contrôlé en premier) ;
         ErreurJeu si un score est déjà encodé : le message donne ce
         score et propose de le corriger.
```

**Tableau des valeurs d’entrée/sortie** (passage de Castors au poste Énigme, créneau 14h20-14h40)

| # | `score` avant | `valeur` | Sortie attendue | `score` après |
|---|---|---|---|---|
| 1 | `None` | `7` | — | `7` |
| 2 | `None` | `0` | — (borne basse acceptée) | `0` |
| 3 | `None` | `10` | — (borne haute acceptée) | `10` |
| 4 | `None` | `-1` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `None` |
| 5 | `None` | `11` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `None` |
| 6 | `None` | `7.5` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `None` |
| 7 | `None` | `"7"` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `None` |
| 8 | `None` | `True` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `None` |
| 9 | `7` | `8` | ErreurJeu : cette épreuve a déjà un score (7). Corrige-le si besoin. | `7` |
| 10 | `7` | `11` | ErreurJeu : le score doit être un nombre entier de 0 à 10. (la plage est contrôlée en premier) | `7` |

### 2. `Passage.corriger_score`

**Signature :** `def corriger_score(self, valeur)` → `None` (modifie le passage). Type attendu : `valeur` : `int`.

**Code :** [`domaine.py`, lignes 102 à 114](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L102-L114)

**Spécification**

```
PRE : aucune (les cas invalides sont refusés par une exception).
POST : si valeur est un entier de 0 à 10 et qu'un score était déjà
       encodé, self.score vaut valeur : l'ancien score n'est plus
       pris en compte, ni dans le planning ni dans le classement.
       Sinon, self.score n'est pas modifié.
RAISES : ErreurJeu si valeur n'est pas un entier de 0 à 10 (contrôlé en premier) ;
         ErreurJeu si aucun score n'est encore encodé.
```

**Tableau des valeurs d’entrée/sortie** (même passage)

| # | `score` avant | `valeur` | Sortie attendue | `score` après |
|---|---|---|---|---|
| 1 | `3` | `8` | — (cas d’EF-04.5) | `8` |
| 2 | `3` | `0` | — | `0` |
| 3 | `3` | `3` | — (même valeur) | `3` |
| 4 | `3` | `11` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `3` |
| 5 | `3` | `-1` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `3` |
| 6 | `None` | `5` | ErreurJeu : cette épreuve n'a pas encore de score à corriger. | `None` |
| 7 | `None` | `11` | ErreurJeu : le score doit être un nombre entier de 0 à 10. | `None` |

### 3. `GrandJeu.passages_a_noter`

**Signature :** `def passages_a_noter(self, maintenant)` → `list` de `Passage`. Type : `maintenant` : `datetime`.

**Code :** [`domaine.py`, lignes 333 à 342](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L333-L342)

**Spécification**

```
PRE : maintenant est un datetime du même jour que les heures du jeu.
POST : renvoie une nouvelle liste, dans l'ordre des créneaux puis des
       équipes, des passages qui n'ont pas encore de score, qui ne sont
       pas au poste d'attente et dont le créneau a commencé
       (creneau.debut <= maintenant). Liste vide si la rotation n'est
       pas calculée. Le jeu n'est pas modifié.
RAISES : rien.
```

**Tableau des valeurs d’entrée/sortie** (jeu d’exemple, sauf indication contraire)

| # | Situation | `maintenant` | Sortie attendue |
|---|---|---|---|
| 1 | Aucun score encodé | 13h59 | `[]` (le jeu n’a pas commencé) |
| 2 | Aucun score encodé | 14h00 | 6 passages, ceux du créneau 14h00-14h20 sauf Lynx (au poste d’attente). Le premier est Loups à Corde |
| 3 | Aucun score encodé | 14h25 | 12 passages (2 créneaux × 6 équipes, celle du poste d’attente étant exclue) |
| 4 | Le 7 de Loups à Corde (14h00) est encodé | 14h25 | 11 passages |
| 5 | Aucun score encodé | 16h30 (jeu terminé) | 42 passages (7 créneaux × 6) |
| 6 | Jeu dont la rotation n’est pas calculée | 15h00 | `[]` |

---

## William Tala Tawembe

### 1. `Passage.etat`

**Signature :** `def etat(self, maintenant)` → `EtatPassage` (`A_VENIR`, `EN_COURS` ou `JOUE`). Type : `maintenant` : `datetime`.

**Code :** [`domaine.py`, lignes 60 à 75](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L60-L75)

**Spécification**

```
PRE : maintenant est un datetime du même jour que les heures du jeu
      (le 1er janvier 1900, comme les heures lues par l'interface).
POST : renvoie EtatPassage.EN_COURS si creneau.debut <= maintenant
       < creneau.fin ; EtatPassage.JOUE si maintenant >= creneau.fin ;
       EtatPassage.A_VENIR si maintenant < creneau.debut.
       Le passage n'est pas modifié.
RAISES : rien.
```

**Tableau des valeurs d’entrée/sortie** (passage de Loups à Boussole, créneau 14h20-14h40)

| # | `maintenant` | Sortie attendue |
|---|---|---|
| 1 | 14h00 | `EtatPassage.A_VENIR` |
| 2 | 14h19 | `EtatPassage.A_VENIR` |
| 3 | 14h20 | `EtatPassage.EN_COURS` (le début est compris) |
| 4 | 14h39 | `EtatPassage.EN_COURS` |
| 5 | 14h40 | `EtatPassage.JOUE` (la fin est exclue) |
| 6 | 17h00 | `EtatPassage.JOUE` |
| 7 | 14h05, pour un passage au poste d’attente sur le créneau 14h00-14h20 | `EtatPassage.EN_COURS` |

### 2. `GrandJeu.passage_actuel`

**Signature :** `def passage_actuel(self, equipe, maintenant)` → `Passage` ou `None`. Types : `equipe` : `Equipe`, `maintenant` : `datetime`.

**Code :** [`domaine.py`, lignes 293 à 308](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L293-L308)

**Spécification**

```
PRE : equipe est une équipe du jeu (un objet de self.equipes) ;
      maintenant est un datetime du même jour que les heures du jeu.
POST : renvoie le passage de equipe dont le créneau contient maintenant
       (début compris, fin exclue) ; ce passage peut être au poste
       d'attente. Renvoie None si aucun créneau ne contient maintenant
       (avant le début du jeu, après la fin du dernier créneau, ou
       rotation pas encore calculée). Le jeu n'est pas modifié.
RAISES : rien.
```

**Tableau des valeurs d’entrée/sortie** (jeu d’exemple ; la sortie donne le poste et le créneau du passage)

| # | `equipe` | `maintenant` | Sortie attendue |
|---|---|---|---|
| 1 | Loups | 13h59 | `None` (le jeu n’a pas commencé) |
| 2 | Loups | 14h00 | Corde, 14h00-14h20 |
| 3 | Loups | 14h25 | Boussole, 14h20-14h40 |
| 4 | Loups | 14h40 | Énigme, 14h40-15h00 (changement de créneau) |
| 5 | Lynx | 14h05 | Attente (QG), 14h00-14h20 |
| 6 | Loups | 16h19 | Attente (QG), 16h00-16h20 |
| 7 | Loups | 16h20 | `None` (le dernier créneau est fini) |
| 8 | E1 d’un jeu dont la rotation n’est pas calculée | 14h05 | `None` |

### 3. `GrandJeu.passage_suivant`

**Signature :** `def passage_suivant(self, equipe, maintenant)` → `Passage` ou `None`. Types : `equipe` : `Equipe`, `maintenant` : `datetime`.

**Code :** [`domaine.py`, lignes 310 à 325](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L310-L325)

**Spécification**

```
PRE : equipe est une équipe du jeu (un objet de self.equipes) ;
      maintenant est un datetime du même jour que les heures du jeu.
POST : renvoie le premier passage de equipe, dans l'ordre des créneaux,
       dont le créneau commence strictement après maintenant.
       Renvoie None si l'équipe n'a plus d'épreuve à venir (dernier
       créneau en cours ou jeu terminé) ou si la rotation n'est pas
       calculée. Le jeu n'est pas modifié.
RAISES : rien.
```

**Tableau des valeurs d’entrée/sortie** (jeu d’exemple)

| # | `equipe` | `maintenant` | Sortie attendue |
|---|---|---|---|
| 1 | Loups | 13h59 | Corde, 14h00-14h20 |
| 2 | Loups | 14h00 | Boussole, 14h20-14h40 (le créneau de 14h00 a commencé) |
| 3 | Loups | 14h25 | Énigme, 14h40-15h00 |
| 4 | Loups | 15h45 | Attente (QG), 16h00-16h20 |
| 5 | Loups | 16h05 | `None` (dernier créneau en cours) |
| 6 | Loups | 17h00 | `None` (jeu terminé) |
| 7 | E1 d’un jeu dont la rotation n’est pas calculée | 14h05 | `None` |

---

## Théo Vanroy

### 1. `GrandJeu.verifier_nom`

**Signature :** `def verifier_nom(self, nom, deja_la)` → `str`. Types : `nom` : `str`, `deja_la` : `list` d’`Equipe` ou de `Poste`.

**Code :** [`domaine.py`, lignes 186 à 204](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L186-L204)

**Spécification**

```
PRE : nom est une chaîne (str) ; deja_la est une liste d'objets qui ont
      un attribut nom de type str (les équipes ou les postes du jeu).
POST : renvoie nom sans les espaces du début et de la fin. Ce nom n'est
       pas vide et il est différent, sans tenir compte des majuscules,
       du nom de chaque élément de deja_la. deja_la n'est pas modifiée.
RAISES : ErreurJeu si le nom nettoyé est vide ;
         ErreurJeu si un élément de deja_la porte déjà ce nom
         (majuscules ignorées).
```

**Tableau des valeurs d’entrée/sortie** ([Loups] désigne une liste qui contient l’équipe « Loups »)

| # | `nom` | `deja_la` | Sortie attendue |
|---|---|---|---|
| 1 | `"Aigles"` | [Loups] | `"Aigles"` |
| 2 | `"  Aigles  "` | [Loups] | `"Aigles"` (espaces retirés) |
| 3 | `"Loups des bois"` | [Loups] | `"Loups des bois"` |
| 4 | `"Loups"` | `[]` | `"Loups"` |
| 5 | `"loups"` | [Loups] | ErreurJeu : « loups » existe déjà. |
| 6 | `" LOUPS "` | [Loups] | ErreurJeu : « LOUPS » existe déjà. |
| 7 | `""` | [Loups] | ErreurJeu : le nom ne peut pas être vide. |
| 8 | `"   "` | `[]` | ErreurJeu : le nom ne peut pas être vide. |

Dans tous les cas, `deja_la` garde ses éléments : la méthode ne fait que vérifier.

### 2. `tui.demander_heure`

**Signature :** `def demander_heure(question, defaut=None)` → `datetime`. Types : `question` : `str`, `defaut` : `datetime` ou `None`.

**Code :** [`tui.py`, lignes 17 à 39](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/tui.py#L17-L39)

**Spécification**

```
PRE : question est une chaîne (str) ; defaut est None ou un datetime.
POST : renvoie un datetime du 1er janvier 1900 à l'heure tapée.
       Sont acceptés « 14:00 », « 14h00 », « 14H00 », « 14h » (= 14h00)
       et « 9h5 » (= 09h05), avec ou sans espaces autour.
       Si la réponse est vide et que defaut n'est pas None, renvoie defaut.
       Après chaque réponse incomprise (vide sans défaut, « 25h », « midi »…),
       affiche un message d'aide et repose la question.
RAISES : rien (une réponse incomprise est redemandée).
```

**Tableau des valeurs d’entrée/sortie** (entrée : les réponses tapées successivement au clavier)

| # | Réponses tapées | `defaut` | Heure renvoyée | Messages d’aide affichés |
|---|---|---|---|---|
| 1 | `14:00` | `None` | 14h00 | 0 |
| 2 | `14h00` | `None` | 14h00 | 0 |
| 3 | `14H30` | `None` | 14h30 | 0 |
| 4 | `14h` | `None` | 14h00 | 0 |
| 5 | ` 9h5 ` (espaces autour) | `None` | 09h05 | 0 |
| 6 | (Entrée seule) | 17h30 | 17h30 | 0 |
| 7 | `15h45` | 17h30 | 15h45 | 0 |
| 8 | (Entrée seule), puis `14h` | `None` | 14h00 | 1 |
| 9 | `25h`, `midi`, puis `14h` | `None` | 14h00 | 2 |
| 10 | `14:60`, puis `23:59` | `None` | 23h59 | 1 |

### 3. `Classement.lignes`

**Signature :** `def lignes(self)` → `list` de `LigneClassement` (attributs `rang`, `equipe`, `total`).

**Code :** [`domaine.py`, lignes 130 à 162](https://github.com/emilien-hsk/projet_dev2_2026/blob/63cf89da0140ce7b0692c0c1ebed863b6fad090e/domaine.py#L130-L162)

**Spécification**

```
PRE : self.equipes est une liste d'Equipe ; chaque passage de
      self.passages a un score None ou entier de 0 à 10.
POST : renvoie une nouvelle liste de LigneClassement, une par équipe
       de self.equipes, triée par total décroissant.
       Le total d'une équipe est la somme de ses scores encodés
       (0 si elle n'en a aucun ; les scores None sont ignorés).
       Le rang vaut 1 + le nombre d'équipes qui ont un total
       strictement plus grand : des équipes à égalité ont le même
       rang (ex aequo, QO-02) et gardent l'ordre de self.equipes.
       self.equipes et self.passages ne sont pas modifiées.
RAISES : rien.
```

**Tableau des valeurs d’entrée/sortie** (entrée : les équipes, dans l’ordre, et leurs scores ; sortie : les lignes (rang, équipe, total))

| # | Équipes et scores encodés | Sortie attendue |
|---|---|---|
| 1 | A : 7, 8 ; B : 9, 4 | (1, A, 15), (2, B, 13) |
| 2 | A : 7, 8 ; B : 9, 4, 10 | (1, B, 23), (2, A, 15) |
| 3 | A : 10 ; B : 8 ; C : 8 ; D : 5 | (1, A, 10), (2, B, 8), (2, C, 8), (4, D, 5) |
| 4 | A, B et C sans aucun score | (1, A, 0), (1, B, 0), (1, C, 0) |
| 5 | A : un passage sans score et un 6 ; B : un passage sans score | (1, A, 6), (2, B, 0) |
| 6 | Aucune équipe | `[]` |

Les cas 1 et 2 reprennent les critères d’acceptation d’EF-05.1 à EF-05.3 du [cahier des charges](Jeu-Scout#f-05).
