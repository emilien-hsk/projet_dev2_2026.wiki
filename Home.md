# Outil de gestion des grands jeux scouts

Projet de groupe du cours de Développement informatique II : un outil utilisé au QG, sans connexion Internet, pour préparer la rotation des équipes lors des grands jeux des Hérons (éclaireurs de Wavre), puis suivre le jeu et calculer le classement.

## Pages du wiki

| Page | Contenu |
|---|---|
| [Cahier des charges](Jeu-Scout) | Contexte, règles métier, exigences (F-01 à F-07), contraintes et questions ouvertes. |
| [Modélisation](Mod%C3%A9lisation) | Diagramme de cas d’utilisation, fiches de cas d’utilisation, diagrammes de classes (code actuel et ajouts prévus) et diagrammes de séquence, alignés sur le code. |
| [Application](Application) | Ce que fait l’application (MVP puis itération 2 : F-01 à F-05), comment la lancer et l’utiliser, statut des exigences et limites connues. |
| [Spécifications](Sp%C3%A9cifications) | Spécifications PRE/POST de 12 méthodes (3 par étudiant), avec leurs tableaux d’entrée et de sortie. |
| [Validation](Validation) | Tests unitaires de chaque étudiant, comment les lancer et couverture de code. |
| [Comptes-rendus des démos](Comptes-rendus-des-d%C3%A9mos) | Déroulement, retours obtenus et analyse réflexive de chaque démonstration. |

## Code

Dépôt : [emilien-hsk/projet_dev2_2026](https://github.com/emilien-hsk/projet_dev2_2026). Lancement : `python tui.py` (interface en terminal) ou `python gui.py` (interface graphique) ; tests : `python -m unittest` (voir les pages [Application](Application#utilisation) et [Validation](Validation)).

## Équipe

- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Client :** Antoine Dewez, dit « Fennec », chef de troupe des Hérons

### Déclaration d’usage de l’IA

| Outil | Usage |
|---|---|
| Claude Opus 5.5 (Anthropic), via Claude Code | Rédaction de cette page d’accueil. |
