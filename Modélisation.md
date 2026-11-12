
**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**
 
- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Base :** [cahier des charges](Jeu-Scout), version 0.2. Chaque élément de cette page renvoie aux identifiants du cahier des charges (F-xx, EF-xx.y, RM-xx, D-xx).
- **Outil :** diagrammes au format Mermaid, rendus directement par GitHub.
- **Périmètre :** conformément au cours, cette première itération de conception ne modélise que le domaine. L’interface utilisateur et la persistance seront modélisées lors d’une seconde itération.
- **MVP :** depuis la version 0.3 du cahier des charges, le MVP est limité à F-01 et F-02. Il implémente une version simplifiée de ce modèle ; voir la page [MVP](MVP#ecarts).
### Déclaration d’usage de l’IA
 
| Outil | Usage |
|---|---|
| Claude Opus 5.5 (Anthropic), via claude.ai | Aide à la création des diagrammes, des fiches de cas d’utilisation et des textes de justification, à partir du cahier des charges v0.2 et du support de cours « Étape de conception et de modélisation ». |
| Claude Opus 5.5 (Anthropic), via Claude Code | Mise à jour après la réalisation du MVP : renvoi vers les écarts entre le modèle et le code, choix de l’interface du MVP, correction du lien vers le cahier des charges. |
 
---
 
## Sommaire
 
1. [Diagramme de cas d’utilisation](#1-diagramme-de-cas-dutilisation)
2. [Fiches de cas d’utilisation](#2-fiches-de-cas-dutilisation)
3. [Diagramme de classes](#3-diagramme-de-classes)
4. [Diagrammes de séquence](#4-diagrammes-de-séquence)
5. [Traçabilité](#5-traçabilité)
6. [Impacts sur le cahier des charges](#6-impacts-sur-le-cahier-des-charges)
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
 
    classDef iteration2 stroke-width:3px
    classDef optionnel stroke-dasharray: 5 5
    class F06a,F06b iteration2
    class F07 optionnel
```
 
*Légende : le rectangle représente la frontière du système. Trait épais : cas prévus à l’itération 2 (hors MVP). Trait pointillé : cas optionnel (F-07, sous réserve de QO-11).*
 
### Justification des choix
 
**Un seul acteur.** Fennec est l’unique utilisateur de l’outil (section 2.2 et contrainte C-03 du cahier des charges). Les animateurs, bien que listés comme « acteurs externes » dans le cahier des charges, n’apparaissent pas ici : ils n’interagissent jamais avec le système, ils communiquent avec Fennec par talkie-walkie (section 2.3). Un acteur sans cas d’utilisation n’aurait pas sa place sur le diagramme. Cet écart est signalé en [section 6](#6-impacts-sur-le-cahier-des-charges).
 
**Un cas par objectif de Fennec.** Chaque cas renvoie à une fonctionnalité du cahier des charges et porte son identifiant. Deux fonctionnalités regroupent chacune deux objectifs distincts, avec des préconditions différentes, et donnent donc deux cas :
- F-04 : encoder un score (EF-04.1 à EF-04.4, EF-04.6) et corriger un score (EF-04.5) ;
- F-06 : fermer un poste (EF-06.1, EF-06.3) et décaler une équipe (EF-06.2, EF-06.4).
**La correction étend l’encodage.** Fennec peut corriger un score à tout moment (association directe). Mais la correction lui est aussi proposée quand il essaie d’encoder un score pour une épreuve qui en a déjà un (critère d’acceptation d’EF-04.4). C’est ce second chemin, conditionnel, que représente le «extend».
 
**Pas d’autre «include» ni «extend».** Le recalcul du planning est commun à F-02 et F-06, mais ce n’est pas un objectif de Fennec : c’est un traitement interne, qui apparaît dans le diagramme de classes (`GenerateurPlanning`) et non ici. De même, le rafraîchissement automatique du suivi (EF-03.4) fait partie du cas F-03.
 
---
 
## 2. Fiches de cas d’utilisation
 
Les quatre fiches portent sur les cas les plus riches en règles ou les plus prioritaires : la rotation (cœur du projet), l’encodage d’un score (action la plus fréquente pendant le jeu), le suivi en direct (besoin que Fennec juge le plus important) et la fermeture d’un poste (cas le plus complexe). Les règles sont citées par leur identifiant et ne sont pas réécrites.
 
### F-02 Établir la rotation des équipes — *auteur : Emilien Henskens*
 
| Rubrique | F-02 Établir la rotation des équipes | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Précondition** | Un grand jeu est préparé avec au moins une équipe et un poste ouvert. Le jeu n’a pas commencé. | F-01 |
| **Scénario nominal** | 1. Fennec demande l’établissement de la rotation.<br>2. Le système découpe la durée du jeu en créneaux.<br>3. Le système vérifie que la configuration permet une rotation.<br>4. Le système attribue à chaque équipe, pour chaque créneau, un poste ou le poste d’attente.<br>5. Le système affiche le planning complet. | 1. Description de F-02<br>2. RM-06, RM-07, EF-02.6<br>3. EF-02.7<br>4. EF-02.1, EF-02.2, EF-02.4, EF-02.5, EF-02.8 (RM-03, RM-08, RM-09)<br>5. EF-02.3 |
| **Alternative 3a** | Aucune rotation ne respecte les règles avec cette configuration : refus, avec la cause et des pistes (ajouter un poste ou un duel, raccourcir le jeu). | EF-02.7 |
| **Postcondition** | Le planning est disponible : chaque équipe a un poste ou le poste d’attente à chaque créneau, aucun poste ne dépasse sa capacité, aucun créneau ne dépasse l’heure de fin. | EF-02.1, EF-02.2, EF-02.4 à EF-02.6, EF-02.8 |
 
**Remarques.** Dans le MVP, un duel est traité comme un poste simple (section 3.1 du cahier des charges). Points ouverts : QO-06 (durée des créneaux), QO-07 (un poste peut-il être refait ?), QO-13 (capacité du poste d’attente).
 
### F-04 Encoder un score — *auteur : Jason Nanwoung Keuzoh*
 
| Rubrique | F-04 Encoder un score | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Précondition** | La rotation est établie et le créneau de l’épreuve concernée a commencé. | F-02, EF-04.1 |
| **Scénario nominal** | 1. Le système propose les épreuves commencées qui n’ont pas encore de score.<br>2. Fennec désigne l’épreuve de l’équipe dont le score vient d’être annoncé.<br>3. Fennec indique le score.<br>4. Le système vérifie le score.<br>5. Le système enregistre le score et met le classement à jour. | 1. ENF-05<br>2. Description de F-04<br>3. EF-04.1<br>4. RM-02<br>5. EF-04.1, EF-05.3 |
| **Alternative 2a** | L’épreuve désignée est un passage au poste d’attente : aucun score ne peut être encodé. | EF-04.6 (RM-08) |
| **Alternative 4a** | Le score est inférieur à 0 : refus, avec un message rappelant la plage autorisée. | EF-04.2 (RM-02) |
| **Alternative 4b** | Le score est supérieur à 10 : refus, avec un message rappelant la plage autorisée. | EF-04.3 (RM-02) |
| **Alternative 4c** | L’épreuve a déjà un score : refus, le score enregistré est affiché et sa correction est proposée (cas « F-04 Corriger un score »). | EF-04.4, EF-04.5 (RM-10) |
| **Postcondition** | Le score figure dans le planning et le total de l’équipe est à jour dans le classement. | D-04, D-05, EF-05.1, EF-05.3 |
 
**Remarques.** La précondition « le créneau a commencé » précise la formulation « épreuve jouée » d’EF-04.1 : une épreuve dure 15 minutes dans un créneau de 20, l’animateur annonce donc le score avant la fin du créneau (voir [section 6](#6-impacts-sur-le-cahier-des-charges)). Point ouvert : QO-09 (notation des duels ; on suppose ici que chaque équipe reçoit son propre score).
 
### F-03 Suivre le jeu en direct — *auteur : William Tala Tawembe*
 
| Rubrique | F-03 Suivre le jeu en direct | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Précondition** | La rotation est établie. | F-02 |
| **Scénario nominal** | 1. Fennec ouvre le suivi du jeu.<br>2. Le système affiche, pour chaque équipe, son poste actuel et son poste suivant.<br>3. Le système distingue les épreuves jouées, en cours et à venir.<br>4. Le système affiche le classement.<br>5. À chaque changement de créneau, le système met l’affichage à jour sans action de Fennec. | 1. Description de F-03<br>2. EF-03.1, EF-03.2<br>3. EF-03.3<br>4. F-05, EF-05.2<br>5. EF-03.4 |
| **Alternative 2a** | L’équipe est au poste d’attente : le poste d’attente est affiché comme position actuelle. | EF-03.5 (RM-08) |
| **Alternative 2b** | L’équipe en est à son dernier créneau : aucun poste suivant n’est affiché. | EF-03.2, RM-07 |
| **Alternative 2c** | Le jeu n’a pas encore commencé : aucun poste actuel n’est affiché et toutes les épreuves sont à venir. | EF-03.1, EF-03.3 |
| **Postcondition** | Aucune donnée n’est modifiée : le cas est une consultation. | — |
 
**Remarques.** Le rafraîchissement automatique (étape 5) a une conséquence sur le choix technique de l’interface en terminal, discutée en [section 6](#6-impacts-sur-le-cahier-des-charges).
 
### F-06 Fermer un poste — *auteur : Théo Vanroy*
 
| Rubrique | F-06 Fermer un poste | CdC |
|---|---|---|
| **Acteur** | Fennec | 2.2, C-03 |
| **Précondition** | Le jeu a commencé. Le poste concerné est ouvert et n’est pas le poste d’attente. | F-02, D-02 |
| **Scénario nominal** | 1. Fennec indique le poste à fermer.<br>2. Le système marque le poste comme fermé.<br>3. Le système recalcule la rotation des créneaux non encore commencés, sans ce poste et sans modifier les épreuves déjà jouées.<br>4. Le système vérifie le nouveau planning et l’affiche. | 1. Description de F-06<br>2. EF-06.1<br>3. EF-06.3, EF-06.5, EF-06.7 (RM-05)<br>4. EF-06.6 |
| **Alternative 3a** | Aucune rotation ne respecte les règles sans ce poste : refus avec la cause ; le poste reste ouvert et le planning est inchangé. | EF-06.6, par analogie avec EF-02.7 (comportement proposé par l’équipe, à valider avec le client) |
| **Postcondition** | Le poste apparaît comme fermé ; aucune épreuve à venir ne lui est attribuée ; les épreuves jouées et leurs scores sont inchangés. | EF-06.1, EF-06.5, EF-06.7 |
 
**Remarques.** Les épreuves du créneau en cours au moment de la fermeture sont considérées comme commencées et ne sont pas modifiées : les équipes sont sur place. Ce point est soumis au client (voir [section 6](#6-impacts-sur-le-cahier-des-charges)). Ce cas relève de l’itération 2.
 
---
 
## 3. Diagramme de classes
 
### 3.1. Classes du domaine
 
```mermaid
classDiagram
    direction TB
 
    class GrandJeu {
        -nom : str
        -heure_debut : datetime
        -heure_fin : datetime
        +DUREE_CRENEAU : timedelta = 20 min$
        +GrandJeu(nom : str, heure_debut : datetime, heure_fin : datetime)
        +ajouter_equipe(nom : str) Equipe
        +ajouter_poste(nom : str, type_poste : TypePoste) Poste
        +creneaux() list~Creneau~
        +etablir_planning(generateur : GenerateurPlanning) Planning
        +passages_a_noter(maintenant : datetime) list~Passage~
        +encoder_score(equipe : Equipe, creneau : Creneau, valeur : int, maintenant : datetime) None
        +corriger_score(equipe : Equipe, creneau : Creneau, valeur : int) None
        +classement() list~LigneClassement~
        +fermer_poste(poste : Poste, maintenant : datetime, generateur : GenerateurPlanning) Planning
    }
 
    class Equipe {
        -nom : str
        +Equipe(nom : str)
    }
 
    class Poste {
        -nom : str
        -type_poste : TypePoste
        -ouvert : bool
        +Poste(nom : str, type_poste : TypePoste)
        +accepte(nb_equipes : int) bool
        +est_attente() bool
        +fermer() None
        +rouvrir() None
    }
 
    class TypePoste {
        <<enumeration>>
        SIMPLE
        DUEL
        ATTENTE
    }
 
    class Creneau {
        -index : int
        -debut : datetime
        -fin : datetime
        +contient(instant : datetime) bool
        +a_commence(instant : datetime) bool
    }
 
    class Passage {
        -score : int [0..1]
        +SCORE_MIN : int = 0$
        +SCORE_MAX : int = 10$
        +Passage(equipe : Equipe, poste : Poste, creneau : Creneau)
        +peut_recevoir_score(maintenant : datetime) bool
        +encoder_score(valeur : int) None
        +corriger_score(valeur : int) None
        +etat(maintenant : datetime) EtatPassage
    }
 
    class EtatPassage {
        <<enumeration>>
        A_VENIR
        EN_COURS
        JOUE
    }
 
    class Planning {
        +Planning(creneaux : list~Creneau~, passages : list~Passage~)
        +creneau_a(instant : datetime) Creneau [0..1]
        +passage_de(equipe : Equipe, creneau : Creneau) Passage
        +passage_actuel(equipe : Equipe, maintenant : datetime) Passage [0..1]
        +passage_suivant(equipe : Equipe, maintenant : datetime) Passage [0..1]
        +passages_sans_score(maintenant : datetime) list~Passage~
        +passages_figes(maintenant : datetime) list~Passage~
        +verifier_regles() list~str~
    }
 
    class GenerateurPlanning {
        +generer(equipes : list~Equipe~, postes : list~Poste~, creneaux : list~Creneau~, passages_figes : list~Passage~) Planning
        -verifier_faisabilite(equipes : list~Equipe~, postes : list~Poste~, creneaux : list~Creneau~, passages_figes : list~Passage~) None
        -affecter_creneau(creneau : Creneau, equipes : list~Equipe~, postes : list~Poste~, historique : list~Passage~) list~Passage~
    }
 
    class Classement {
        +Classement(equipes : list~Equipe~, passages : list~Passage~)
        +lignes() list~LigneClassement~
        -departager(a : LigneClassement, b : LigneClassement) int
    }
 
    class LigneClassement {
        -rang : int
        -total : int
    }
 
    GrandJeu "1 jeu" *--> "1..* equipes" Equipe : réunit
    GrandJeu "1 jeu" *--> "1..* postes" Poste : comporte
    GrandJeu "1 jeu" *--> "0..1 planning" Planning : organise
    Planning "1 planning" *--> "1..* creneaux" Creneau : découpe le jeu en
    Planning "1 planning" *--> "0..* passages" Passage : contient
    Passage "0..* passages" --> "1 equipe" Equipe : concerne
    Passage "0..* passages" --> "1 poste" Poste : a lieu à
    Passage "0..* passages" --> "1 creneau" Creneau : se déroule pendant
    Classement "1 classement" *--> "0..* lignes" LigneClassement : se compose de
    LigneClassement "0..* lignes" --> "1 equipe" Equipe : classe
    GrandJeu ..> GenerateurPlanning : utilise
    GenerateurPlanning ..> Planning : «create» produit
    GrandJeu ..> Classement : «create» calcule
 
    note for GrandJeu "RM-07 : heure_debut avant heure_fin\nRM-06 : créneaux de DUREE_CRENEAU"
    note for Poste "RM-03 : SIMPLE = au plus 1 équipe par créneau,\nDUEL = exactement 0 ou 2 équipes\nRM-08 : ATTENTE, sans points"
    note for Passage "RM-02 : score entre SCORE_MIN et SCORE_MAX\nEF-04.4 : au plus un score\nRM-08 : aucun score au poste d'attente"
    note for Planning "EF-02.1 : un passage par équipe et par créneau\nRM-03, RM-08, RM-09 : contrôlées par verifier_regles()"
    note for Classement "RM-04 : tri par total décroissant\nQO-02 : règle de départage à définir"
```
 
### 3.2. Exceptions du domaine
 
```mermaid
classDiagram
    direction LR
 
    class Exception
    class ErreurJeu {
        <<exception>>
    }
    class NomDejaUtiliseError {
        <<exception>>
        +nom : str
    }
    class ScoreInvalideError {
        <<exception>>
        +valeur : int
    }
    class ScoreDejaEncodeError {
        <<exception>>
        +score_existant : int
    }
    class ScoreInterditError {
        <<exception>>
    }
    class PlanningImpossibleError {
        <<exception>>
        +cause : str
    }
 
    Exception <|-- ErreurJeu
    ErreurJeu <|-- NomDejaUtiliseError
    ErreurJeu <|-- ScoreInvalideError
    ErreurJeu <|-- ScoreDejaEncodeError
    ErreurJeu <|-- ScoreInterditError
    ErreurJeu <|-- PlanningImpossibleError
 
    GrandJeu ..> NomDejaUtiliseError : lève
    GrandJeu ..> ScoreInterditError : lève
    Passage ..> ScoreInvalideError : lève
    Passage ..> ScoreDejaEncodeError : lève
    GenerateurPlanning ..> PlanningImpossibleError : lève
```
 
### 3.3. Justification des choix
 
**Démarche.** Le diagramme a été construit en deux temps, comme recommandé dans le cours. D’abord le modèle du domaine, à partir de la section « Données » du cahier des charges (classes, attributs, relations). Ensuite les méthodes, ajoutées à partir des messages des diagrammes de séquence de la [section 4](#4-diagrammes-de-séquence) : chaque méthode du diagramme correspond à un message d’au moins un diagramme de séquence. Seule la version finale est présentée ici.
 
**Correspondance avec le cahier des charges.**
 
| Classe | Origine dans le CdC | Attributs et leur origine |
|---|---|---|
| `GrandJeu` | D-06 | `nom`, `heure_debut`, `heure_fin` : D-06 ; `DUREE_CRENEAU` : RM-06 |
| `Equipe` | D-01 | `nom` : D-01 |
| `Poste` | D-02 | `nom`, `ouvert` : D-02 ; `type_poste` : D-02, RM-03, RM-08 |
| `Creneau` | RM-06, RM-07, glossaire | `index`, `debut`, `fin` : RM-06, RM-07 |
| `Passage` | D-03 | `score` : D-04 ; `SCORE_MIN`, `SCORE_MAX` : RM-02 |
| `Planning` | D-03, glossaire « Rotation / planning » | aucun attribut valeur : un planning est l’ensemble de ses créneaux et de ses passages |
| `Classement`, `LigneClassement` | D-05 | `rang`, `total` : D-05, RM-04 |
| `GenerateurPlanning` | F-02 (planning « établi par le système »), F-06 | aucun : classe de conception portant l’algorithme de rotation |
 
**Le score est un attribut de `Passage`, et non une classe.** Un score (D-04) n’existe jamais sans le passage auquel il se rapporte, et un passage a au plus un score (EF-04.4). Sa multiplicité `[0..1]` traduit le fait qu’une épreuve n’a pas encore de score tant que l’animateur ne l’a pas annoncé. Ses règles (RM-02, EF-04.4, RM-08) sont portées par les méthodes `encoder_score`, `corriger_score` et `peut_recevoir_score` de `Passage`.
 
**Un duel est représenté par deux passages.** Un duel correspond à deux objets `Passage` au même poste sur le même créneau (D-03). Chaque équipe garde ainsi son propre score, et les méthodes par équipe (`passage_actuel`, `passage_suivant`) fonctionnent sans cas particulier. Ce choix suppose que chaque équipe d’un duel reçoit un score (QO-09).
 
**Une énumération plutôt qu’une hiérarchie de postes.** Les postes simple, duel et d’attente ne diffèrent que par leur capacité (RM-03, RM-08) et par le fait de rapporter des points ou non. L’énumération `TypePoste` et les méthodes `accepte` et `est_attente` suffisent, là où trois sous-classes ajouteraient de la complexité sans comportement réellement différent. Comme `EtatPassage`, c’est un type valeur : il est utilisé comme type d’attribut ou de retour, et non relié par une association.
 
**Types de relations.**
- **Compositions** : les équipes, les postes et le planning n’existent que dans le cadre d’un grand jeu (ils sont encodés pour un jeu, F-01) ; les créneaux et les passages n’existent que dans un planning, et un recalcul (F-06) remplace le planning entier. Les lignes du classement n’existent que dans le classement calculé.
- **Associations** : un passage désigne une équipe, un poste et un créneau qui existent indépendamment de lui ; une ligne de classement désigne une équipe.
- **Dépendances** : `GrandJeu` utilise un `GenerateurPlanning` reçu en paramètre, sans le conserver. Il crée un `Classement` à la demande, sans le stocker : le classement est toujours recalculé à partir des scores, il ne peut donc jamais être désynchronisé après une correction (EF-05.3), et son calcul est négligeable (au plus 12 équipes et environ 120 passages, ENF-02).
- **Pas d’agrégation** : aucun lien « tout / partie » du modèle ne concerne des parties indépendantes du tout.
**Navigabilité.** Toutes les relations sont navigables dans un seul sens, indiqué par la flèche. En Python, la classe d’où part la flèche porte l’attribut correspondant, nommé par le rôle (par exemple `GrandJeu._equipes`, `Passage._equipe`). Aucun lien retour n’est nécessaire : par exemple, une équipe n’a pas besoin de connaître ses passages, puisque `Planning.passage_actuel(equipe, ...)` les retrouve. Cela évite d’avoir à maintenir deux côtés cohérents.
 
**Visibilité.** Les attributs sont privés (convention `_attribut` en Python). Ceux qui doivent être lus par d’autres classes (`nom`, `score`, `rang`, `total`…) sont exposés en lecture seule par `@property`, non représentées pour garder le diagramme lisible. Les modifications passent obligatoirement par des méthodes qui vérifient les règles : par exemple, `score` ne peut être modifié que par `encoder_score` ou `corriger_score`. Les constantes de classe (`DUREE_CRENEAU`, `SCORE_MIN`, `SCORE_MAX`) sont publiques et statiques (soulignées).
 
**`GrandJeu` coordonne les opérations qui touchent plusieurs objets** : retrouver un passage avant d’y encoder un score, fermer un poste puis recalculer le planning. Ce n’est pas une classe « fourre-tout » : elle ne porte aucune règle propre aux autres classes, elle délègue au `Passage`, au `Planning`, au `Poste` ou au `GenerateurPlanning` qui détient l’information.
 
**L’algorithme de rotation est isolé dans `GenerateurPlanning`.** C’est la partie la plus complexe du projet. L’isoler permet de la tester seule, et de démarrer avec un algorithme simple pour le MVP (postes simples et poste d’attente) avant de le remplacer pour gérer les duels, sans toucher au reste. La même méthode `generer` sert au planning initial (aucun passage figé, F-02) et au recalcul après imprévu (passages figés fournis, F-06). `verifier_faisabilite` réalise le contrôle d’EF-02.7 et lève `PlanningImpossibleError` avec la cause.
 
**L’heure courante est un paramètre (`maintenant`).** Aucune classe du domaine ne lit l’horloge du système. Les comportements qui dépendent de l’heure (état d’un passage, possibilité d’encoder un score, passages figés) peuvent ainsi être testés pour n’importe quelle heure du jeu, de façon reproductible.
 
**Les erreurs sont des exceptions.** Conformément au cours, les classes du domaine ne font ni `print` ni `input` : elles retournent des valeurs ou lèvent des exceptions. Chaque alternative de refus des fiches correspond à une exception héritant d’`ErreurJeu`. `ScoreDejaEncodeError` transporte le score existant, pour qu’il puisse être affiché avec la proposition de correction (EF-04.4). `NomDejaUtiliseError` découle du critère d’acceptation d’EF-01.1 (« chacune une seule fois »).
 
**Ce qui n’est pas modélisé à ce stade.**
- L’interface (TUI puis GUI) et la persistance (ENF-04) seront modélisées lors de la seconde itération.
- La méthode correspondant au décalage d’une équipe (EF-06.2) sera ajoutée quand QO-05 sera tranchée.
- Le masquage du classement (F-07) sera modélisé s’il est confirmé (QO-11).
- Le MVP (F-01 et F-02) implémente une version simplifiée de ce diagramme : les écarts entre le modèle et le code sont décrits sur la page [MVP](MVP#ecarts).
---
 
## 4. Diagrammes de séquence
 
Conformément au cours, l’interface utilisateur n’est pas représentée à ce stade : les messages partant de Fennec sont ceux que le futur module d’interface enverra au domaine, en lui fournissant l’heure courante (`maintenant`). Les exigences réalisées par chaque message important sont indiquées entre crochets.
 
### SD-F02 Établir la rotation des équipes — *auteur : Emilien Henskens*
 
```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant gen as gen : GenerateurPlanning
    participant po as po : Poste
    participant p as p : Passage
    participant pl as pl : Planning
 
    F->>+jeu: etablir_planning(gen) [EF-02.1]
    jeu->>jeu: creneaux() [RM-06, RM-07, EF-02.6]
    jeu->>+gen: generer(equipes, postes, creneaux, passages_figes vide)
    gen->>gen: verifier_faisabilite(equipes, postes, creneaux, passages_figes) [EF-02.7]
    alt aucune rotation possible
        gen-->>jeu: PlanningImpossibleError(cause)
        jeu-->>F: refus + cause [EF-02.7]
    else rotation possible
        loop pour chaque créneau
            gen->>gen: affecter_creneau(creneau, equipes, postes, historique) [EF-02.5, EF-02.8]
            loop pour chaque poste envisagé
                gen->>po: accepte(nb_equipes) [EF-02.2, EF-02.4]
                po-->>gen: bool
            end
            gen->>p: «create» Passage(equipe, poste, creneau)
        end
        gen->>pl: «create» Planning(creneaux, passages)
        gen-->>jeu: pl
        jeu->>pl: verifier_regles() [EF-02.2, EF-02.4 à EF-02.8]
        pl-->>jeu: aucune violation
        jeu-->>F: planning complet [EF-02.3]
    end
    deactivate gen
    deactivate jeu
```
 
**Explication.** Le générateur construit le planning créneau par créneau. Il garde l’historique des passages déjà attribués, pour ne jamais renvoyer une équipe à un poste qu’elle a fait (RM-09, EF-02.8) ni deux fois au poste d’attente (RM-08, EF-02.5). Il demande à chaque poste s’il accepte le nombre d’équipes envisagé : c’est le poste qui connaît sa capacité (RM-03). Le contrôle de faisabilité intervient avant tout calcul, pour donner à Fennec une explication compréhensible (alternative 3a de la fiche). `GrandJeu` ne mémorise le planning qu’après `verifier_regles()` : un planning qui violerait une règle ne peut jamais être enregistré.
 
### SD-F04 Encoder un score — *auteur : Jason Nanwoung Keuzoh*
 
```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant pl as pl : Planning
    participant p as p : Passage
    participant po as po : Poste
    participant c as c : Creneau
    participant cl as cl : Classement
 
    F->>+jeu: passages_a_noter(maintenant) [ENF-05]
    jeu->>+pl: passages_sans_score(maintenant)
    pl-->>-jeu: épreuves commencées sans score
    jeu-->>-F: épreuves à noter
    F->>+jeu: encoder_score(equipe, creneau, valeur, maintenant) [EF-04.1]
    jeu->>+pl: passage_de(equipe, creneau)
    pl-->>-jeu: p
    jeu->>+p: peut_recevoir_score(maintenant)
    p->>po: est_attente() [EF-04.6]
    po-->>p: bool
    p->>c: a_commence(maintenant) [EF-04.1]
    c-->>p: bool
    p-->>-jeu: bool
    alt poste d'attente ou créneau non commencé
        jeu-->>F: ScoreInterditError [EF-04.6]
    else épreuve pouvant recevoir un score
        jeu->>+p: encoder_score(valeur)
        alt valeur inférieure à 0 ou supérieure à 10
            p-->>jeu: ScoreInvalideError(valeur)
            jeu-->>F: refus + plage autorisée [EF-04.2, EF-04.3]
        else score déjà encodé
            p-->>jeu: ScoreDejaEncodeError(score_existant)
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
 
**Explication.** La première partie du scénario sert l’ergonomie (ENF-05) : le système propose directement les épreuves à noter, ce qui évite à Fennec de chercher l’équipe et le créneau. Chaque contrôle est fait par l’objet qui détient l’information. Le `Poste` sait s’il est le poste d’attente, le `Creneau` sait s’il a commencé, et le `Passage` vérifie lui-même la plage du score et l’absence de score existant, puisque ce sont ses propres règles (RM-02, EF-04.4). Les trois alternatives de refus correspondent aux alternatives 2a, 4a-4b et 4c de la fiche. Dès que le score est enregistré, le module d’interface redemande le classement, qui est recalculé à partir des scores : EF-05.3 est réalisée sans action supplémentaire de Fennec. La règle de départage (`departager`) n’intervient qu’en cas d’égalité et reste à définir (QO-02).
 
### SD-F03 Suivre le jeu en direct — *auteur : William Tala Tawembe*
 
```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant pl as pl : Planning
    participant c as c : Creneau
    participant p as p : Passage
    participant jeu as jeu : GrandJeu
 
    loop toutes les 30 secondes, sans action de Fennec [EF-03.4]
        F->>+pl: creneau_a(maintenant)
        loop pour chaque créneau
            pl->>c: contient(maintenant)
            c-->>pl: bool
        end
        pl-->>-F: créneau en cours, ou aucun avant le début du jeu
        loop pour chaque équipe
            F->>+pl: passage_actuel(equipe, maintenant) [EF-03.1, EF-03.5]
            pl-->>-F: passage actuel, ou aucun
            F->>+pl: passage_suivant(equipe, maintenant) [EF-03.2]
            pl-->>-F: passage suivant, ou aucun au dernier créneau
        end
        loop pour chaque passage du planning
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
 
**Explication.** La boucle externe réalise EF-03.4 : la mise à jour est déclenchée à intervalle régulier par le module d’interface, sans action de Fennec. Un intervalle de 30 secondes suffit, puisque l’affichage ne change qu’à chaque créneau de 20 minutes ou à chaque score encodé. Toute la logique temporelle est dans le domaine : le `Creneau` sait s’il contient un instant donné ou s’il a commencé, et le `Passage` en déduit son propre état. Les alternatives de la fiche apparaissent dans les valeurs de retour : « aucun » passage actuel avant le début du jeu (2c), aucun passage suivant au dernier créneau (2b), et le poste d’attente renvoyé comme passage actuel quand l’équipe s’y trouve (2a). Le planning `pl` est obtenu par navigation depuis le grand jeu (rôle `planning` du diagramme de classes). Ce cas ne modifie aucune donnée.
 
### SD-F06 Fermer un poste — *auteur : Théo Vanroy*
 
```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant po as po : Poste
    participant pl as pl : Planning
    participant gen as gen : GenerateurPlanning
    participant np as np : Planning
 
    F->>+jeu: fermer_poste(po, maintenant, gen)
    jeu->>po: fermer() [EF-06.1]
    jeu->>+pl: passages_figes(maintenant) [RM-05]
    pl-->>-jeu: passages des créneaux déjà commencés
    jeu->>+gen: generer(equipes, postes, creneaux, passages_figes) [EF-06.3, EF-06.7]
    gen->>gen: verifier_faisabilite(equipes, postes, creneaux, passages_figes)
    alt aucune rotation possible sans ce poste
        gen-->>jeu: PlanningImpossibleError(cause)
        jeu->>po: rouvrir()
        jeu-->>F: refus + cause, planning inchangé
    else rotation possible
        gen->>np: «create» Planning(creneaux, passages figés et nouveaux passages) [EF-06.5]
        gen-->>jeu: np
        jeu->>np: verifier_regles() [EF-06.6]
        np-->>jeu: aucune violation
        jeu->>jeu: remplace pl par np
        jeu-->>F: nouveau planning
    end
    deactivate gen
    deactivate jeu
```
 
**Explication.** Ce scénario réutilise le même `GenerateurPlanning.generer` que l’établissement de la rotation (SD-F02). La seule différence est la liste des passages figés, fournie par le planning actuel : ces passages sont recopiés tels quels, avec leurs scores, dans le nouveau planning, ce qui garantit RM-05 et EF-06.5. Le poste est fermé avant le calcul pour que le générateur l’écarte (EF-06.7). Il est rouvert si le calcul échoue, pour que le jeu reste cohérent : pas de poste fermé sans planning qui en tienne compte (alternative 3a de la fiche). L’ancien planning n’est remplacé qu’une fois le nouveau vérifié (EF-06.6).
 
### SD-F01 Préparer un grand jeu — *complément de groupe*
 
Ce diagramme complémentaire, plus simple, fait apparaître les méthodes nécessaires à F-01, qui n’est couvert par aucune fiche détaillée.
 
```mermaid
sequenceDiagram
    autonumber
    actor F as Fennec
    participant jeu as jeu : GrandJeu
    participant e as e : Equipe
    participant po as po : Poste
 
    F->>jeu: «create» GrandJeu(nom, heure_debut, heure_fin) [EF-01.3, EF-01.4, EF-01.8]
    loop pour chaque équipe
        F->>+jeu: ajouter_equipe(nom) [EF-01.1, EF-01.5]
        alt nom déjà utilisé
            jeu-->>F: NomDejaUtiliseError
        else nom libre
            jeu->>e: «create» Equipe(nom)
            jeu-->>F: e
        end
        deactivate jeu
    end
    loop pour chaque poste
        F->>+jeu: ajouter_poste(nom, type_poste) [EF-01.2, EF-01.6, EF-01.7]
        alt nom déjà utilisé
            jeu-->>F: NomDejaUtiliseError
        else nom libre
            jeu->>po: «create» Poste(nom, type_poste)
            jeu-->>F: po
        end
        deactivate jeu
    end
```
 
---
 
## 5. Traçabilité
 
| Cas d’utilisation | Exigences principales | Méthodes | Fiche et séquence |
|---|---|---|---|
| F-01 Préparer un grand jeu | EF-01.1 à EF-01.8 | `GrandJeu()`, `ajouter_equipe`, `ajouter_poste` | Séquence de groupe |
| F-02 Établir la rotation | EF-02.1 à EF-02.8 | `GrandJeu.etablir_planning`, `creneaux`, `GenerateurPlanning.generer`, `Poste.accepte`, `Planning.verifier_regles` | Emilien Henskens |
| F-03 Suivre le jeu en direct | EF-03.1 à EF-03.5 | `Planning.creneau_a`, `passage_actuel`, `passage_suivant`, `Passage.etat`, `Creneau.contient`, `a_commence` | William Tala Tawembe |
| F-04 Encoder un score | EF-04.1 à EF-04.4, EF-04.6 | `GrandJeu.passages_a_noter`, `encoder_score`, `Passage.peut_recevoir_score`, `encoder_score` | Jason Nanwoung Keuzoh |
| F-04 Corriger un score | EF-04.5 | `GrandJeu.corriger_score`, `Passage.corriger_score` | Dans la séquence de F-04 (fragment `opt`) |
| F-05 Consulter le classement | EF-05.1 à EF-05.3 | `GrandJeu.classement`, `Classement`, `Classement.lignes` | Dans les séquences de F-03 et F-04 |
| F-06 Fermer un poste | EF-06.1, EF-06.3, EF-06.5 à EF-06.7 | `GrandJeu.fermer_poste`, `Poste.fermer`, `rouvrir`, `Planning.passages_figes` | Théo Vanroy |
| F-06 Décaler une équipe | EF-06.2, EF-06.4 | à modéliser (QO-05) | — |
| F-07 Masquer le classement | EF-07.1, EF-07.2 | à modéliser si confirmé (QO-11) | — |
 
---
 
## 6. Impacts sur le cahier des charges
 
La modélisation a fait apparaître les points suivants, à intégrer dans la version 0.3 du cahier des charges et, pour certains, à soumettre au client :
 
- **Acteurs (section 2.2) :** les animateurs sont listés comme « acteurs externes » alors qu’ils n’interagissent pas avec le système. Ils seront déplacés dans les seules parties prenantes, pour rester cohérent avec le diagramme de cas d’utilisation.
- **EF-04.1 :** « épreuve jouée » est remplacé par « épreuve dont le créneau a commencé », pour permettre l’encodage d’un score annoncé avant la fin du créneau.
- **Critère d’acceptation d’EF-02.6 :** la situation « 6 équipes, 6 postes simples, de 14h00 à 17h30 » est impossible à planifier. Une équipe ne peut remplir que 7 créneaux (6 postes différents et 1 passage au poste d’attente) sur les 10 du jeu. Elle est remplacée par « 10 équipes, 10 postes simples, de 14h00 à 17h30 » (10 créneaux, le dernier de 17h00 à 17h20). Cela montre aussi l’importance de QO-07 : si une équipe ne peut pas refaire un poste, un jeu de 10 créneaux exige au moins 9 postes.
- **EF-01.1 et EF-01.2 :** l’unicité des noms d’équipes et de postes, sous-entendue par le critère d’acceptation, devient une exigence explicite.
- **Nouvelle question ouverte :** quand un poste est fermé pendant un créneau, que deviennent les équipes qui s’y trouvent ? Hypothèse retenue (F-06 Fermer un poste) : leur passage est conservé tel quel.
- **Nouvelle question ouverte :** si la fermeture d’un poste rend toute rotation impossible, le comportement proposé (refus, poste maintenu ouvert) convient-il à Fennec ?
- **EF-03.4 et choix de l’interface en terminal :** le rafraîchissement automatique impose une interface capable de se mettre à jour pendant qu’elle attend une saisie (par exemple avec la librairie Textual). Avec une interface à base de `input()` et `print()`, EF-03.4 devra être assouplie pour le MVP. Le choix retenu par l’équipe sera documenté. **Choix retenu pour le MVP :** une interface à base d’`input()` et de `print()`. Le suivi en direct (F-03) étant reporté à l’itération suivante (cahier des charges v0.3), EF-03.4 ne concerne pas le MVP ; le choix sera revu pour F-03 (voir la page [MVP](MVP#ecarts)).
 