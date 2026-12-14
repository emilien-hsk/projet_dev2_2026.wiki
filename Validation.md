# Validation

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

- **Consigne :** tests unitaires, 3 méthodes non triviales par étudiant (TP de la semaine 11), et bilan de la validation, notamment la couverture de code (modalités du projet).
- **Base :** chaque test reprend une ligne d’un tableau de la page [Spécifications](Sp%C3%A9cifications). Le numéro du cas est indiqué en commentaire dans le test.
- **État décrit :** dépôt au 01/12/2026, commit [`14be22c`](https://github.com/emilien-hsk/projet_dev2_2026/commit/14be22cf3ea7a93e6f31e476c0eaaaca47353d86) (fusion de la [PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6), corrections de l’interface graphique).

---

## Sommaire

1. [Lancer les tests](#lancer)
2. [Tests par étudiant](#tests)
3. [Couverture de code](#couverture)
4. [Recul sur la validation](#recul)

---

<a id="lancer"></a>

## 1. Lancer les tests

Depuis le dossier du dépôt, sans rien installer (module standard `unittest`) :

```
python -m unittest -v
```

La commande trouve tous les fichiers `test_*.py`. Au 01/12/2026 : **44 tests, tous réussis**.

Pour un seul fichier : `python -m unittest test_classement`.

---

<a id="tests"></a>

## 2. Tests par étudiant

| Étudiant | Méthodes testées | Fichier | Tests | État |
|---|---|---|---|---|
| William Tala Tawembe | `Passage.etat`, `GrandJeu.passage_actuel`, `GrandJeu.passage_suivant` | `test_suivi.py` | 10 | Fait (01/12/2026) |
| Théo Vanroy | `GrandJeu.verifier_nom`, `tui.demander_heure`, `Classement.lignes` | `test_preparation.py`, `test_classement.py` | 26 | Fait (01/12/2026) |
| Emilien Henskens | `GrandJeu.calculer_rotation`, `GrandJeu.equipe_au_poste`, `tui.lignes_par_poste` | `test_rotation.py` | 21 | Fait (04/12/2026) |
| Jason Nanwoung Keuzoh | `Passage.encoder_score`, `Passage.corriger_score`, `GrandJeu.passages_a_noter` | 23 |'test_score.py'|Fait (06/12/2026)|

**Détail des tests de Théo.**

| Méthode | Tests | Ce qui est vérifié |
|---|---|---|
| `GrandJeu.verifier_nom` | 9 | Les 8 cas du tableau, dont le message exact de chaque `ErreurJeu`, plus un test qui vérifie que la liste `deja_la` n’est pas modifiée. |
| `tui.demander_heure` | 10 | Les 10 cas du tableau. Les réponses au clavier sont simulées avec `unittest.mock.patch("builtins.input")` ; `print` est simulé pour compter les messages d’aide et vérifier leur texte. |
| `Classement.lignes` | 7 | Les 6 cas du tableau (dont les ex aequo et les scores non encodés), plus un test qui vérifie que les listes d’équipes et de passages ne sont pas modifiées. |

**Tests ajoutés avec les corrections de l’interface graphique ([PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6), Théo).** Ils ne reprennent pas un tableau de spécifications : ils vérifient les règles ajoutées pour corriger les bugs de l’interface graphique.

| Classe | Fichier | Tests | Ce qui est vérifié |
|---|---|---|---|
| `TestAjoutApresRotation` | `test_preparation.py` | 5 | Ajouter une équipe ou un poste après la rotation l’efface, et la rotation recalculée inclut l’ajout ; après un score, l’ajout est refusé et rien ne change ; un nom refusé laisse la rotation intacte. |
| `TestEcrirePlanning` | `test_planning.py` | 3 | Contenu exact du fichier (nom du jeu, planning par équipe, planning par poste), remplacement d’un fichier existant, erreur si le dossier n’existe pas. |

L’interface graphique elle-même a été vérifiée à part, en appelant ses fonctions de rappel sans ouvrir la fenêtre (confirmation avant recalcul, ajout refusé après un score, zone des scores vidée, enregistrement). Ce script n’est pas dans le dépôt, car `gui.py` crée sa fenêtre dès l’import (voir la [couverture](#couverture)).

**Les tests détectent-ils vraiment les erreurs ?** Pour le vérifier, nous avons introduit volontairement une erreur dans une copie du code, puis relancé les tests. Ils échouent dans chaque cas, sauf le dernier :

| Erreur introduite | Résultat |
|---|---|
| `verifier_nom` compare les noms sans `.lower()` | 3 tests échouent |
| `verifier_nom` ne retire plus les espaces (`strip`) | 3 tests échouent |
| `Classement.lignes` ne donne plus le même rang aux ex aequo | 2 tests échouent |
| `demander_heure` ne passe plus la réponse en minuscules | 1 test échoue |
| `demander_heure` ignore la valeur par défaut | 1 test échoue |
| `Classement.lignes` ignore les scores avec `if p.score:` au lieu de `is not None` | Aucun test n’échoue, et c’est normal : un score de 0 ajoute 0 au total, le résultat est donc identique |

---

<a id="couverture"></a>

## 3. Couverture de code

**Mesure du 01/12/2026**, avec [coverage.py](https://coverage.readthedocs.io/) 7.18.0 et Python 3.12, sur les 36 tests du commit [`63cf89d`](https://github.com/emilien-hsk/projet_dev2_2026/commit/63cf89da0140ce7b0692c0c1ebed863b6fad090e), avant la [PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6) (pas encore re-mesurée avec ses 8 tests) :

```
coverage run --source=. --omit="test_*" -m unittest
coverage report -m
```

| Fichier | Instructions | Non exécutées | Couverture |
|---|---|---|---|
| `domaine.py` | 173 | 38 | **78 %** |
| `tui.py` | 192 | 162 | 16 % |
| `gui.py` | 198 | 198 | 0 % |
| **Total** | 563 | 398 | **29 %** |

**Ce qui n’est pas encore couvert dans `domaine.py`.**

| Partie du code | Pourquoi | Couverte par |
|---|---|---|
| Scores (F-04) : `Passage.peut_recevoir_score`, `encoder_score`, `corriger_score` ; `GrandJeu.passage_de`, `passages_a_noter`, `encoder_score`, `corriger_score` | Aucun test des scores pour l’instant. | Tests de Jason (à faire) |
| Cas d’erreur de `calculer_rotation`, `equipe_au_poste` | Les tests actuels n’utilisent la rotation que dans des cas valides. | Tests d’Emilien (à faire) |
| `GrandJeu.__init__` (heure de fin avant le début), `creneau_a`, `a_une_rotation`, `classement`, `Creneau.__str__` | Méthodes courtes, appelées surtout par les interfaces. | À ajouter |

**Interfaces.** `tui.py` n’est couvert que par les tests de `demander_heure`. `gui.py` n’est pas testé : la fenêtre est créée dès l’import du fichier, ce qui empêche de l’importer dans un test. La logique métier étant dans `domaine.py`, c’est d’abord sa couverture qui compte.

---

<a id="recul"></a>

## 4. Recul sur la validation

[À COMPLÉTER] À rédiger par l’équipe une fois tous les tests en place : ce que les tests ont permis de trouver, ce qui reste difficile à tester (les interfaces), et ce que nous ferions autrement.