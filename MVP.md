# MVP

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Base :** [cahier des charges](Jeu-Scout), version 0.3, et [modélisation](Mod%C3%A9lisation). Les identifiants cités (F-xx, EF-xx.y, RM-xx, ENF-xx, QO-xx) renvoient au cahier des charges.
- **Code :** dépôt [emilien-hsk/projet_dev2_2026](https://github.com/emilien-hsk/projet_dev2_2026), fichiers `domaine.py` et `tui.py` (version du 03/11/2026).
- **Périmètre :** [F-01](Jeu-Scout#f-01) et [F-02](Jeu-Scout#f-02), sans les postes duels.

### Déclaration d’usage de l’IA

| Élément | Outil | Usage |
|---|---|---|
| Code du MVP (`domaine.py`, `tui.py`) | Claude (Anthropic) | Aide à l’écriture du code. |
| Cette page | Claude Opus 5.5 (Anthropic), via Claude Code | Rédaction de la page à partir du code du dépôt et du cahier des charges ; les exemples ont été vérifiés en exécutant le code. |

---

## Sommaire

1. [Périmètre réalisé](#perimetre)
2. [Lancer et utiliser le MVP](#utilisation)
3. [Organisation du code](#code)
4. [Algorithme de rotation](#rotation)
5. [Statut des exigences](#statut)
6. [Écarts avec la modélisation](#ecarts)
7. [Limites connues et suite](#suite)

---

<a id="perimetre"></a>

## 1. Périmètre réalisé

| Fonctionnalité | Dans le MVP | Remarque |
|---|---|---|
| F-01 Préparer un grand jeu | Oui | Sans le type de poste (simple ou duel) ni l’heure de fin par défaut ; voir le [statut des exigences](#statut). |
| F-02 Établir la rotation des équipes | Oui, sans les postes duels | Planning consultable par équipe et par poste, et enregistrable dans un fichier texte prêt à imprimer. |
| F-03 Suivre le déroulement du jeu en direct | Non | Itération suivante. |
| F-04 Encoder et corriger le score d’une équipe | Non | Itération suivante ; en attendant, les scores restent sur papier. |
| F-05 Consulter le classement | Non | Itération suivante. |
| F-06 Gérer un imprévu | Non | Itération suivante. |
| F-07 Masquer le classement en fin de jeu | Non | Optionnelle, sous réserve de QO-11. |

Le MVP fonctionne dans un terminal (interface textuelle, contrainte C-07). Il donne à Fennec une rotation sans collision calculée automatiquement (objectif O-01), ainsi qu’une fiche par poste qui indique à chaque animateur quelle équipe arrive et quand.

---

<a id="utilisation"></a>

## 2. Lancer et utiliser le MVP

**Prérequis.** Python 3, sans bibliothèque externe : seul le module standard `datetime` est utilisé. Aucune connexion Internet n’est nécessaire (ENF-01).

```
git clone https://github.com/emilien-hsk/projet_dev2_2026.git
cd projet_dev2_2026
python tui.py
```

**Menu principal.**

```
========== Grands jeux des Hérons ==========
 1. Préparer un nouveau grand jeu
 2. Charger l'exemple (7 équipes, 6 postes)
 3. Voir le planning des équipes
 4. Voir le planning des postes
 5. Enregistrer le planning dans un fichier
 0. Quitter
Ton choix :
```

| Choix | Effet |
|---|---|
| 1 | Demande le nom du jeu, l’heure de début et l’heure de fin, puis les équipes et les postes un par un (une ligne vide termine la liste). La rotation est calculée aussitôt. |
| 2 | Charge le jeu « La malédiction du capitaine Barbe-Grise » : 7 équipes (Loups, Aigles, Castors, Renards, Faucons, Ours, Lynx) et 6 postes (Corde, Boussole, Énigme, Course, Nœuds, Trésor), de 14h00 à 17h30. La rotation est calculée aussitôt. |
| 3 | Affiche, pour chaque équipe, ses créneaux et ses postes. |
| 4 | Affiche, pour chaque poste (poste d’attente compris), l’équipe attendue à chaque créneau, ou « (libre) ». |
| 5 | Écrit le nom du jeu et les deux plannings dans `planning.txt` (UTF-8), dans le dossier depuis lequel le programme est lancé. |
| 0 | Quitte le programme. |

Les choix 3 à 5 sont refusés tant qu’aucune rotation n’a été calculée.

**Saisie.**
- Les heures s’écrivent `14:00`, `14h00` ou `14h`. Une heure non comprise est redemandée.
- Si l’heure de fin n’est pas après l’heure de début, un message l’explique et les deux heures sont redemandées.
- Un nom d’équipe ou de poste vide, ou déjà utilisé (sans tenir compte des majuscules ni des espaces autour du nom), est refusé avec un message, et la saisie continue.

**Exemple : choix 2, puis 3 et 4** (extraits de la sortie réelle).

```
C'est bon ! Rotation de « La malédiction du capitaine Barbe-Grise » prête, sans aucune collision.
7 équipes, 7 créneaux, de 14h00 à 16h20.
```

```
===== PLANNING PAR ÉQUIPE =====

Loups
  14h00-14h20  Corde
  14h20-14h40  Boussole
  14h40-15h00  Énigme
  15h00-15h20  Course
  15h20-15h40  Nœuds
  15h40-16h00  Trésor
  16h00-16h20  Attente (QG)
...
```

```
===== PLANNING PAR POSTE =====
...
Attente (QG)
  14h00-14h20  Lynx
  14h20-14h40  Ours
  14h40-15h00  Faucons
  15h00-15h20  Renards
  15h20-15h40  Castors
  15h40-16h00  Aigles
  16h00-16h20  Loups
```

---

<a id="code"></a>

## 3. Organisation du code

| Fichier | Rôle |
|---|---|
| `domaine.py` | Logique métier : classes du domaine et calcul de la rotation. Ne fait ni `print` ni `input` : en cas de problème, il lève une `ErreurJeu` dont le message est destiné à Fennec. |
| `tui.py` | Interface textuelle : menu, saisies, affichage des plannings et enregistrement du fichier. C’est le seul fichier qui dialogue avec l’utilisateur ; il intercepte les `ErreurJeu` et affiche leur message. |

Cette séparation suit la contrainte C-07 : la future interface graphique pourra s’appuyer sur `domaine.py` sans le modifier.

### 3.1. Classes implémentées

```mermaid
classDiagram
    direction TB

    class GrandJeu {
        +nom : str
        +debut : datetime
        +fin : datetime
        +GrandJeu(nom : str, debut : datetime, fin : datetime)
        +ajouter_equipe(nom : str) None
        +ajouter_poste(nom : str) None
        +verifier_nom(nom : str, deja_la : list) str
        +calculer_rotation() None
        +a_une_rotation() bool
        +passages_de(equipe : Equipe) list~Passage~
        +equipe_au_poste(poste : Poste, creneau : Creneau) Equipe [0..1]
    }

    class Equipe {
        +nom : str
        +Equipe(nom : str)
    }

    class Poste {
        +nom : str
        +attente : bool
        +Poste(nom : str, attente : bool = False)
    }

    class Creneau {
        +debut : datetime
        +fin : datetime
        +Creneau(debut : datetime)
    }

    class Passage {
        +Passage(equipe : Equipe, poste : Poste, creneau : Creneau)
    }

    class Exception
    class ErreurJeu {
        <<exception>>
    }

    GrandJeu "1 jeu" *--> "0..* equipes" Equipe : réunit
    GrandJeu "1 jeu" *--> "0..* postes" Poste : comporte
    GrandJeu "1 jeu" --> "0..* positions" Poste : postes + attente
    GrandJeu "1 jeu" *--> "0..* creneaux" Creneau : découpe le jeu en
    GrandJeu "1 jeu" *--> "0..* passages" Passage : contient
    Passage "0..* passages" --> "1 equipe" Equipe : concerne
    Passage "0..* passages" --> "1 poste" Poste : a lieu à
    Passage "0..* passages" --> "1 creneau" Creneau : se déroule pendant
    Exception <|-- ErreurJeu
    GrandJeu ..> ErreurJeu : lève

    note for Creneau "fin = debut + DUREE_CRENEAU (20 minutes, constante du module)\naffiché sous la forme 14h00-14h20"
    note for Poste "attente = True uniquement pour le poste\n« Attente (QG) », créé par calculer_rotation()"
```

*`positions` contient les postes encodés et, si nécessaire, le poste d’attente. Les listes `creneaux`, `passages` et `positions` sont vides tant que la rotation n’a pas été calculée.*

### 3.2. Méthodes et exigences

| Méthode | Rôle | Exigences |
|---|---|---|
| `GrandJeu(nom, debut, fin)` | Crée le jeu ; refuse une heure de fin qui n’est pas après l’heure de début. | EF-01.3, EF-01.4, RM-07 |
| `ajouter_equipe(nom)`, `ajouter_poste(nom)` | Ajoutent une équipe ou un poste, après contrôle du nom par `verifier_nom`. | EF-01.1, EF-01.2, EF-01.5, EF-01.6 |
| `verifier_nom(nom, deja_la)` | Retire les espaces autour du nom, refuse un nom vide ou déjà présent (sans tenir compte des majuscules) et renvoie le nom nettoyé. | EF-01.1, EF-01.2 (unicité des noms, section 6 de la Modélisation) |
| `calculer_rotation()` | Contrôle la configuration, ajoute le poste d’attente si nécessaire, découpe le jeu en créneaux et crée les passages (voir la [section 4](#rotation)). | EF-02.1, EF-02.2, EF-02.5 à EF-02.8, RM-06 à RM-09 |
| `a_une_rotation()` | Indique si une rotation a été calculée ; l’interface bloque les choix 3 à 5 sinon. | — |
| `passages_de(equipe)` | Renvoie les passages d’une équipe, dans l’ordre des créneaux. | EF-02.3 |
| `equipe_au_poste(poste, creneau)` | Renvoie l’équipe présente à un poste sur un créneau, ou `None` si le poste est libre. | EF-02.3 |

---

<a id="rotation"></a>

## 4. Algorithme de rotation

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

## 5. Statut des exigences

**Légende.** *Réalisée* : l’exigence est satisfaite. *Partielle* : elle l’est en partie. *Non réalisée* : elle relève du MVP mais n’est pas encore codée. *Hors MVP* : elle est prévue à une itération suivante.

### F-01 : Préparer un grand jeu

| Exigence | Statut | Remarque |
|---|---|---|
| [EF-01.1](Jeu-Scout#ef-01-1) | Réalisée | Équipes encodées une à une ; un nom vide ou en double est refusé. |
| [EF-01.2](Jeu-Scout#ef-01-2) | Réalisée | Postes encodés un à un, avec les mêmes contrôles. L’état ouvert ou fermé d’un poste n’existe pas encore (F-06). |
| [EF-01.3](Jeu-Scout#ef-01-3) | Réalisée | Le premier créneau commence à l’heure de début. |
| [EF-01.4](Jeu-Scout#ef-01-4) | Réalisée | Le nom du jeu est affiché dans le message de confirmation de la rotation et en tête de `planning.txt`. Il n’est pas répété dans les plannings affichés par les choix 3 et 4. |
| [EF-01.5](Jeu-Scout#ef-01-5) | Réalisée | Aucune limite sur le nombre d’équipes. Pour obtenir une rotation, 12 équipes demandent toutefois au moins 11 postes (voir EF-02.7). |
| [EF-01.6](Jeu-Scout#ef-01-6) | Réalisée | Aucune limite sur le nombre de postes ; 12 équipes et 12 postes de 14h00 à 17h30 donnent 10 créneaux. |
| [EF-01.7](Jeu-Scout#ef-01-7) | Hors MVP | Tous les postes sont simples ; en attendant, un duel peut être encodé comme poste simple. |
| [EF-01.8](Jeu-Scout#ef-01-8) | Non réalisée | L’heure de fin doit être saisie : 17h30 n’est pas proposé par défaut. |

### F-02 : Établir la rotation des équipes

| Exigence | Statut | Remarque |
|---|---|---|
| [EF-02.1](Jeu-Scout#ef-02-1) | Réalisée | Chaque équipe a exactement un poste, ou le poste d’attente, à chaque créneau. |
| [EF-02.2](Jeu-Scout#ef-02-2) | Réalisée | Garantie par la rotation en décalage ([section 4](#rotation)). |
| [EF-02.3](Jeu-Scout#ef-02-3) | Réalisée | Planning par équipe (choix 3), par poste (choix 4) et dans `planning.txt` (choix 5). |
| [EF-02.4](Jeu-Scout#ef-02-4) | Hors MVP | Postes duels. |
| [EF-02.5](Jeu-Scout#ef-02-5) | Réalisée | Au plus une équipe par créneau au poste d’attente, et chaque équipe y passe au plus une fois. Avec la situation du critère d’acceptation (7 équipes, 6 postes, de 14h00 à 16h20), chaque équipe y passe exactement une fois. |
| [EF-02.6](Jeu-Scout#ef-02-6) | Réalisée | Aucun créneau ne se termine après l’heure de fin. La situation du critère d’acceptation actuel (6 équipes, 6 postes, de 14h00 à 17h30) donne 6 créneaux, jusqu’à 16h00, et non 10 : comme relevé en section 6 de la Modélisation, 10 créneaux sont impossibles sans refaire de poste. Le critère de remplacement proposé (10 équipes, 10 postes) donne bien 10 créneaux, le dernier de 17h00 à 17h20. |
| [EF-02.7](Jeu-Scout#ef-02-7) | Partielle | Un message donne la cause dans trois cas : aucune équipe ou aucun poste, plus d’une équipe de plus que de postes, jeu trop court pour un créneau. La situation du critère d’acceptation (12 équipes, 10 postes, de 14h00 à 17h30) est bien refusée. Le MVP refuse toutefois aussi des configurations réalisables : son poste d’attente n’accueille qu’une équipe par créneau, alors que l’hypothèse de QO-13 ne limite pas sa capacité (par exemple 12 équipes, 10 postes et un seul créneau). |
| [EF-02.8](Jeu-Scout#ef-02-8) | Réalisée | Garantie par la rotation en décalage ([section 4](#rotation)). |

### F-03 à F-07

Toutes les exigences de F-03 à F-07 sont *hors MVP*.

### Exigences non fonctionnelles

| Exigence | Statut | Remarque |
|---|---|---|
| [ENF-01](Jeu-Scout#enf-01) | Réalisée | Python et bibliothèque standard uniquement ; aucun accès au réseau. |
| [ENF-02](Jeu-Scout#enf-02) | Hors MVP | Concerne le classement (F-05). |
| [ENF-03](Jeu-Scout#enf-03) | Réalisée pour l’établissement du planning | Rotation calculée en moins d’une milliseconde pour 12 équipes et 12 postes (10 créneaux), lors d’une mesure ponctuelle. Le recalcul après imprévu (F-06) est hors MVP. |
| [ENF-04](Jeu-Scout#enf-04) | Non réalisée | Aucune sauvegarde : le jeu est perdu à la fermeture du programme. `planning.txt` est un export et ne peut pas être rechargé. |
| [ENF-05](Jeu-Scout#enf-05) | Hors MVP | Concerne l’encodage des scores (F-04). |

---

<a id="ecarts"></a>

## 6. Écarts avec la modélisation

La [modélisation](Mod%C3%A9lisation) décrit la conception cible du produit complet. Le MVP en implémente une version simplifiée, limitée à F-01 et F-02. Lors des prochaines itérations, il faudra, pour chaque écart, soit faire évoluer le code vers le modèle, soit mettre à jour la modélisation.

| Modélisation | MVP (`domaine.py`) | Commentaire |
|---|---|---|
| `GenerateurPlanning.generer()` et classe `Planning` | Méthode `GrandJeu.calculer_rotation()` ; créneaux et passages stockés dans `GrandJeu.creneaux` et `GrandJeu.passages` | Un seul algorithme, sans duels ni recalcul après imprévu. |
| `GrandJeu.etablir_planning(generateur)` | `GrandJeu.calculer_rotation()`, sans paramètre | Le générateur n’existe pas encore. |
| `GrandJeu.creneaux()`, méthode | `GrandJeu.creneaux`, attribut rempli par `calculer_rotation()` | — |
| `heure_debut`, `heure_fin` | `debut`, `fin` | Renommage. |
| `TypePoste` (SIMPLE, DUEL, ATTENTE), `Poste.accepte()`, `Poste.est_attente()` | Booléen `Poste.attente` | Pas de postes duels dans le MVP. |
| `Poste.ouvert`, `fermer()`, `rouvrir()` | Absents | F-06 hors MVP. |
| `Creneau.index`, `contient()`, `a_commence()` | Absents : `Creneau` n’a que `debut`, `fin` et son affichage | Utiles pour le suivi en direct (F-03). |
| `Passage.score`, `encoder_score()`, `corriger_score()`, `peut_recevoir_score()`, `etat()` et `EtatPassage` | Absents : un `Passage` relie seulement une équipe, un poste et un créneau | F-03 et F-04 hors MVP. |
| `Classement` et `LigneClassement` | Absents | F-05 hors MVP. |
| Exceptions spécialisées (`NomDejaUtiliseError`, `PlanningImpossibleError`…) | Une seule exception, `ErreurJeu`, dont le message en français donne la cause | — |
| Attributs privés exposés en lecture par `@property` | Attributs publics | — |
| Heure courante passée en paramètre (`maintenant`) | Sans objet | Aucune fonctionnalité du MVP ne dépend de l’heure courante. |
| — | Ajouts : `GrandJeu.positions` (postes et poste d’attente), `verifier_nom()`, `a_une_rotation()`, `passages_de()`, `equipe_au_poste()` | Besoins de l’interface et du contrôle des noms. |

**Principes respectés.** Comme prévu par la modélisation (section 3.3), le domaine ne fait ni `print` ni `input` et signale les erreurs par une exception. L’unicité des noms d’équipes et de postes, demandée en section 6 de la Modélisation, est contrôlée.

**Choix d’interface.** La section 6 de la Modélisation laissait ouvert le choix de l’interface en terminal. Le MVP utilise `input()` et `print()` : le suivi en direct (F-03) étant reporté, le rafraîchissement automatique (EF-03.4) n’est pas encore nécessaire. Ce choix sera à revoir pour F-03.

---

<a id="suite"></a>

## 7. Limites connues et suite

**Limites connues du MVP.**

- Il ne peut pas y avoir plus d’une équipe de plus que de postes (voir EF-02.7).
- La rotation s’arrête après un tour complet, même s’il reste du temps avant l’heure de fin (voir la [section 4](#rotation)).
- L’heure de fin n’a pas de valeur par défaut (EF-01.8).
- Rien n’est sauvegardé : fermer le programme fait perdre le jeu (ENF-04).
- `planning.txt` est écrasé à chaque enregistrement et créé dans le dossier depuis lequel le programme est lancé.
- Si la rotation est impossible après la saisie d’un jeu (choix 1), il faut ressaisir tout le jeu.
- Le dépôt ne contient pas encore de tests automatisés du domaine.

**Suite.** Le cahier des charges (sections 3.1 et 6.2) prévoit pour les itérations suivantes F-03, F-04 et F-05, les postes duels, F-06 et l’interface graphique (C-07).
