# Comptes-rendus des démos

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

- **Consigne :** chaque démonstration fait l’objet d’un compte-rendu et d’une analyse réflexive sur le retour obtenu (modalités du projet ; [cahier des charges, section 6.3](Jeu-Scout#livrables-et-planning)).
- **À compléter :** les passages marqués **[À COMPLÉTER]** attendent les informations de l’équipe (date exacte, présents, retours obtenus). Tout le reste a été vérifié dans l’historique du dépôt.

---

## Sommaire

1. [Démo 1 : MVP (TP de la semaine 7)](#demo-1)
2. [Démo 2 : démonstration intermédiaire au client (16/11/2026)](#demo-2)

---

<a id="demo-1"></a>

## 1. Démo 1 : MVP (TP de la semaine 7)

### Informations

| | |
|---|---|
| **Date** | [À COMPLÉTER] (TP de la semaine 7) |
| **Public** | [À COMPLÉTER] |
| **Présenté par** | [À COMPLÉTER] |
| **Membres présents** | [À COMPLÉTER] |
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

**Scénario suivi pendant la démo :** [À COMPLÉTER] (choix du menu montrés, dans l’ordre, et cas d’erreur présentés).

### Retours obtenus

| # | Retour | De qui | Suite donnée |
|---|---|---|---|
| 1 | [À COMPLÉTER] | [À COMPLÉTER] | [À COMPLÉTER] |

### Analyse réflexive

[À COMPLÉTER] Questions pour guider la rédaction :

- Qu’est-ce qui a bien fonctionné pendant la démo ?
- Qu’est-ce qui a coincé : un bug, une question à laquelle nous n’avons pas su répondre, un manque de préparation ?
- Les retours remettent-ils en cause le cahier des charges ou la modélisation ?
- Qu’avons-nous changé dans notre façon de préparer les démos suivantes ?

### Évolutions du code depuis la démo

| Date | Évolution | Lien avec les retours |
|---|---|---|
| 12/11/2026 | Heure de fin proposée à 17h30 ([EF-01.8](Jeu-Scout#ef-01-8)) ; heures acceptées avec un H majuscule ; créneaux datés, base du suivi et des scores. | [À COMPLÉTER] |
| 12/11/2026 | [F-05](Jeu-Scout#f-05) : classement des équipes. | [À COMPLÉTER] |
| 24/11/2026 | [F-03](Jeu-Scout#f-03) et [F-04](Jeu-Scout#f-04) : suivi du jeu en direct, encodage et correction des scores. | [À COMPLÉTER] |
| 01/12/2026 | Spécifications PRE/POST de tous les étudiants dans le code, tests unitaires, première version de l’interface graphique. | [À COMPLÉTER] |

Le détail de chaque version est sur la page [Application](Application#versions).

---

<a id="demo-2"></a>

## 2. Démo 2 : démonstration intermédiaire au client (16/11/2026)

Réalisée le 16/11/2026, sans la première ébauche de GUI prévue par les modalités : la GUI n’a pas été présentée.

**Compte-rendu à rédiger** [À COMPLÉTER], avec la même structure que la démo 1 : informations, version présentée, scénario, retours obtenus, analyse réflexive et suites données.
