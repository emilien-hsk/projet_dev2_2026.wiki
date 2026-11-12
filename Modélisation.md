
**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Base :** [cahier des charges](Jeu-Scout). Chaque élément de cette page renvoie aux identifiants du cahier des charges (F-xx, EF-xx.y, RM-xx, D-xx, QO-xx).
- **Code :** la partie MVP du modèle (F-01 et F-02) correspond exactement au fichier `domaine.py` du [dépôt](https://github.com/emilien-hsk/projet_dev2_2026). Voir aussi la page [MVP](MVP).
- **Outil :** diagrammes au format Mermaid, rendus directement par GitHub.
- **Périmètre :** cette page modélise le domaine. Partout, les éléments réalisés dans le MVP sont distingués de ceux prévus aux itérations suivantes. L’interface (`tui.py`, puis l’interface graphique) et la persistance ne sont pas modélisées.

### Déclaration d’usage de l’IA

| Outil | Usage |
|---|---|
| Claude Opus 5.5 (Anthropic), via claude.ai | Aide à la création des diagrammes, des fiches de cas d’utilisation et des textes de justification, à partir du cahier des charges et du support de cours « Étape de conception et de modélisation ». |
| Claude Opus 5.5 (Anthropic), via Claude Code | Mise en cohérence de la page avec le code du MVP : diagrammes refaits, fiches, justifications et traçabilité mises à jour. |

---

## Sommaire

1. [Diagramme de cas d’utilisation](#1-diagramme-de-cas-dutilisation)
2. [Fiches de cas d’utilisation](#2-fiches-de-cas-dutilisation)
3. [Diagramme de classes](#3-diagramme-de-classes)
4. [Diagrammes de séquence](#4-diagrammes-de-séquence)
5. [Traçabilité](#5-traçabilité)

---

## 1. Diagramme de cas d’utilisation

```mermaid
flowchart LR
    Fennec(("Fennec<br/>chef de troupe"))

    subgraph SYS["Outil de gestion des grands jeux"]
        F01(["F-01 Préparer un grand jeu"])
        F02(["F-02 Établir la rotation des équipes"])
        F03(["F-03 Suivre le jeu en direct"])
        F04a(["F-04 Encoder un score"])
        F04b(["F-04 Corriger un score"])
        F05(["F-05 Consulter le classement"])
        F06a(["F-06 Fermer un poste"])
        F06b(["F-06 Décaler une équipe"])
        F07(["F-07 Masquer le classement"])
    end

    Fennec --- F01
    Fennec --- F02
    Fennec --- F03
    Fennec --- F04a
    Fennec --- F04b
    Fennec --- F05
    Fennec --- F06a
    Fennec --- F06b
    Fennec --- F07

    F04b -.->|"«extend»<br/>[score déjà encodé]"| F04a

    classDef mvp stroke-width:3px
    classDef optionnel stroke-dasharray: 5 5
    class F01,F02 mvp
    class F07 optionnel
```

*Légende : le rectangle représente la frontière du système. Trait épais : cas réalisés dans le MVP (F-01 et F-02). Trait normal : cas prévus aux itérations suivantes. Trait pointillé : cas optionnel (F-07, sous réserve de QO-11).*

### Justification des choix

**Un seul acteur.** Fennec est l’unique utilisateur de l’outil (section 2.2 et contrainte C-03 du cahier des charges). Les animateurs n’interagissent jamais avec le système : ils communiquent avec Fennec par talkie-walkie. Ils figurent donc parmi les parties prenantes du cahier des charges (section 1.2), et non parmi les acteurs.

**Un cas par objectif de Fennec.** Chaque cas renvoie à une fonctionnalité du cahier des charges et porte son identifiant. Deux fonctionnalités regroupent chacune deux objectifs distincts, avec des préconditions différentes, et donnent donc deux cas :
- F-04 : encoder un score (EF-04.1 à EF-04.4, EF-04.6) et corriger un score (EF-04.5) ;
- F-06 : fermer un poste (EF-06.1, EF-06.3) et décaler une équipe (EF-06.2, EF-06.4).

**La correction étend l’encodage.** Fennec peut corriger un score à tout moment (association directe). Mais la correction lui est aussi proposée quand il essaie d’encoder un score pour une épreuve qui en a déjà un (critère d’acceptation d’EF-04.4). C’est ce second chemin, conditionnel, que représente le «extend».

**Pas d’autre «include» ni «extend».** Le calcul du planning est commun à F-02 et F-06, mais ce n’est pas un objectif de Fennec : c’est un traitement interne, porté par `GrandJeu.calculer_rotation()` et `GrandJeu.recalculer_rotation()` (diagramme de classes). De même, le rafraîchissement automatique du suivi (EF-03.4) fait partie du cas F-03.

**Découpage en itérations.** Les cas réalisés dans le MVP et ceux des itérations suivantes suivent la section 3.1 du cahier des charges.

---

## 2. Fiches de cas d’utilisation

Les quatre fiches portent sur les cas les plus riches en règles ou les plus prioritaires : la rotation (cœur du projet, réalisée dans le MVP), l’encodage d’un score (action la plus fréquente pendant le jeu), le suivi en direct (besoin que Fennec juge le plus important) et la fermeture d’un poste (cas le plus complexe). Les règles sont citées par leur identifiant et ne sont pas réécrites.

### F-02 Établir la rotation des équipes — *auteur : Emilien Henskens*

| Rubrique | F-02 Établir la rotation des équipes | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Statut** | Réalisé dans le MVP, sans les postes duels. | 3.1 |
| **Précondition** | Un grand jeu est préparé avec au moins une équipe et un poste. | F-01 |
| **Scénario nominal** | 1. Fennec demande l’établissement de la rotation.<br>2. Le système vérifie que la configuration permet une rotation.<br>3. Si les équipes sont plus nombreuses que les postes, le système ajoute le poste d’attente.<br>4. Le système découpe le jeu en créneaux de 20 minutes, au plus un par position (postes et poste d’attente), sans dépasser l’heure de fin.<br>5. Le système attribue à chaque équipe, pour chaque créneau, un poste ou le poste d’attente.<br>6. Le système affiche le planning par équipe et par poste. | 1. Description de F-02<br>2. EF-02.7<br>3. RM-08<br>4. RM-06, RM-07, RM-09, EF-02.6<br>5. EF-02.1, EF-02.2, EF-02.5, EF-02.8 (RM-03, RM-08, RM-09)<br>6. EF-02.3 |
| **Alternative 2a** | Aucune équipe ou aucun poste, ou plus d’une équipe de plus que de postes : refus, avec la cause. | EF-02.7 |
| **Alternative 4a** | Aucun créneau de 20 minutes ne tient avant l’heure de fin : refus, avec la cause. | EF-02.7, RM-06 |
| **Postcondition** | Le planning est disponible : chaque équipe a un poste ou le poste d’attente à chaque créneau, aucun poste n’accueille deux équipes sur un même créneau, aucune équipe ne refait un poste ni ne passe deux fois au poste d’attente, aucun créneau ne dépasse l’heure de fin. | EF-02.1, EF-02.2, EF-02.5, EF-02.6, EF-02.8 |

**Remarques.** La rotation dure au plus un tour : avec *n* positions, elle compte au plus *n* créneaux, même s’il reste du temps avant l’heure de fin ; aller plus loin obligerait une équipe à refaire un poste (RM-09). Le poste d’attente n’accueille qu’une équipe par créneau, d’où la limite d’une équipe de plus que de postes. Les postes duels (EF-02.4) viendront à l’itération suivante ; en attendant, un duel est encodé comme poste simple. Points ouverts : QO-06 (durée des créneaux), QO-07 (un poste peut-il être refait ?), QO-13 (capacité du poste d’attente).

### F-04 Encoder un score — *auteur : Jason Nanwoung Keuzoh*

| Rubrique | F-04 Encoder un score | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Statut** | Itération suivante. | 3.1 |
| **Précondition** | La rotation est établie et le créneau de l’épreuve concernée a commencé. | F-02, EF-04.1 |
| **Scénario nominal** | 1. Le système propose les épreuves commencées qui n’ont pas encore de score.<br>2. Fennec désigne l’épreuve de l’équipe dont le score vient d’être annoncé.<br>3. Fennec indique le score.<br>4. Le système vérifie le score.<br>5. Le système enregistre le score et met le classement à jour. | 1. ENF-05<br>2. Description de F-04<br>3. EF-04.1<br>4. RM-02<br>5. EF-04.1, EF-05.3 |
| **Alternative 2a** | L’épreuve désignée est un passage au poste d’attente : aucun score ne peut être encodé. | EF-04.6 (RM-08) |
| **Alternative 4a** | Le score est inférieur à 0 : refus, avec un message rappelant la plage autorisée. | EF-04.2 (RM-02) |
| **Alternative 4b** | Le score est supérieur à 10 : refus, avec un message rappelant la plage autorisée. | EF-04.3 (RM-02) |
| **Alternative 4c** | L’épreuve a déjà un score : refus, le score enregistré est affiché et sa correction est proposée (cas « F-04 Corriger un score »). | EF-04.4, EF-04.5 (RM-10) |
| **Postcondition** | Le score figure dans le planning et le total de l’équipe est à jour dans le classement. | D-04, D-05, EF-05.1, EF-05.3 |

**Remarques.** Comme le précise EF-04.1, un score peut être encodé dès que le créneau de l’épreuve a commencé : une épreuve dure 15 minutes dans un créneau de 20, l’animateur annonce donc le score avant la fin du créneau. Point ouvert : QO-09 (notation des duels ; on suppose ici que chaque équipe reçoit son propre score).

### F-03 Suivre le jeu en direct — *auteur : William Tala Tawembe*

| Rubrique | F-03 Suivre le jeu en direct | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Statut** | Itération suivante. | 3.1 |
| **Précondition** | La rotation est établie. | F-02 |
| **Scénario nominal** | 1. Fennec ouvre le suivi du jeu.<br>2. Le système affiche, pour chaque équipe, son poste actuel et son poste suivant.<br>3. Le système distingue les épreuves jouées, en cours et à venir.<br>4. Le système affiche le classement.<br>5. À chaque changement de créneau, le système met l’affichage à jour sans action de Fennec. | 1. Description de F-03<br>2. EF-03.1, EF-03.2<br>3. EF-03.3<br>4. F-05, EF-05.2<br>5. EF-03.4 |
| **Alternative 2a** | L’équipe est au poste d’attente : le poste d’attente est affiché comme position actuelle. | EF-03.5 (RM-08) |
| **Alternative 2b** | L’équipe en est à son dernier créneau : aucun poste suivant n’est affiché. | EF-03.2, RM-07 |
| **Alternative 2c** | Le jeu n’a pas encore commencé : aucun poste actuel n’est affiché et toutes les épreuves sont à venir. | EF-03.1, EF-03.3 |
| **Postcondition** | Aucune donnée n’est modifiée : le cas est une consultation. | — |

**Remarques.** Le rafraîchissement automatique (étape 5) demande une interface capable de se mettre à jour pendant qu’elle attend une saisie, par exemple avec la librairie Textual ou avec l’interface graphique. L’interface du MVP, à base d’`input()` et de `print()`, ne le permet pas : ce choix sera revu pour F-03.

### F-06 Fermer un poste — *auteur : Théo Vanroy*

| Rubrique | F-06 Fermer un poste | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Statut** | Itération suivante. | 3.1 |
| **Précondition** | Le jeu a commencé. Le poste concerné est ouvert et n’est pas le poste d’attente. | F-02, D-02 |
| **Scénario nominal** | 1. Fennec indique le poste à fermer.<br>2. Le système marque le poste comme fermé.<br>3. Le système recalcule la rotation des créneaux non encore commencés, sans ce poste et sans modifier les épreuves déjà commencées.<br>4. Le système affiche le nouveau planning, qui respecte les mêmes règles que le planning initial. | 1. Description de F-06<br>2. EF-06.1<br>3. EF-06.3, EF-06.5, EF-06.7 (RM-05)<br>4. EF-06.6 |
| **Alternative 3a** | Aucune rotation ne respecte les règles sans ce poste : refus avec la cause ; le poste reste ouvert et le planning est inchangé. | EF-06.6, QO-16 |
| **Postcondition** | Le poste apparaît comme fermé ; aucune épreuve à venir ne lui est attribuée ; les épreuves commencées et leurs scores sont inchangés. | EF-06.1, EF-06.5, EF-06.7 |

**Remarques.** Les épreuves du créneau en cours au moment de la fermeture sont considérées comme commencées et ne sont pas modifiées : les équipes sont sur place. Cette hypothèse est soumise au client (QO-15).

---

## 3. Diagramme de classes

### 3.1. Classes du MVP

Ce diagramme correspond exactement au fichier `domaine.py` : mêmes classes, mêmes noms d’attributs et de méthodes.

```mermaid
classDiagram
    direction TB

    class GrandJeu {
        +nom : str
        +debut : datetime
        +fin : datetime
        +GrandJeu(nom, debut, fin)
        +ajouter_equipe(nom) None
        +ajouter_poste(nom) None
        +verifier_nom(nom, deja_la) str
        +calculer_rotation() None
        +a_une_rotation() bool
        +passages_de(equipe) list~Passage~
        +equipe_au_poste(poste, creneau) Equipe [0..1]
    }

    class Equipe {
        +nom : str
        +Equipe(nom)
    }

    class Poste {
        +nom : str
        +attente : bool
        +Poste(nom, attente = False)
    }

    class Creneau {
        +debut : datetime
        +fin : datetime
        +Creneau(debut)
    }

    class Passage {
        +Passage(equipe, poste, creneau)
    }

    class Exception
    class ErreurJeu {
        <<exception>>
    }

    GrandJeu "1 jeu" *--> "0..* equipes" Equipe : réunit
    GrandJeu "1 jeu" *--> "0..* postes" Poste : comporte
    GrandJeu "1 jeu" --> "0..* positions" Poste : postes et poste d’attente
    GrandJeu "1 jeu" *--> "0..* creneaux" Creneau : découpe le jeu en
    GrandJeu "1 jeu" *--> "0..* passages" Passage : contient
    Passage "0..* passages" --> "1 equipe" Equipe : concerne
    Passage "0..* passages" --> "1 poste" Poste : a lieu à
    Passage "0..* passages" --> "1 creneau" Creneau : se déroule pendant
    Exception <|-- ErreurJeu
    GrandJeu ..> ErreurJeu : lève

    note for GrandJeu "RM-07 : fin après debut<br>EF-02.7 : au plus une équipe de plus que de postes"
    note for Creneau "RM-06 : fin = debut + DUREE_CRENEAU<br>(20 minutes, constante du module domaine)"
    note for Poste "RM-08 : attente vaut True uniquement pour le poste<br>Attente (QG), créé par calculer_rotation()"
```

*Les types des paramètres sont omis quand ils se déduisent de leur nom : `equipe` est une `Equipe`, `poste` un `Poste`, `creneau` un `Creneau`, `nom` une chaîne (`str`), `debut`, `fin`, `maintenant` et `instant` des `datetime`, `valeur` un entier, `deja_la` une liste d’équipes ou de postes. Les listes `positions`, `creneaux` et `passages` sont vides tant que `calculer_rotation()` n’a pas abouti ; chaque calcul réussi les remplace entièrement. Un `Creneau` s’affiche sous la forme « 14h00-14h20 ».*

### 3.2. Ajouts prévus (itérations suivantes)

Ce diagramme ne montre que ce qui s’ajoutera aux classes du MVP. Les éléments de la section 3.1 restent valables : les nouvelles fonctionnalités s’ajoutent sans modifier ce qui existe.

```mermaid
classDiagram
    direction TB

    class GrandJeu {
        +GrandJeu(nom, debut, fin = 17h30)
        +ajouter_poste(nom, duel = False) None
        +creneau_a(maintenant) Creneau [0..1]
        +passage_de(equipe, creneau) Passage
        +passage_actuel(equipe, maintenant) Passage [0..1]
        +passage_suivant(equipe, maintenant) Passage [0..1]
        +passages_a_noter(maintenant) list~Passage~
        +encoder_score(equipe, creneau, valeur, maintenant) None
        +corriger_score(equipe, creneau, valeur) None
        +classement() list~LigneClassement~
        +fermer_poste(poste, maintenant) None
        +recalculer_rotation(maintenant) None
    }

    class Poste {
        +duel : bool
        +ouvert : bool
        +Poste(nom, attente = False, duel = False)
        +fermer() None
        +rouvrir() None
    }

    class Creneau {
        +contient(instant) bool
        +a_commence(instant) bool
    }

    class Passage {
        +score : int [0..1]
        +SCORE_MIN : int = 0$
        +SCORE_MAX : int = 10$
        +peut_recevoir_score(maintenant) bool
        +encoder_score(valeur) None
        +corriger_score(valeur) None
        +etat(maintenant) EtatPassage
    }

    class EtatPassage {
        <<enumeration>>
        A_VENIR
        EN_COURS
        JOUE
    }

    class Classement {
        +Classement(equipes, passages)
        +lignes() list~LigneClassement~
        -departager(a, b) int
    }

    class LigneClassement {
        +rang : int
        +total : int
    }

    class Equipe

    GrandJeu ..> Classement : «create» calcule
    Classement "1 classement" *--> "0..* lignes" LigneClassement : se compose de
    LigneClassement "0..* lignes" --> "1 equipe" Equipe : classe
    Passage ..> EtatPassage : renvoie

    note for Poste "RM-03 : poste simple = au plus 1 équipe par créneau,<br>duel = exactement 0 ou 2 équipes"
    note for Passage "RM-02 : score entre SCORE_MIN et SCORE_MAX<br>EF-04.4 : au plus un score<br>RM-08 : aucun score au poste d’attente"
    note for Classement "RM-04 : tri par total décroissant<br>QO-02 : règle de départage à définir"
```

| Ajout | Fonctionnalité | Exigences |
|---|---|---|
| Heure de fin par défaut dans `GrandJeu(…)` | F-01 | EF-01.8 |
| `ajouter_poste(nom, duel)`, `Poste.duel` | F-01, F-02 | EF-01.7, EF-02.4 |
| `creneau_a`, `passage_actuel`, `passage_suivant`, `Creneau.contient`, `Passage.etat`, `EtatPassage` | F-03 | EF-03.1 à EF-03.5 |
| `passages_a_noter`, `passage_de`, `encoder_score`, `corriger_score`, `Passage.score`, `peut_recevoir_score`, `Creneau.a_commence` | F-04 | EF-04.1 à EF-04.6 |
| `classement`, `Classement`, `LigneClassement` | F-05 | EF-05.1 à EF-05.3 |
| `fermer_poste`, `recalculer_rotation`, `Poste.ouvert`, `fermer`, `rouvrir` | F-06 | EF-06.1, EF-06.3, EF-06.5 à EF-06.7 |

### 3.3. Justification des choix

**Démarche.** Le modèle a d’abord été construit à partir de la section « Données » du cahier des charges (classes, attributs, relations), puis complété par les méthodes nécessaires aux diagrammes de séquence de la [section 4](#4-diagrammes-de-séquence). Il a ensuite été aligné sur le code du MVP : la section 3.1 décrit exactement `domaine.py`, la section 3.2 ce qui s’y ajoutera. Chaque méthode apparaît dans au moins un diagramme de séquence.

**Correspondance avec le cahier des charges.**

| Classe | Origine dans le CdC | Attributs et leur origine |
|---|---|---|
| `GrandJeu` | D-06 | `nom`, `debut`, `fin` : D-06, RM-07 |
| `Equipe` | D-01 | `nom` : D-01 |
| `Poste` | D-02 | `nom` : D-02 ; `attente` : RM-08 ; `duel` : RM-03 ; `ouvert` : D-02 |
| `Creneau` | RM-06, RM-07, glossaire | `debut`, `fin` : RM-06, RM-07 ; durée fixée par la constante `DUREE_CRENEAU` (RM-06) |
| `Passage` | D-03 | liens vers l’équipe, le poste et le créneau : D-03 ; `score` : D-04 ; `SCORE_MIN`, `SCORE_MAX` : RM-02 |
| `Classement`, `LigneClassement` | D-05 | `rang`, `total` : D-05, RM-04 |
| `ErreurJeu` | EF-01.1, EF-01.2, EF-02.7, EF-04.2 à EF-04.6 | message destiné à Fennec |

**Le planning n’est pas une classe.** Le planning (D-03) est l’ensemble des créneaux et des passages d’un jeu. `GrandJeu` les conserve directement (`creneaux`, `passages`, `positions`) et répond aux questions qui les concernent (`passages_de`, `equipe_au_poste`, puis `passage_actuel`…). Tant qu’un jeu n’a qu’un seul planning, une classe séparée n’apporterait rien.

**La rotation est calculée par `GrandJeu`.** L’algorithme du MVP, une rotation en décalage (voir la page [MVP](MVP#rotation)), tient en quelques lignes et n’utilise que les données du jeu : il est donc porté par `calculer_rotation()`. Il garantit les règles par construction (RM-03, RM-08, RM-09), sans vérification après coup. Il ne suffira pas pour les postes duels ni pour le recalcul après un imprévu (`recalculer_rotation`, F-06). Le nouvel algorithme reste à concevoir ; s’il devient complexe, il pourra être isolé dans une classe dédiée pour être testé seul.

**Le score est un attribut de `Passage`, et non une classe.** Un score (D-04) n’existe jamais sans le passage auquel il se rapporte, et un passage a au plus un score (EF-04.4). Sa multiplicité `[0..1]` traduit le fait qu’une épreuve n’a pas encore de score tant que l’animateur ne l’a pas annoncé. Ses règles (RM-02, EF-04.4, RM-08) sont portées par les méthodes `encoder_score`, `corriger_score` et `peut_recevoir_score` de `Passage`.

**Un duel est représenté par deux passages.** Un duel correspond à deux objets `Passage` au même poste sur le même créneau (D-03). Chaque équipe garde ainsi son propre score, et les méthodes par équipe (`passages_de`, `passage_actuel`, `passage_suivant`) fonctionnent sans cas particulier. Ce choix suppose que chaque équipe d’un duel reçoit un score (QO-09).

**Des booléens plutôt qu’une hiérarchie de postes.** Les postes simple, duel et d’attente ne diffèrent que par leur capacité (RM-03, RM-08) et par le fait de rapporter des points ou non. Le MVP utilise un booléen `attente`, et les duels ajouteront un booléen `duel` : trois sous-classes ajouteraient de la complexité sans comportement réellement différent. Le poste d’attente étant créé par le système et jamais par Fennec, il ne peut pas être un duel.

**Types de relations.**
- **Compositions :** les équipes, les postes, les créneaux et les passages n’existent que dans le cadre d’un grand jeu ; un calcul de rotation réussi remplace entièrement les créneaux et les passages. Les lignes du classement n’existent que dans le classement calculé.
- **Associations :** `positions` désigne les postes du jeu et, si nécessaire, le poste d’attente créé par `calculer_rotation()`. Un passage désigne une équipe, un poste et un créneau qui existent indépendamment de lui ; une ligne de classement désigne une équipe.
- **Dépendances :** `GrandJeu` lève des `ErreurJeu`. Il créera un `Classement` à la demande, sans le stocker : le classement est toujours recalculé à partir des scores, il ne peut donc jamais être désynchronisé après une correction (EF-05.3), et son calcul est négligeable (au plus 12 équipes et environ 120 passages, ENF-02).
- **Pas d’agrégation :** aucun lien « tout / partie » du modèle ne concerne des parties indépendantes du tout.

**Navigabilité.** Toutes les relations sont navigables dans un seul sens, indiqué par la flèche : la classe d’où part la flèche porte l’attribut correspondant, nommé par le rôle (par exemple `GrandJeu.equipes`, `Passage.equipe`). Aucun lien retour n’est nécessaire : une équipe ne connaît pas ses passages, `GrandJeu.passages_de(equipe)` les retrouve. Cela évite d’avoir à maintenir deux côtés cohérents.

**Visibilité.** Les attributs sont publics, comme dans le code du MVP : c’est la convention la plus simple en Python pour un projet de cette taille. Par convention, ils ne sont modifiés que par les méthodes qui vérifient les règles (`ajouter_equipe`, `calculer_rotation`, puis `encoder_score`…), jamais directement par l’interface. Les constantes de classe (`SCORE_MIN`, `SCORE_MAX`) sont statiques (soulignées).

**Les erreurs sont des exceptions.** Conformément au cours, les classes du domaine ne font ni `print` ni `input` : elles retournent des valeurs ou lèvent une exception. Une seule exception, `ErreurJeu`, suffit : son message, rédigé pour Fennec, donne la cause du refus, et l’interface se contente de l’afficher. Chaque alternative de refus des fiches correspond à une `ErreurJeu`. Pour EF-04.4, l’interface lit le score existant avec `passage_de(equipe, creneau).score`, l’affiche et propose la correction.

**L’heure courante est un paramètre (`maintenant`).** Aucune classe du domaine ne lit l’horloge du système. Les comportements qui dépendent de l’heure (état d’un passage, possibilité d’encoder un score, créneaux déjà commencés lors d’un recalcul) peuvent ainsi être testés pour n’importe quelle heure du jeu, de façon reproductible.

**Ce qui n’est pas modélisé.**
- L’interface (TUI puis GUI) et la persistance (ENF-04).
- Le décalage d’une équipe (EF-06.2, EF-06.4), en attente de QO-05.
- Le masquage du classement (F-07), en attente de QO-11.
- L’algorithme de rotation avec postes duels et recalcul après imprévu (voir ci-dessus).

---

## 4. Diagrammes de séquence

L’interface utilisateur n’est pas représentée : les messages partant de Fennec sont ceux que l’interface (`tui.py` dans le MVP) envoie au domaine. Les exigences réalisées par chaque message important sont indiquées entre crochets. SD-F01 et SD-F02 décrivent le code du MVP ; SD-F03, SD-F04 et SD-F06 décrivent les itérations suivantes.

### SD-F01 Préparer un grand jeu — *complément de groupe*

*Réalisé dans le MVP.*

```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant e as e : Equipe
    participant po as po : Poste

    F->>jeu: «create» GrandJeu(nom, debut, fin) [EF-01.3, EF-01.4]
    alt fin pas après debut
        jeu-->>F: ErreurJeu [RM-07]
    end
    loop pour chaque équipe
        F->>+jeu: ajouter_equipe(nom) [EF-01.1, EF-01.5]
        jeu->>jeu: verifier_nom(nom, equipes)
        alt nom vide ou déjà utilisé
            jeu-->>F: ErreurJeu
        else nom libre
            jeu->>e: «create» Equipe(nom)
            jeu-->>F: ok
        end
        deactivate jeu
    end
    loop pour chaque poste
        F->>+jeu: ajouter_poste(nom) [EF-01.2, EF-01.6]
        jeu->>jeu: verifier_nom(nom, postes)
        alt nom vide ou déjà utilisé
            jeu-->>F: ErreurJeu
        else nom libre
            jeu->>po: «create» Poste(nom)
            jeu-->>F: ok
        end
        deactivate jeu
    end
```

**Explication.** La création du jeu échoue si l’heure de fin n’est pas après l’heure de début (RM-07) ; l’interface redemande alors les deux heures. Pour chaque équipe et chaque poste, `verifier_nom` retire les espaces autour du nom, puis refuse un nom vide ou déjà utilisé, sans tenir compte des majuscules (EF-01.1, EF-01.2). L’interface affiche le message de l’`ErreurJeu` et continue la saisie. Aux itérations suivantes, `ajouter_poste` recevra aussi le type de poste (EF-01.7) et l’heure de fin sera proposée par défaut à 17h30 (EF-01.8).

### SD-F02 Établir la rotation des équipes — *auteur : Emilien Henskens*

*Réalisé dans le MVP.*

```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant att as att : Poste
    participant c as c : Creneau
    participant p as p : Passage

    F->>+jeu: calculer_rotation() [EF-02.1]
    alt aucune équipe, aucun poste, ou plus d’une équipe de plus que de postes
        jeu-->>F: ErreurJeu(cause) [EF-02.7]
    else configuration possible
        opt plus d’équipes que de postes
            jeu->>att: «create» Poste(« Attente (QG) », attente=True) [RM-08]
        end
        loop au plus n créneaux, sans dépasser l’heure de fin
            jeu->>c: «create» Creneau(debut) [RM-06, RM-07, EF-02.6]
        end
        alt aucun créneau ne tient avant l’heure de fin
            jeu-->>F: ErreurJeu(jeu trop court) [EF-02.7]
        else au moins un créneau
            loop pour chaque créneau t
                loop pour chaque équipe i
                    jeu->>p: «create» Passage(équipe i, positions[(i + t) mod n], créneau t) [EF-02.2, EF-02.5, EF-02.8]
                end
            end
            jeu-->>F: rotation prête
        end
    end
    deactivate jeu
    F->>+jeu: a_une_rotation()
    jeu-->>-F: True
    F->>+jeu: passages_de(equipe) [EF-02.3]
    jeu-->>-F: passages de l’équipe, dans l’ordre des créneaux
    F->>+jeu: equipe_au_poste(poste, creneau) [EF-02.3]
    jeu-->>-F: équipe, ou None si le poste est libre
```

**Explication.** Le contrôle de la configuration a lieu avant tout calcul, pour donner à Fennec une cause compréhensible (EF-02.7). *n* désigne le nombre de positions : les postes, plus le poste d’attente s’il a été ajouté. Au créneau *t*, l’équipe *i* va à la position (*i* + *t*) mod *n*. Deux équipes ne sont donc jamais à la même position sur un même créneau (EF-02.2), et une équipe n’occupe jamais deux fois la même position (EF-02.8), poste d’attente compris (EF-02.5) : ces règles sont garanties par construction. Les positions, créneaux et passages ne sont enregistrés dans le jeu que si le calcul aboutit. L’interface vérifie ensuite qu’une rotation existe avant d’afficher le planning par équipe (`passages_de`) ou par poste (`equipe_au_poste`).

### SD-F03 Suivre le jeu en direct — *auteur : William Tala Tawembe*

*Itération suivante.*

```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant c as c : Creneau
    participant p as p : Passage

    loop toutes les 30 secondes, sans action de Fennec [EF-03.4]
        F->>+jeu: creneau_a(maintenant)
        loop pour chaque créneau
            jeu->>c: contient(maintenant)
            c-->>jeu: bool
        end
        jeu-->>-F: créneau en cours, ou aucun avant le début du jeu
        loop pour chaque équipe
            F->>+jeu: passage_actuel(equipe, maintenant) [EF-03.1, EF-03.5]
            jeu-->>-F: passage actuel, ou aucun
            F->>+jeu: passage_suivant(equipe, maintenant) [EF-03.2]
            jeu-->>-F: passage suivant, ou aucun au dernier créneau
        end
        loop pour chaque passage
            F->>+p: etat(maintenant) [EF-03.3]
            p->>c: a_commence(maintenant)
            c-->>p: bool
            p->>c: contient(maintenant)
            c-->>p: bool
            p-->>-F: JOUE, EN_COURS ou A_VENIR
        end
        F->>+jeu: classement() [F-05, EF-05.2]
        jeu-->>-F: lignes du classement
    end
```

**Explication.** La boucle externe réalise EF-03.4 : la mise à jour est déclenchée à intervalle régulier par l’interface, sans action de Fennec. Un intervalle de 30 secondes suffit, puisque l’affichage ne change qu’à chaque créneau de 20 minutes ou à chaque score encodé. Toute la logique temporelle est dans le domaine : le `Creneau` sait s’il contient un instant donné ou s’il a commencé, et le `Passage` en déduit son propre état. Les alternatives de la fiche apparaissent dans les valeurs de retour : « aucun » passage actuel avant le début du jeu (2c), aucun passage suivant au dernier créneau (2b), et le poste d’attente renvoyé comme passage actuel quand l’équipe s’y trouve (2a). Ce cas ne modifie aucune donnée.

### SD-F04 Encoder un score — *auteur : Jason Nanwoung Keuzoh*

*Itération suivante.*

```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant p as p : Passage
    participant c as c : Creneau
    participant cl as cl : Classement

    F->>+jeu: passages_a_noter(maintenant) [ENF-05]
    loop pour chaque passage
        jeu->>p: peut_recevoir_score(maintenant)
        p-->>jeu: bool
    end
    jeu-->>-F: épreuves commencées sans score
    F->>+jeu: encoder_score(equipe, creneau, valeur, maintenant) [EF-04.1]
    jeu->>jeu: passage_de(equipe, creneau)
    jeu->>+p: peut_recevoir_score(maintenant)
    p->>c: a_commence(maintenant) [EF-04.1]
    c-->>p: bool
    p-->>-jeu: bool
    alt poste d’attente ou créneau non commencé
        jeu-->>F: ErreurJeu [EF-04.6]
    else épreuve pouvant recevoir un score
        jeu->>+p: encoder_score(valeur)
        alt valeur inférieure à 0 ou supérieure à 10
            p-->>jeu: ErreurJeu(plage autorisée)
            jeu-->>F: refus + plage autorisée [EF-04.2, EF-04.3]
        else score déjà encodé
            p-->>jeu: ErreurJeu(score existant)
            jeu-->>F: refus + score existant, correction proposée [EF-04.4]
            opt Fennec confirme la correction
                F->>jeu: corriger_score(equipe, creneau, valeur) [EF-04.5]
                jeu->>p: corriger_score(valeur) [RM-10]
                p-->>jeu: ok
                jeu-->>F: score corrigé
            end
        else score valide
            p-->>jeu: ok
            jeu-->>F: score enregistré
            F->>jeu: classement() [EF-05.3]
            jeu->>cl: «create» Classement(equipes, passages) [EF-05.1]
            opt égalité de total entre deux équipes
                cl->>cl: departager(a, b) [RM-04, QO-02]
            end
            jeu->>cl: lignes()
            cl-->>jeu: lignes triées [EF-05.2]
            jeu-->>F: classement à jour
        end
        deactivate p
    end
    deactivate jeu
```

**Explication.** La première partie du scénario sert l’ergonomie (ENF-05) : le système propose directement les épreuves à noter, ce qui évite à Fennec de chercher l’équipe et le créneau. Chaque contrôle est fait par l’objet qui détient l’information : le `Passage` sait si son poste est le poste d’attente, le `Creneau` sait s’il a commencé, et le `Passage` vérifie lui-même la plage du score et l’absence de score existant, puisque ce sont ses propres règles (RM-02, EF-04.4). Les refus prennent la forme d’une `ErreurJeu` dont le message est affiché à Fennec ; ils correspondent aux alternatives 2a, 4a-4b et 4c de la fiche. Dès que le score est enregistré, l’interface redemande le classement, qui est recalculé à partir des scores : EF-05.3 est réalisée sans action supplémentaire de Fennec. La règle de départage (`departager`) n’intervient qu’en cas d’égalité et reste à définir (QO-02).

### SD-F06 Fermer un poste — *auteur : Théo Vanroy*

*Itération suivante.*

```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant po as po : Poste
    participant c as c : Creneau
    participant p as p : Passage

    F->>+jeu: fermer_poste(po, maintenant)
    jeu->>po: fermer() [EF-06.1]
    jeu->>jeu: recalculer_rotation(maintenant) [EF-06.3, EF-06.7]
    loop pour chaque créneau
        jeu->>c: a_commence(maintenant)
        c-->>jeu: bool
    end
    Note over jeu: passages des créneaux commencés conservés tels quels, avec leurs scores [RM-05, EF-06.5]
    alt aucune rotation possible sans ce poste
        jeu->>po: rouvrir()
        jeu-->>F: ErreurJeu(cause), planning inchangé
    else rotation possible
        loop pour chaque créneau non commencé et chaque équipe
            jeu->>p: «create» Passage(equipe, poste ouvert ou attente, creneau) [EF-06.6]
        end
        jeu-->>F: nouveau planning
    end
    deactivate jeu
```

**Explication.** `recalculer_rotation` conserve tels quels, avec leurs scores, les passages des créneaux déjà commencés, ce qui garantit RM-05 et EF-06.5. Seuls les créneaux à venir sont réattribués, sans le poste fermé (EF-06.7) et avec les mêmes règles que la rotation initiale (EF-06.6). Le poste est fermé avant le calcul pour que celui-ci l’écarte ; il est rouvert si le calcul échoue, pour que le jeu reste cohérent : pas de poste fermé sans planning qui en tienne compte (alternative 3a de la fiche, QO-16). Comme pour `calculer_rotation()`, l’ancien planning n’est remplacé que si le calcul aboutit. L’algorithme de ce recalcul reste à concevoir : la rotation en décalage du MVP ne permet pas d’écarter un poste en cours de jeu.

---

## 5. Traçabilité

| Cas d’utilisation | Statut | Exigences principales | Méthodes | Fiche et séquence |
|---|---|---|---|---|
| F-01 Préparer un grand jeu | MVP, sauf EF-01.7 et EF-01.8 | EF-01.1 à EF-01.8 | `GrandJeu()`, `ajouter_equipe`, `ajouter_poste`, `verifier_nom` | Séquence de groupe |
| F-02 Établir la rotation | MVP, sans les postes duels | EF-02.1 à EF-02.8 | `GrandJeu.calculer_rotation`, `a_une_rotation`, `passages_de`, `equipe_au_poste`, `Poste()`, `Creneau()`, `Passage()` | Emilien Henskens |
| F-03 Suivre le jeu en direct | Itération suivante | EF-03.1 à EF-03.5 | `GrandJeu.creneau_a`, `passage_actuel`, `passage_suivant`, `Passage.etat`, `Creneau.contient`, `a_commence` | William Tala Tawembe |
| F-04 Encoder un score | Itération suivante | EF-04.1 à EF-04.4, EF-04.6 | `GrandJeu.passages_a_noter`, `passage_de`, `encoder_score`, `Passage.peut_recevoir_score`, `encoder_score` | Jason Nanwoung Keuzoh |
| F-04 Corriger un score | Itération suivante | EF-04.5 | `GrandJeu.corriger_score`, `Passage.corriger_score` | Dans la séquence de F-04 (fragment `opt`) |
| F-05 Consulter le classement | Itération suivante | EF-05.1 à EF-05.3 | `GrandJeu.classement`, `Classement`, `Classement.lignes`, `departager` | Dans les séquences de F-03 et F-04 |
| F-06 Fermer un poste | Itération suivante | EF-06.1, EF-06.3, EF-06.5 à EF-06.7 | `GrandJeu.fermer_poste`, `recalculer_rotation`, `Poste.fermer`, `rouvrir`, `Creneau.a_commence` | Théo Vanroy |
| F-06 Décaler une équipe | Itération suivante | EF-06.2, EF-06.4 | à modéliser (QO-05) | — |
| F-07 Masquer le classement | Optionnelle | EF-07.1, EF-07.2 | à modéliser si confirmé (QO-11) | — |
