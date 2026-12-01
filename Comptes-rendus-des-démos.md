# Comptes-rendus des démos

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

- **Consigne :** chaque démonstration fait l’objet d’un compte-rendu et d’une analyse réflexive sur le retour obtenu (modalités du projet ; [cahier des charges, section 6.3](Jeu-Scout#livrables-et-planning)).
- **Sources :** retours de l’enseignant notés par l’équipe ; versions et dates vérifiées dans l’historique du dépôt et du wiki.

---

## Sommaire

1. [Démo 1 : MVP (mardi 03/11/2026, TP de la semaine 7)](#demo-1)
2. [Démonstration intermédiaire de la semaine 9 : non réalisée](#demo-2)

---

<a id="demo-1"></a>

## 1. Démo 1 : MVP (mardi 03/11/2026, TP de la semaine 7)

### Informations

| | |
|---|---|
| **Date** | Mardi 03/11/2026, TP de la semaine 7 |
| **Public** | L’enseignant du TP, qui a donné les retours |
| **Présenté par** | Toute l’équipe : chaque membre a présenté une partie |
| **Membres présents** | Les quatre membres : Emilien Henskens, Jason Nanwoung Keuzoh, William Tala Tawembe et Théo Vanroy |
| **Version présentée** | Commit [`5ef000d`](https://github.com/emilien-hsk/projet_dev2_2026/commit/5ef000d) du 03/11/2026 : `domaine.py` et `tui.py`. |
| **Consigne** | Démonstration du MVP, uniquement en interface textuelle (TUI) et sans IA (modalités du projet). |

### Contenu de la version présentée

Le MVP couvre [F-01](Jeu-Scout#f-01) et [F-02](Jeu-Scout#f-02), sans les postes duels ([cahier des charges, section 3.1](Jeu-Scout#exigences)). Il se lance avec `python tui.py` et propose le menu suivant.

| Choix du menu | Ce que la version permettait de montrer | Exigences |
|---|---|---|
| 1. Préparer un nouveau grand jeu | Saisie du nom du jeu, des heures de début et de fin, puis des équipes et des postes. Un nom vide ou déjà utilisé est refusé avec un message, de même qu’une heure de fin qui n’est pas après l’heure de début. La rotation est calculée aussitôt. | F-01 (EF-01.1 à EF-01.6) |
| 2. Charger l’exemple | Jeu « La malédiction du capitaine Barbe-Grise » : 7 équipes et 6 postes, de 14h00 à 17h30. Résultat : « 7 équipes, 7 créneaux, de 14h00 à 16h20 », avec le poste d’attente. | F-02 (EF-02.1, EF-02.2, EF-02.5, EF-02.8) |
| 3. Voir le planning des équipes | La fiche de chaque équipe : ses créneaux et ses postes. | EF-02.3 |
| 4. Voir le planning des postes | La fiche de chaque poste, poste d’attente compris, avec « (libre) » quand personne n’y est attendu. | EF-02.3 |
| 5. Enregistrer le planning | Les deux plannings dans `planning.txt`, prêt à imprimer. | EF-02.3 |
| Rotation impossible | Message qui donne la cause : aucune équipe ou aucun poste, trop d’équipes pour les postes, jeu trop court pour un créneau de 20 minutes. | EF-02.7 |

**Différences avec la version actuelle.** Dans le MVP, l’heure de fin devait toujours être tapée (la proposition par défaut de 17h30, [EF-01.8](Jeu-Scout#ef-01-8), date de l’itération 2) et une heure écrite avec un H majuscule (« 14H00 ») était refusée.

### Scénario suivi pendant la démo

La démonstration a couvert tout le menu du MVP :

- **Jeu d’exemple et plannings** (choix 2, 3 et 4) : chargement de « La malédiction du capitaine Barbe-Grise », rotation calculée aussitôt (« 7 équipes, 7 créneaux, de 14h00 à 16h20 », avec le poste d’attente), puis planning par équipe et planning par poste.
- **Saisie d’un jeu en direct** (choix 1) : nom du jeu, heures de début et de fin, équipes et postes tapés pendant la démo, puis calcul de la rotation.
- **Enregistrement du planning** (choix 5) : les deux plannings écrits dans `planning.txt`, prêt à imprimer pour les animateurs.
- **Cas d’erreur** : nom vide ou déjà utilisé refusé, heure de fin qui n’est pas après l’heure de début refusée, et rotation impossible avec un message qui en donne la cause (trop d’équipes pour le nombre de postes).

### Retours obtenus

| # | Retour | De qui | Suite donnée |
|---|---|---|---|
| 1 | Démonstration bien présentée, avec la participation de tout le groupe. | L’enseignant | Même organisation pour les démos suivantes : chaque membre présente sa partie. |
| 2 | Le MVP est bon : la première version est réussie. | L’enseignant | La base du MVP (`domaine.py` et `tui.py`) est conservée et complétée à l’itération 2, sans être réécrite. |
| 3 | Le code est propre. | L’enseignant | Mêmes conventions dans la suite : logique métier dans `domaine.py`, sans `print` ni `input`, séparée des interfaces ; spécifications PRE/POST dans le code (semaine 8) et tests unitaires (semaine 11). |
| 4 | Les idées sont bonnes. | L’enseignant | Le cahier des charges est gardé comme feuille de route, sans retirer de fonctionnalité. |
| 5 | Prochaine étape : implémenter chaque fonctionnalité à partir du cahier des charges. | L’enseignant | [F-05](Jeu-Scout#f-05) le 12/11/2026, [F-03](Jeu-Scout#f-03) et [F-04](Jeu-Scout#f-04) le 24/11/2026, puis l’interface graphique le 01/12/2026 ; [F-06](Jeu-Scout#f-06) reste à faire (voir la page [Application](Application#suite)). |
| 6 | Faire attention à l’usage de l’IA, même si l’utiliser est une bonne chose. | L’enseignant | Usages déclarés dans les encarts « Déclaration d’usage de l’IA » des pages du wiki ; analyse réflexive sur l’usage de l’IA prévue en fin de projet, comme le demandent les modalités. |

### Analyse réflexive

**Ce qui a bien fonctionné.** Le MVP a pu être montré de bout en bout : un jeu préparé en direct, le jeu d’exemple, les deux plannings et leur enregistrement. Montrer les cas d’erreur a permis de faire voir un point important pour Fennec, qui utilise l’outil seul au QG : quand une rotation est impossible, l’application en donne la cause au lieu de simplement refuser. Chaque membre a présenté une partie, ce que l’enseignant a relevé.

**Les retours et le cahier des charges.** Les retours ne remettent en cause ni le cahier des charges ni la modélisation : ils confirment les choix faits et demandent de poursuivre en implémentant les fonctionnalités prévues. La modélisation a seulement été remise en cohérence avec le code du MVP le 12/11/2026 (schémas refaits), avant l’itération 2.

**Ce que nous en retenons.** Le retour sur l’IA est le point à travailler. L’IA fait gagner du temps, mais chaque membre doit comprendre et savoir expliquer le code qu’il commite : l’examen final évalue notre maîtrise de la programmation en Python (modalités du projet). Depuis le 24/11/2026, chacun développe aussi sa partie sur sa propre branche et l’intègre par une pull request, ce qui rend la contribution de chacun visible dans l’historique du dépôt.

### Évolutions du code depuis la démo

| Date | Évolution | Lien avec les retours |
|---|---|---|
| 12/11/2026 | Heure de fin proposée à 17h30 ([EF-01.8](Jeu-Scout#ef-01-8)) ; heures acceptées avec un H majuscule ; créneaux datés, base du suivi et des scores. | Retour 5 : exigence EF-01.8 du cahier des charges ; les créneaux datés préparent F-03 et F-04. |
| 12/11/2026 | [F-05](Jeu-Scout#f-05) : classement des équipes. | Retour 5 : première fonctionnalité de l’itération 2. |
| 24/11/2026 | [F-03](Jeu-Scout#f-03) et [F-04](Jeu-Scout#f-04) : suivi du jeu en direct, encodage et correction des scores. | Retour 5 : suite des fonctionnalités du cahier des charges. |
| 01/12/2026 | Spécifications PRE/POST de tous les étudiants dans le code, tests unitaires, première version de l’interface graphique. | Retours 3 et 5 : code documenté et vérifié ; interface graphique demandée par les modalités pour les démos suivantes. |
| 01/12/2026 | Corrections de l’interface graphique et enregistrement du planning depuis celle-ci ([PR #6](https://github.com/emilien-hsk/projet_dev2_2026/pull/6)). | Préparation de la démonstration de la semaine 12, où la TUI et la GUI doivent être fonctionnelles. |

Le détail de chaque version est sur la page [Application](Application#versions).

---

<a id="demo-2"></a>

## 2. Démonstration intermédiaire de la semaine 9 : non réalisée

Les modalités prévoyaient en semaine 9 une démonstration intermédiaire au client : les nouvelles fonctionnalités de la TUI et une première ébauche de GUI. Cette démonstration n’a pas eu lieu.

À ce moment-là, seule [F-05](Jeu-Scout#f-05) (classement, 12/11/2026) s’ajoutait au MVP sur le dépôt ; [F-03](Jeu-Scout#f-03) et [F-04](Jeu-Scout#f-04) y sont arrivées le 24/11/2026 et la première version de l’interface graphique le 01/12/2026.

Toutes ces nouveautés seront donc présentées pour la première fois à la deuxième démonstration client, en semaine 12, avec la TUI et la GUI fonctionnelles. Son compte-rendu sera ajouté sur cette page, avec la même structure que celui de la démo 1.
