# Cahier des charges

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

## Informations sur le document

- **Titre :** Cahier des charges de l’outil de gestion des grands jeux scouts
- **Cadre :** Développement informatique II, projet de groupe
- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Client :** Antoine Dewez, dit « Fennec », chef de troupe des Hérons (éclaireurs de Wavre)
- **Date de validation par le client :** non validé à ce jour, à compléter après relecture par le client

### Historique des versions

| Version | Date | Modifications |
|---|---|---|
| 0.1 | 18/10/2026 | Première version, rédigée à partir de la première série d’échanges avec le client (voir [annexe A](#annexe-a)). |
| 0.2 | 02/11/2026 | Intégration de la deuxième série d’échanges (voir [annexe A.2](#annexe-a-2)) : créneaux de 20 minutes ([RM-06](#rm-06)), heure de fin du jeu ([RM-07](#rm-07)), postes duels ([RM-03](#rm-03) réécrite), poste d’attente ([RM-08](#rm-08)), correction d’un score ([EF-04.5](#ef-04-5)), détection d’un planning impossible ([EF-02.7](#ef-02-7)), fonctionnalité optionnelle [F-07](#f-07). Questions ouvertes mises à jour (QO-01, QO-03 et QO-04 résolues ; QO-06 à QO-14 ajoutées). Critères d’acceptation et maquette recalculés sur des créneaux de 20 minutes. Correction de la section [Périmètre](#perimetre) (exclusion des données des jeunes désormais confirmée) et des échéances (date de « Barbe-Grise »). |
| 0.3 | 12/11/2026 | Mise en cohérence avec la modélisation et le code : MVP redéfini à [F-01](#f-01) et [F-02](#f-02) (sans les postes duels) ; noms d’équipes et de postes uniques ([EF-01.1](#ef-01-1), [EF-01.2](#ef-01-2)) ; score encodable dès le début du créneau ([EF-04.1](#ef-04-1)) ; critère d’acceptation d’[EF-02.6](#ef-02-6) rendu réalisable ; animateurs retirés des acteurs (section 2.2) ; questions [QO-15](#qo-15) et [QO-16](#qo-16) ajoutées ; [F-03](#f-03), [F-04](#f-04) et [F-05](#f-05) réalisées à l’itération 2 (section [3.1](#exigences), [échéances](#livrables-et-planning)). Ce qui est réalisé figure sur la page [Application](Application). |
| 0.4 | 24/11/2026 | Mise à jour du statut des échéances (section [6.2](#livrables-et-planning)) : F-03 et F-04 codées mais pas encore commitées, GUI pas commencée. |
| 0.5 | 01/12/2026 | Mise à jour du statut des échéances (section [6.2](#livrables-et-planning)) : MVP et démonstration du 16/11 réalisés, spécifications toutes dans le code, tests unitaires en cours, première version de la GUI. |
| 0.6 | 01/12/2026 | Correction du statut des démonstrations (sections [3.1](#exigences) et [6.2](#livrables-et-planning)) : démonstration du MVP le mardi 03/11/2026 ; la démonstration intermédiaire prévue le 16/11/2026 n’a pas eu lieu, F-03 à F-05 et la GUI seront présentées en semaine 12 (page [Comptes-rendus des démos](Comptes-rendus-des-d%C3%A9mos)). |

### Déclaration d’usage de l’IA

| Outil | Usage |
|---|---|
| Claude Opus 5.5 (Anthropic) | Reformulations demandées par l’équipe et mise en forme du wiki GitHub. |
| Claude Opus 5.5 (Anthropic), via claude.ai | Analyse critique du cahier des charges et des échanges avec le client, rédaction des questions de la deuxième série d’échanges, proposition et rédaction de modifications. |
| Claude Opus 5.5 (Anthropic), via Claude Code | Mise en cohérence du cahier des charges avec le code (MVP puis itération 2) et avec la modélisation. |

## Conventions d’identification

Chaque élément du document reçoit un identifiant unique, utilisé partout (exigences, tests, recette, suivi des anomalies). Dans ce document, chaque identifiant cité est un lien vers sa définition. Un identifiant n’est jamais réattribué : une règle ou une exigence modifiée garde son identifiant, et les modifications sont tracées dans l’historique des versions.

| Élément | Format | Exemple |
|---|---|---|
| Objectif | O-xx | O-01 |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |
| Contrainte / Question ouverte | C-xx / QO-xx | C-01 / QO-03 |

---

## Sommaire

1. [Contexte](#contexte)
2. [Description générale](#description-generale)
3. [Exigences](#exigences)
    - [F-01 : Préparer un grand jeu](#f-01)
    - [F-02 : Établir la rotation des équipes](#f-02)
    - [F-03 : Suivre le déroulement du jeu en direct](#f-03)
    - [F-04 : Encoder et corriger le score d'une équipe](#f-04)
    - [F-05 : Consulter le classement](#f-05)
    - [F-06 : Gérer un imprévu](#f-06)
    - [F-07 : Masquer le classement en fin de jeu](#f-07)
4. [Contraintes](#contraintes)
5. [Budget](#budget)
6. [Livrables et planning](#livrables-et-planning)
7. [Validation du projet](#validation)
8. [Maintenance](#maintenance)
9. [Questions ouvertes](#questions-ouvertes)
10. [Glossaire](#glossaire)
- [Annexe A : Synthèse des échanges avec le client](#annexe-a)
- [Annexe B : Maquette de l'écran de suivi](#annexe-b)

---

<a id="contexte"></a>

## 1. Contexte

### 1.1. Présentation du client

Les Hérons sont une unité d’éclaireurs de Wavre, qui compte une trentaine de jeunes et une dizaine d’animateurs. Antoine Dewez, surnommé « Fennec », en est le chef de troupe. Il organise notamment les grands jeux : des après-midis dans les bois (en général de 14h00 à 18h00), construits autour d’un scénario, où des équipes de jeunes tournent entre une dizaine de postes. Chaque poste propose une épreuve, sportive ou de réflexion, tenue par un animateur ; certaines épreuves sont des duels entre deux équipes. À 17h30, toutes les équipes reviennent au QG pour une énigme finale, puis le classement est annoncé au feu de camp. Fennec conçoit le contenu des épreuves avec son staff.

### 1.2. Présentation du projet

**Situation actuelle.** Fennec prépare la rotation chez lui, sur une feuille quadrillée (postes en colonnes, équipes en lignes, flèches pour les déplacements). Le jour du jeu, chaque animateur note le score de son épreuve sur une feuille et l’annonce à Fennec par talkie-walkie ; depuis le QG, Fennec les note puis les additionne à la main. Les équipes en surnombre par rapport aux postes passent par un poste d’attente au QG.

**Problèmes posés.**

- La rotation papier est fragile : si une équipe est en retard ou si un poste ferme, tout le tableau est à refaire.
- Lors d’un grand jeu de l’année dernière, deux équipes se sont retrouvées au même poste en même temps, une autre a attendu vingt minutes, et le classement est sorti avec une heure de retard.
- Lors d’un autre jeu, une équipe a mis quinze minutes à trouver un poste situé à cinq minutes du précédent : le poste a dû être fermé, l’équipe a passé son tour, et tout le planning suivant s’en est trouvé décalé.
- Les scores sont additionnés à la main, ce qui retarde le classement final ; les erreurs de compréhension par talkie (« le talkie qui grésille ») obligent à corriger les scores sur papier.
- Fennec souhaite pouvoir suivre le déroulement du jeu en direct depuis le QG, ce qu’il ne peut pas faire aujourd’hui.

**Parties prenantes.**

| Partie prenante | Rôle dans le projet |
|---|---|
| Fennec (Antoine Dewez) | Client ; seul utilisateur de l’outil, au QG. |
| Équipe étudiante (4 auteurs) | Prestataire : analyse, conception et réalisation de l’outil. Liée contractuellement au client par le présent cahier des charges. |
| Animateurs | Tiennent les postes, notent les scores et les annoncent à Fennec par talkie-walkie. N’utilisent pas l’outil. |
| Jeunes (équipes de 4 à 6) | Participants au jeu. N’utilisent pas l’outil. |
| Staff de Fennec | Conçoit avec lui le contenu des épreuves (hors projet). |

**Grandes lignes du projet.** Un outil installé sur l’ordinateur portable du QG, sans connexion Internet, qui permet de préparer la rotation des équipes, de suivre le jeu en direct, de réorganiser la suite quand un imprévu survient, et d’obtenir un classement calculé automatiquement.

### 1.3. Objectifs du projet

| ID | Objectif | Mesure de réussite | Plus-value pour le client |
|---|---|---|---|
| <a id="o-01"></a>**O-01** | Supprimer les collisions entre équipes | Nombre de cas où un poste reçoit, sur un même créneau, plus d’équipes que sa capacité ([RM-03](#rm-03)) : 0 (au dernier jeu concerné : au moins 1). | Plus de bousculade ni de temps d’attente causés par la rotation. |
| <a id="o-02"></a>**O-02** | Obtenir le classement sans calcul manuel et sans retard | Aucune addition manuelle ; classement disponible immédiatement dès le dernier score encodé (au jeu concerné : 1 h de retard). | Classement annoncé à temps ; fin des erreurs de calcul à la main. |
| <a id="o-03"></a>**O-03** | Réorganiser la suite du jeu après un imprévu sans refaire le tableau à la main | Après la fermeture d’un poste ou le décalage d’une équipe, le planning des épreuves restantes est recalculé à partir de la seule indication de Fennec, épreuves jouées inchangées. | Gain de temps et de sérénité quand un imprévu survient. |
| <a id="o-04"></a>**O-04** | Suivre le jeu en direct depuis le QG | À tout moment du jeu, le poste actuel et le poste suivant de chaque équipe (y compris le poste d’attente) sont affichés. | Vue d’ensemble permanente, sans quitter le QG. |

**Risques en cas de non-réalisation.** Les collisions, les temps d’attente et le retard du classement observés lors des jeux précédents risquent de se reproduire. **Alternative :** poursuivre avec la feuille quadrillée et le calcul manuel.

---

<a id="description-generale"></a>

## 2. Description générale

### 2.1. Vue d’ensemble du produit et de son environnement

L’outil est utilisé par Fennec seul, au QG, sur un ordinateur portable alimenté par batterie et sans Internet. Les animateurs ne l’utilisent pas : ils lui communiquent les scores par talkie-walkie, et Fennec les encode. Aucun système existant n’est à connecter.

### 2.2. Profils utilisateurs (acteurs)

| Acteur | Qui, attentes et particularités |
|---|---|
| Fennec (utilisateur unique) | Chef de troupe et organisateur des grands jeux. Il attend un tableau qui se met à jour tout seul, une rotation qui se refait quand un imprévu survient, un classement automatique et la possibilité de corriger un score mal compris. Il travaille au QG pendant le jeu, en recevant les scores par talkie-walkie : l’outil doit donc pouvoir être manipulé rapidement. Il utilise surtout l’ordinateur pour le planning et souhaite l’outil le plus simple et direct possible (« qu’on clique, qu’on encode, et que ça tourne »). |

Les animateurs ne sont pas des acteurs : ils n’utilisent pas l’outil et communiquent avec Fennec par talkie-walkie. Ils figurent parmi les [parties prenantes](#contexte).

<a id="perimetre"></a>

### 2.3. Périmètre

**Inclus :** la préparation d’un grand jeu (équipes, postes simples et duels, heures de début et de fin), l’établissement de la rotation (y compris le poste d’attente), le suivi en direct, l’encodage et la correction des scores, le classement automatique, ainsi que la fermeture d’un poste et le décalage d’une équipe avec recalcul de la suite du planning ([F-01](#f-01) à [F-06](#f-06)). La fonctionnalité optionnelle [F-07](#f-07) est incluse sous réserve de [QO-11](#qo-11).

**Explicitement exclu :**

| Exclusion | Précision | Validation par le client |
|---|---|---|
| Communication avec les animateurs et les jeunes | Elle reste assurée par talkie-walkie ; aucune application de communication. | Confirmée explicitement par Fennec (première série d’échanges). |
| Création du contenu des épreuves et du scénario | Assurée par Fennec et son staff ; l’outil n’a pas à les créer. | Confirmée explicitement par Fennec (première série d’échanges). |
| Gestion des inscriptions et des fiches des jeunes | L’outil ne gère que les noms ou numéros des équipes, aucune donnée personnelle de jeune (noms, inscriptions, fiches santé). Ces fiches restent gérées sur papier par les animateurs. | Confirmée explicitement par Fennec (deuxième série d’échanges). |

### 2.4. Règles métier

Les règles ci-dessous concernent plusieurs fonctionnalités ; chacune n’est décrite qu’ici.

| ID | Règle | Source |
|---|---|---|
| <a id="rm-01"></a>**RM-01** | Une épreuve dure 15 minutes. | Client |
| <a id="rm-02"></a>**RM-02** | Une épreuve rapporte à l’équipe un score de 0 à 10 points. | Client ; notation des duels : [QO-09](#qo-09) |
| <a id="rm-03"></a>**RM-03** | Sur un même créneau, un poste simple accueille au plus une équipe ; un poste duel accueille exactement deux équipes ou aucune. | Client (deuxième série d’échanges) |
| <a id="rm-04"></a>**RM-04** | Le total d’une équipe est la somme de ses scores ; le classement range les équipes du plus grand au plus petit total. | Client ; départage des égalités : [QO-02](#qo-02) |
| <a id="rm-05"></a>**RM-05** | Les épreuves déjà jouées ne sont jamais modifiées par une réorganisation du planning. | Client |
| <a id="rm-06"></a>**RM-06** | Le jeu est découpé en créneaux de 20 minutes, comprenant l’épreuve ([RM-01](#rm-01)) et le déplacement vers le poste suivant. | Client ; à confirmer ([QO-06](#qo-06)) |
| <a id="rm-07"></a>**RM-07** | Le premier créneau commence à l’heure de début du jeu ; les créneaux se suivent sans interruption ; le dernier créneau se termine au plus tard à l’heure de fin (17h30 habituellement, retour au QG pour l’énigme finale). | Client |
| <a id="rm-08"></a>**RM-08** | Le poste d’attente, situé au QG, accueille les équipes qui n’ont pas de poste sur un créneau. Il ne rapporte aucun point, et chaque équipe y passe au plus une fois par jeu. | Client ; capacité : [QO-13](#qo-13) |
| <a id="rm-09"></a>**RM-09** | Une équipe ne passe pas forcément par tous les postes. Elle ne repasse jamais par un poste qu’elle a déjà fait. | Première phrase : client. Seconde phrase : hypothèse de l’équipe, à confirmer ([QO-07](#qo-07)) |
| <a id="rm-10"></a>**RM-10** | Un score encodé peut être corrigé ; seule la dernière valeur encodée est prise en compte. | Client |

### 2.5. Données

Les données sont décrites telles que le client les voit. Aucune donnée personnelle de jeune n’est gérée. La durée de conservation n’a pas été précisée par le client.

| Donnée | Contenu | Volume | Origine | Conservation | Opérations (acteur, fonctionnalité) |
|---|---|---|---|---|---|
| <a id="d-01"></a>**D-01** Équipe | Nom ou numéro de l’équipe. | 6 à 12 par jeu | Encodée par Fennec avant le jeu. | Non précisée | Créer (Fennec, [F-01](#f-01)) ; consulter (Fennec, [F-02](#f-02), [F-03](#f-03), [F-05](#f-05)). |
| <a id="d-02"></a>**D-02** Poste | Nom ou numéro du poste ; type : simple, duel ou attente ([RM-03](#rm-03), [RM-08](#rm-08)) ; état ouvert ou fermé. | Environ 10 par jeu, plus un poste d’attente | Encodé par Fennec avant le jeu ; le poste d’attente est créé par le système. | Non précisée | Créer (Fennec, [F-01](#f-01)) ; fermer (Fennec, [F-06](#f-06)) ; consulter (Fennec, [F-02](#f-02), [F-03](#f-03)). |
| <a id="d-03"></a>**D-03** Passage | Présence d’une équipe ([D-01](#d-01)) à un poste ([D-02](#d-02)) sur un créneau de 20 minutes ([RM-06](#rm-06)) ; état : à venir, en cours ou jouée ([QO-08](#qo-08)). Un duel correspond à deux passages au même poste sur le même créneau. | Au plus une par équipe et par créneau, soit environ 120 par jeu (12 équipes, 10 créneaux) | Établi par le système, puis recalculé en cas d’imprévu. | Non précisée | Établir (système, [F-02](#f-02)) ; consulter (Fennec, [F-03](#f-03)) ; réorganiser (système sur demande de Fennec, [F-06](#f-06)). |
| <a id="d-04"></a>**D-04** Score | Valeur de 0 à 10 ([RM-02](#rm-02)) liée à un passage ([D-03](#d-03)) à un poste simple ou duel. | Au plus un par passage joué | Annoncé par l’animateur par talkie-walkie, encodé par Fennec. | Non précisée | Encoder, corriger (Fennec, [F-04](#f-04)) ; consulter (Fennec, [F-05](#f-05)). |
| <a id="d-05"></a>**D-05** Classement | Pour chaque équipe : total des scores ([RM-04](#rm-04)) et rang. | Une ligne par équipe | Calculé par le système. | Non précisée | Consulter (Fennec, [F-05](#f-05)) ; masquer (Fennec, [F-07](#f-07)). |
| <a id="d-06"></a>**D-06** Grand jeu | Nom du jeu ; heure de début ; heure de fin ([RM-07](#rm-07)). | Un jeu à la fois | Encodé par Fennec avant le jeu. | Non précisée | Créer, consulter (Fennec, [F-01](#f-01)). |

---

<a id="exigences"></a>

## 3. Exigences

### 3.1. Exigences fonctionnelles

**Vue d’ensemble.** Priorités : indispensable, souhaitable, optionnelle. Les fonctionnalités F-01 à F-06 découlent de besoins exprimés par le client ; F-07 découle d’une proposition de l’équipe accueillie favorablement par le client. Les points restant à clarifier figurent dans les [questions ouvertes](#questions-ouvertes).

| ID | Fonctionnalité | Acteur(s) | Priorité | MVP | Réalisée |
|---|---|---|---|---|---|
| [F-01](#f-01) | Préparer un grand jeu (équipes, postes, heures de début et de fin) | Fennec | Indispensable | Oui | MVP (S7) ; EF-01.8 à l’itération 2 |
| [F-02](#f-02) | Établir la rotation des équipes entre les postes | Fennec | Indispensable | Oui, sans les postes duels | MVP (S7), sans les postes duels |
| [F-03](#f-03) | Suivre le déroulement du jeu en direct | Fennec | Indispensable | Non | Itération 2 (S9), sans le rafraîchissement automatique (EF-03.4) |
| [F-04](#f-04) | Encoder et corriger le score d’une équipe | Fennec | Indispensable | Non | Itération 2 (S9) |
| [F-05](#f-05) | Consulter le classement | Fennec | Indispensable | Non | Itération 2 (S9) |
| [F-06](#f-06) | Gérer un imprévu : fermer un poste ou décaler une équipe | Fennec | Indispensable | Non (itération suivante) | Non |
| [F-07](#f-07) | Masquer le classement en fin de jeu | Fennec | Optionnelle | Non | Non |

#### Minimum Viable Product (MVP) : F-01 et F-02

Ce premier produit permet à Fennec de préparer un jeu et d’obtenir une rotation sans collision, qu’il peut consulter par équipe ou par poste et imprimer avant le jeu. Il répond ainsi à l’objectif [O-01](#o-01) et reste cohérent : un jeu complet peut se dérouler avec lui, les scores et le classement restant gérés sur papier comme aujourd’hui.

Dans le MVP, la rotation ([F-02](#f-02)) gère les postes simples et le poste d’attente ; les postes duels ([EF-01.7](#ef-01-7), [EF-02.4](#ef-02-4)) sont ajoutés à l’itération suivante, car ils compliquent sensiblement l’algorithme de rotation et dépendent d’une question encore ouverte ([QO-09](#qo-09)). En attendant, un duel peut être encodé comme poste simple.

Le suivi en direct ([F-03](#f-03)), l’encodage et la correction des scores ([F-04](#f-04)) et le classement ([F-05](#f-05)) ne font pas partie du MVP : ils sont réalisés à l’itération 2, présentée au client à la démonstration de la semaine 12, et répondent aux objectifs [O-02](#o-02) et [O-04](#o-04). [F-06](#f-06), dont le recalcul du planning est la partie la plus complexe, vient également à l’itération suivante ; en attendant, Fennec gère manuellement les imprévus. Ce découpage permet une démonstration rapide à Fennec pour vérifier que la rotation répond à son besoin.

Ce que fait l’application, le statut de chaque exigence et ses limites connues figurent sur la page [Application](Application).

---

<a id="f-01"></a>

### F-01 : Préparer un grand jeu

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

Avant le jeu, Fennec encode le nom du jeu, les équipes participantes, les postes (en précisant pour chacun s’il s’agit d’un poste simple ou d’un duel) et les heures de début et de fin.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-01-1"></a>**EF-01.1** | Le système permet à Fennec d’encoder les équipes d’un grand jeu, chacune sous un nom unique, sans tenir compte des majuscules ([D-01](#d-01)). |
| <a id="ef-01-2"></a>**EF-01.2** | Le système permet à Fennec d’encoder les postes d’un grand jeu, chacun sous un nom unique, sans tenir compte des majuscules ([D-02](#d-02)). |
| <a id="ef-01-3"></a>**EF-01.3** | Le système permet à Fennec d’indiquer l’heure de début du jeu ([D-06](#d-06)). |
| <a id="ef-01-4"></a>**EF-01.4** | Le système permet à Fennec de donner un nom au grand jeu ([D-06](#d-06)). |
| <a id="ef-01-5"></a>**EF-01.5** | Le système permet de gérer au moins 12 équipes dans un même jeu ([D-01](#d-01)). |
| <a id="ef-01-6"></a>**EF-01.6** | Le système permet de gérer au moins 12 postes dans un même jeu ([D-02](#d-02)). |
| <a id="ef-01-7"></a>**EF-01.7** | Le système permet à Fennec d’indiquer, pour chaque poste, s’il s’agit d’un poste simple ou d’un duel ([RM-03](#rm-03), [D-02](#d-02)). |
| <a id="ef-01-8"></a>**EF-01.8** | Le système permet à Fennec d’indiquer l’heure de fin du jeu, proposée par défaut à 17h30 ([RM-07](#rm-07), [D-06](#d-06)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-01.1](#ef-01-1) | Fennec encode 8 équipes. | Les 8 équipes figurent dans la liste, chacune une seule fois. |
| [EF-01.1](#ef-01-1) | Fennec encode l’équipe « Loups », puis « loups ». | Le second nom est refusé avec un message ; la liste ne contient qu’une équipe « Loups ». |
| [EF-01.2](#ef-01-2) | Fennec encode 10 postes. | Les 10 postes figurent dans la liste, tous à l’état ouvert. |
| [EF-01.2](#ef-01-2) | Fennec encode deux fois le poste « Corde ». | Le second encodage est refusé avec un message ; la liste ne contient qu’un poste « Corde ». |
| [EF-01.3](#ef-01-3) | Fennec indique 14h00 comme heure de début. | 14h00 est l’heure du premier créneau du planning ([F-02](#f-02)). |
| [EF-01.4](#ef-01-4) | Fennec saisit le nom « La malédiction du capitaine Barbe-Grise ». | Ce nom est affiché sur l’écran de planning. |
| [EF-01.5](#ef-01-5) | Fennec encode 12 équipes. | Les 12 équipes sont acceptées sans erreur. |
| [EF-01.6](#ef-01-6) | Fennec encode 12 postes. | Les 12 postes sont acceptés sans erreur. |
| [EF-01.7](#ef-01-7) | Fennec encode le poste 3 comme duel et les autres comme postes simples. | Le poste 3 est affiché comme duel, les autres comme postes simples. |
| [EF-01.8](#ef-01-8) | Fennec crée un jeu sans modifier l’heure de fin. | L’heure de fin du jeu est 17h30. |

#### Données impliquées

Crée [D-01](#d-01), [D-02](#d-02) et [D-06](#d-06).

<a id="f-02"></a>

### F-02 : Établir la rotation des équipes

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui, sans les postes duels ([EF-02.4](#ef-02-4)).

#### Description

À partir des équipes, des postes et des heures de début et de fin, le système établit le planning des passages : le jeu est découpé en créneaux de 20 minutes ([RM-06](#rm-06), [RM-07](#rm-07)) ; à chaque créneau, chaque équipe est soit à un poste, soit au poste d’attente ([RM-08](#rm-08)), sans jamais dépasser la capacité d’un poste ([RM-03](#rm-03)). Si les contraintes ne permettent aucun planning (par exemple trop d’équipes pour trop peu de postes), le système en avertit Fennec. Fennec consulte ce planning avant le jeu.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-02-1"></a>**EF-02.1** | Le système attribue à chaque équipe, pour chaque créneau du jeu, soit un poste ouvert, soit le poste d’attente ([RM-06](#rm-06), [RM-08](#rm-08), [D-03](#d-03)). |
| <a id="ef-02-2"></a>**EF-02.2** | Le système n’attribue jamais un poste simple à plus d’une équipe sur un même créneau ([RM-03](#rm-03)). |
| <a id="ef-02-3"></a>**EF-02.3** | Le système permet à Fennec de consulter le planning complet avant le début du jeu ([D-03](#d-03)). |
| <a id="ef-02-4"></a>**EF-02.4** | Le système attribue à un poste duel exactement deux équipes ou aucune sur chaque créneau ([RM-03](#rm-03)). |
| <a id="ef-02-5"></a>**EF-02.5** | Le système n’attribue le poste d’attente qu’une seule fois au plus à chaque équipe ([RM-08](#rm-08)). |
| <a id="ef-02-6"></a>**EF-02.6** | Le système ne planifie aucun créneau se terminant après l’heure de fin du jeu ([RM-07](#rm-07)). |
| <a id="ef-02-7"></a>**EF-02.7** | Si aucun planning ne respecte les règles, le système en avertit Fennec et lui indique la cause (par exemple : nombre de passages au poste d’attente nécessaires supérieur au nombre d’équipes). |
| <a id="ef-02-8"></a>**EF-02.8** | Le système n’attribue jamais deux fois le même poste à une même équipe ([RM-09](#rm-09), sous réserve de [QO-07](#qo-07)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-02.1](#ef-02-1) | 6 équipes, 6 postes simples, début à 14h00, fin à 16h00. | Pour chacun des 6 créneaux (14h00, 14h20, 14h40, 15h00, 15h20, 15h40), chaque équipe a exactement un poste. |
| [EF-02.2](#ef-02-2) | Même planning que ci-dessus. | Aucun couple (poste simple, créneau) n’est attribué à deux équipes. |
| [EF-02.3](#ef-02-3) | Le planning est établi et le jeu n’a pas commencé. | Fennec voit, pour chaque équipe, tous ses passages avec le poste et l’heure. |
| [EF-02.4](#ef-02-4) | 4 équipes, 1 poste duel et 2 postes simples, début à 14h00, fin à 15h00. | Sur chacun des 3 créneaux, le poste duel a exactement deux équipes ou aucune. |
| [EF-02.5](#ef-02-5) | 7 équipes, 6 postes simples, début à 14h00, fin à 16h20 (7 créneaux). | Sur chaque créneau, une équipe est au poste d’attente ; chaque équipe y passe exactement une fois. |
| [EF-02.6](#ef-02-6) | 10 équipes, 10 postes simples, début à 14h00, fin à 17h30. | Le planning compte 10 créneaux ; le dernier va de 17h00 à 17h20, aucun ne se termine après 17h30. |
| [EF-02.7](#ef-02-7) | 12 équipes, 10 postes simples, début à 14h00, fin à 17h30 (10 créneaux, donc 20 passages au poste d’attente nécessaires pour 12 équipes). | Aucun planning n’est produit ; un message explique que le nombre de postes est insuffisant pour le nombre d’équipes. |
| [EF-02.8](#ef-02-8) | Même planning que pour [EF-02.1](#ef-02-1). | Aucune équipe n’a deux passages au même poste. |

#### Données impliquées

Lit [D-01](#d-01), [D-02](#d-02) et [D-06](#d-06) ; crée [D-03](#d-03).

<a id="f-03"></a>

### F-03 : Suivre le déroulement du jeu en direct

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Non ; réalisée à l’itération 2.

#### Description

Pendant le jeu, Fennec voit en permanence où se trouve chaque équipe (poste ou poste d’attente), où elle ira ensuite, et quelles épreuves sont jouées, en cours ou à venir.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-03-1"></a>**EF-03.1** | Le système affiche à Fennec le poste actuel de chaque équipe ([D-03](#d-03)). |
| <a id="ef-03-2"></a>**EF-03.2** | Le système affiche à Fennec le prochain poste de chaque équipe ([D-03](#d-03)). |
| <a id="ef-03-3"></a>**EF-03.3** | Le système distingue les épreuves jouées, en cours et à venir ([D-03](#d-03), [QO-08](#qo-08)). |
| <a id="ef-03-4"></a>**EF-03.4** | Le système met l’affichage à jour au fil de l’heure, sans action de Fennec. |
| <a id="ef-03-5"></a>**EF-03.5** | Le système indique clairement quand une équipe est, ou sera, au poste d’attente ([RM-08](#rm-08)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-03.1](#ef-03-1) | Il est 14h25 ; l’équipe 1 est prévue au poste 2 de 14h20 à 14h40. | L’écran indique le poste 2 comme poste actuel de l’équipe 1. |
| [EF-03.2](#ef-03-2) | Même situation ; l’équipe 1 est prévue au poste 3 à 14h40. | L’écran indique le poste 3 comme poste suivant de l’équipe 1. |
| [EF-03.3](#ef-03-3) | Même situation. | L’épreuve de 14h00 est affichée comme jouée, celle de 14h20 comme en cours, celle de 14h40 comme à venir. |
| [EF-03.4](#ef-03-4) | Il est 14h39, puis l’horloge passe à 14h40. | L’écran passe au créneau suivant sans aucune action de Fennec. |
| [EF-03.5](#ef-03-5) | L’équipe 7 est prévue au poste d’attente de 14h40 à 15h00 ; il est 14h45. | L’écran indique « poste d’attente (QG) » comme position actuelle de l’équipe 7. |

#### Données impliquées

Lit [D-01](#d-01), [D-02](#d-02) et [D-03](#d-03).

#### Maquette

Voir l'[annexe B](#annexe-b) (écran de suivi).

<a id="f-04"></a>

### F-04 : Encoder et corriger le score d’une équipe

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Non ; réalisée à l’itération 2.

#### Description

Quand une animatrice ou un animateur annonce un score par talkie-walkie, Fennec l’encode pour l’équipe et l’épreuve concernées. Le score est compris entre 0 et 10 ([RM-02](#rm-02)). Si Fennec a mal compris un score (« le talkie qui grésille »), il peut le corriger directement dans l’outil ([RM-10](#rm-10)). Le passage au poste d’attente ne donne lieu à aucun score ([RM-08](#rm-08)).

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-04-1"></a>**EF-04.1** | Le système permet à Fennec d’encoder le score d’une équipe pour une épreuve dont le créneau a commencé ([D-04](#d-04)). |
| <a id="ef-04-2"></a>**EF-04.2** | Le système refuse un score inférieur à 0 ([RM-02](#rm-02)). |
| <a id="ef-04-3"></a>**EF-04.3** | Le système refuse un score supérieur à 10 ([RM-02](#rm-02)). |
| <a id="ef-04-4"></a>**EF-04.4** | Le système n’enregistre qu’un seul score par épreuve d’une équipe : un nouvel encodage pour une épreuve déjà notée ne crée pas de second score ([D-04](#d-04)). |
| <a id="ef-04-5"></a>**EF-04.5** | Le système permet à Fennec de corriger un score déjà encodé, avec les mêmes contrôles de plage ([RM-10](#rm-10), [EF-04.2](#ef-04-2), [EF-04.3](#ef-04-3)). |
| <a id="ef-04-6"></a>**EF-04.6** | Le système ne permet pas d’encoder un score pour un passage au poste d’attente ([RM-08](#rm-08)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-04.1](#ef-04-1) | L’équipe 3 a joué au poste 2 à 14h20 ; Fennec encode 7. | Le score 7 est enregistré pour cette équipe et cette épreuve. |
| [EF-04.2](#ef-04-2) | Fennec encode -1, puis 0. | -1 est refusé avec un message rappelant la plage de 0 à 10 ; 0 est accepté. |
| [EF-04.3](#ef-04-3) | Fennec encode 11, puis 10. | 11 est refusé avec un message rappelant la plage de 0 à 10 ; 10 est accepté. |
| [EF-04.4](#ef-04-4) | Un score de 7 est déjà encodé pour cette épreuve ; Fennec tente d’en encoder un second. | Aucun second score n’est créé ; le système affiche le score déjà enregistré (7) et propose de le corriger. |
| [EF-04.5](#ef-04-5) | Fennec a encodé 3 pour l’équipe 3 au poste 2 au lieu de 8 ; il corrige en 8. | Le score de cette épreuve vaut 8 ; le 3 n’apparaît plus nulle part ; le total de l’équipe est recalculé. |
| [EF-04.6](#ef-04-6) | L’équipe 7 était au poste d’attente de 14h40 à 15h00. | Aucun encodage de score n’est proposé pour ce passage. |

#### Données impliquées

Lit [D-03](#d-03) ; crée et modifie [D-04](#d-04).

<a id="f-05"></a>

### F-05 : Consulter le classement

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Non ; réalisée à l’itération 2.

#### Description

Le système calcule le total de chaque équipe et affiche le classement, mis à jour à chaque score encodé ou corrigé, sans calcul manuel ([RM-04](#rm-04)). Le classement final est disponible dès que le dernier score est encodé.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-05-1"></a>**EF-05.1** | Le système calcule le total des scores de chaque équipe ([RM-04](#rm-04), [D-05](#d-05)). |
| <a id="ef-05-2"></a>**EF-05.2** | Le système affiche les équipes classées du plus grand au plus petit total ([RM-04](#rm-04)). |
| <a id="ef-05-3"></a>**EF-05.3** | Le système met le classement à jour dès qu’un score est encodé ou corrigé ([F-04](#f-04)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-05.1](#ef-05-1) | L’équipe A a obtenu 7 et 8 ; l’équipe B a obtenu 9 et 4. | Les totaux affichés sont 15 pour A et 13 pour B. |
| [EF-05.2](#ef-05-2) | Même situation. | A est affichée en première position et B en deuxième. |
| [EF-05.3](#ef-05-3) | B obtient 10 à une nouvelle épreuve (total 23) et Fennec l’encode. | B apparaît en première position, sans action supplémentaire de Fennec. |
| [EF-05.3](#ef-05-3) | Fennec corrige le 4 de l’équipe B en 1 (total 20, A totalisant 15). | Le total de B passe à 20 sans action supplémentaire de Fennec. |

#### Données impliquées

Lit [D-01](#d-01) et [D-04](#d-04) ; calcule [D-05](#d-05).

#### Maquette

Voir l'[annexe B](#annexe-b) (écran de suivi).

<a id="f-06"></a>

### F-06 : Gérer un imprévu

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Non (itération suivante).

#### Description

Quand un poste doit fermer (par exemple parce qu’un animateur est malade) ou qu’une équipe est en retard (par exemple parce qu’elle s’est perdue et arrive avec vingt minutes de retard), Fennec l’indique au système depuis le QG. Le système recalcule alors le planning des épreuves non encore jouées, sans toucher à ce qui s’est déjà joué ([RM-05](#rm-05)) et en respectant les mêmes règles que le planning initial ([RM-03](#rm-03), [RM-06](#rm-06) à [RM-09](#rm-09)).

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-06-1"></a>**EF-06.1** | Le système permet à Fennec de fermer un poste en cours de jeu ([D-02](#d-02)). |
| <a id="ef-06-2"></a>**EF-06.2** | Le système permet à Fennec de décaler une équipe en retard ([D-03](#d-03), [QO-05](#qo-05)). |
| <a id="ef-06-3"></a>**EF-06.3** | Après la fermeture d’un poste, le système recalcule le planning des épreuves non encore jouées ([D-03](#d-03)). |
| <a id="ef-06-4"></a>**EF-06.4** | Après le décalage d’une équipe, le système recalcule le planning des épreuves non encore jouées ([D-03](#d-03)). |
| <a id="ef-06-5"></a>**EF-06.5** | Le système ne modifie aucune épreuve déjà jouée, ni aucun score, lors d’un recalcul ([RM-05](#rm-05)). |
| <a id="ef-06-6"></a>**EF-06.6** | Le planning recalculé respecte les mêmes règles que le planning initial ([EF-02.2](#ef-02-2), [EF-02.4](#ef-02-4) à [EF-02.8](#ef-02-8)). |
| <a id="ef-06-7"></a>**EF-06.7** | Le système n’attribue aucune épreuve à venir à un poste fermé ([D-02](#d-02)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-06.1](#ef-06-1) | Il est 14h45 ; Fennec ferme le poste 4. | Le poste 4 est affiché comme fermé. |
| [EF-06.2](#ef-06-2) | Fennec indique que l’équipe 5 est en retard. | L’équipe 5 est affichée comme décalée (modalités précises : [QO-05](#qo-05)). |
| [EF-06.3](#ef-06-3) | Le poste 4 vient d’être fermé. | Chaque équipe a un nouveau planning pour les créneaux restants, sans le poste 4. |
| [EF-06.4](#ef-06-4) | L’équipe 5 vient d’être décalée. | Les épreuves à venir sont recalculées en tenant compte du retard de l’équipe 5. |
| [EF-06.5](#ef-06-5) | Quatre épreuves sont jouées, avec leurs scores, avant l’imprévu. | Après le recalcul, ces épreuves et ces scores sont identiques. |
| [EF-06.6](#ef-06-6) | Un planning vient d’être recalculé. | Aucun poste ne dépasse sa capacité sur un créneau ; aucune équipe ne passe deux fois au poste d’attente. |
| [EF-06.7](#ef-06-7) | Le poste 4 est fermé. | Aucune épreuve à venir n’est attribuée au poste 4. |

#### Données impliquées

Consulte [D-01](#d-01) et [D-04](#d-04) (scores conservés) ; met à jour [D-02](#d-02) (fermeture) et [D-03](#d-03) (nouveau planning).

<a id="f-07"></a>

### F-07 : Masquer le classement en fin de jeu

**Acteur(s) :** Fennec. **Priorité :** Optionnelle. **MVP :** Non.

#### Description

Pour préserver le suspense jusqu’à l’annonce au feu de camp, Fennec peut masquer l’affichage du classement à partir d’un moment qu’il choisit (par exemple en fin de jeu). Le classement continue d’être calculé et peut être réaffiché à tout moment. Cette fonctionnalité est une proposition de l’équipe, accueillie favorablement par le client (« ça peut aussi marcher »). Son intérêt dépend de qui peut voir l’écran du QG ([QO-11](#qo-11)) : elle est à confirmer avant d’être développée.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-07-1"></a>**EF-07.1** | Le système permet à Fennec de masquer et de réafficher le classement ([D-05](#d-05)). |
| <a id="ef-07-2"></a>**EF-07.2** | Le système continue de calculer le classement pendant qu’il est masqué ([RM-04](#rm-04)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-07.1](#ef-07-1) | Fennec masque le classement à 17h00, puis le réaffiche à 17h30. | Le classement n’est pas visible entre 17h00 et 17h30, puis l’est de nouveau. |
| [EF-07.2](#ef-07-2) | Fennec encode deux scores pendant que le classement est masqué, puis le réaffiche. | Le classement réaffiché tient compte des deux scores. |

#### Données impliquées

Lit [D-05](#d-05).

---

### 3.2. Exigences non fonctionnelles

Les valeurs chiffrées de [ENF-02](#enf-02), [ENF-03](#enf-03) et [ENF-05](#enf-05) sont des propositions de l’équipe. Consulté, le client s’en remet à l’équipe pour ces valeurs ; il insiste sur un outil simple et direct. Elles sont donc retenues.

| ID | Exigence | Vérification |
|---|---|---|
| <a id="enf-01"></a>**ENF-01** | Le système doit fonctionner sans connexion Internet pour toutes les fonctionnalités ([F-01](#f-01) à [F-07](#f-07)). | Connexion désactivée sur l’ordinateur : exécution d’un jeu de test complet (préparation, rotation, scores, classement, imprévu). |
| <a id="enf-02"></a>**ENF-02** | Le système doit afficher le classement mis à jour en moins de 2 secondes après l’encodage ou la correction d’un score (12 équipes). | Mesure du délai sur 20 encodages. |
| <a id="enf-03"></a>**ENF-03** | Le système doit établir ou recalculer le planning en moins de 5 secondes (12 équipes, 12 postes, 10 créneaux). | Mesure du délai sur 10 plannings établis et 10 imprévus simulés. |
| <a id="enf-04"></a>**ENF-04** | Le système ne doit perdre aucune donnée encodée en cas d’arrêt brutal de l’ordinateur (par exemple batterie vide). | Arrêt brutal pendant un jeu de test, puis relance : équipes, postes, planning et scores sont présents. |
| <a id="enf-05"></a>**ENF-05** | Une personne non informaticienne doit pouvoir encoder ou corriger un score en moins de 30 secondes, sans aide extérieure. | Test avec 3 personnes extérieures à l’équipe, chronométrées. |

---

<a id="contraintes"></a>

## 4. Contraintes

| ID | Contrainte | Origine |
|---|---|---|
| <a id="c-01"></a>**C-01** | Aucune connexion Internet n’est disponible au QG. | Client |
| <a id="c-02"></a>**C-02** | L’outil tourne sur un ordinateur portable alimenté par batterie, utilisé au QG. | Client |
| <a id="c-03"></a>**C-03** | Fennec est l’unique utilisateur de l’outil. | Client |
| <a id="c-04"></a>**C-04** | Le projet est réalisé durant le premier quadrimestre (Q1) du cours. | Cadre pédagogique |
| <a id="c-05"></a>**C-05** | Le système est développé en Python. | Cadre pédagogique du cours |
| <a id="c-06"></a>**C-06** | Aucune donnée personnelle de jeune n’étant gérée, aucune exigence réglementaire spécifique (RGPD) n’est identifiée à ce stade. À réexaminer si les jeunes devaient être identifiés (voir les exclusions du [périmètre](#perimetre)). | Analyse de l’équipe |
| <a id="c-07"></a>**C-07** | Le MVP dispose uniquement d’une interface textuelle (TUI) ; une interface graphique (GUI) est ajoutée ensuite. Les deux interfaces s’appuient sur la même logique métier. | Cadre pédagogique du cours |

---

<a id="budget"></a>

## 5. Budget

Aucun budget financier n’a été communiqué par le client. Le projet est réalisé par quatre étudiants dans le cadre du cours, durant le premier quadrimestre. Le budget en heures de travail reste à préciser.

---

<a id="livrables-et-planning"></a>

## 6. Livrables et planning

### 6.1. Livrables

Livrables proposés par l’équipe, à confirmer lors de la validation :

- le cahier des charges validé par le client ;
- l’application (MVP puis version finale), installable sur l’ordinateur du QG et utilisable hors ligne ;
- le code source ;
- une documentation utilisateur destinée à Fennec.

### 6.2. Échéances

| Date | Échéance | Statut |
|---|---|---|
| 18/10/2026 | Remise du cahier des charges (première échéance du projet). | Réalisée |
| TP de la semaine 7 | Démonstration du MVP en TUI ([F-01](#f-01) et [F-02](#f-02)). | Réalisée le mardi 03/11/2026 ; compte-rendu sur la page [Comptes-rendus des démos](Comptes-rendus-des-d%C3%A9mos) |
| TP de la semaine 8 | Spécifications PRE/POST, 3 méthodes par étudiant (page [Spécifications](Sp%C3%A9cifications)). | Réalisée : rédigées le 12/11/2026 dans le wiki ; les 12 sont dans le code depuis le 01/12/2026 |
| 16/11/2026 | Première démonstration au client : nouvelles fonctionnalités TUI ([F-03](#f-03) à [F-05](#f-05)) et première ébauche de GUI. | Non réalisée (voir la page [Comptes-rendus des démos](Comptes-rendus-des-d%C3%A9mos)) ; [F-03](#f-03) à [F-05](#f-05) et l’interface graphique seront présentées en semaine 12 |
| TP de la semaine 11 | Tests unitaires, 3 par étudiant. | En cours au 01/12/2026 : tests de William et de Théo sur le dépôt, ceux d’Emilien et de Jason à faire (page [Validation](Validation)) |
| Semaine 12 | Deuxième démonstration au client (TUI et GUI fonctionnelles). | À venir ; GUI à corriger et à compléter (page [Application](Application#suite)) |
| Janvier 2027 | Version finale ([F-01](#f-01) à [F-06](#f-06), [F-07](#f-07) si confirmée) et défense. | Calendrier du cours |
| À déterminer | Prochain grand jeu du client. | Date inconnue ([QO-12](#qo-12)) |

Le grand jeu « La malédiction du capitaine Barbe-Grise » a eu lieu le 12/10/2026 (voir [annexe A.2](#annexe-a-2)) ; il sert de jeu d’exemple dans le MVP.

### 6.3. Retours vers le client

Une relecture et validation du présent cahier des charges, une première démonstration le 16/11/2026, une deuxième démonstration en semaine 12, puis une démonstration de la version finale. Chaque démonstration fait l’objet d’un compte-rendu.

---

<a id="validation"></a>

## 7. Validation du projet

- **Qui :** Fennec, en tant que client, valide la recette.
- **Quand :** à chaque démonstration, puis à la livraison de la version finale.
- **Sur quelle base :** les critères d’acceptation des [fiches de fonctionnalités](#exigences) ; les exigences non fonctionnelles sont vérifiées selon la colonne « Vérification » de la section [3.2](#exigences).
- **Suivi des anomalies :** toute anomalie est signalée par écrit en citant l’identifiant de l’exigence concernée (par exemple [EF-04.2](#ef-04-2)), puis suivie jusqu’à sa correction.

---

<a id="maintenance"></a>

## 8. Maintenance (optionnel)

Les modalités de correction des anomalies après livraison et de demande d’évolutions n’ont pas encore été discutées avec le client.

---

<a id="questions-ouvertes"></a>

## 9. Questions ouvertes

Ces points sont clarifiés avec le client au fil des échanges. Les questions résolues sont conservées pour la traçabilité.

| ID | Question | Statut | Parties impactées |
|---|---|---|---|
| <a id="qo-01"></a>**QO-01** | Dans quel délai maximal après le dernier score le classement final doit-il être disponible ? | **Résolue** : immédiatement, dès que le dernier score est encodé. | [O-02](#o-02), [F-05](#f-05), [ENF-02](#enf-02) |
| <a id="qo-02"></a>**QO-02** | Comment départager deux équipes à égalité de points ? | **Ouverte** : le client n’a pas de règle et attend une proposition (il évoque un bonus pour l’équipe « la plus rapide », inapplicable avec des créneaux fixes). Propositions de l’équipe : nombre de scores de 10, puis ex aequo. | [RM-04](#rm-04), [F-05](#f-05) |
| <a id="qo-03"></a>**QO-03** | Chaque équipe passe-t-elle par tous les postes ? Que faire s’il y a plus d’équipes que de postes ? | **Résolue** : non ; les équipes en surnombre vont au poste d’attente, une fois au plus. | [RM-08](#rm-08), [RM-09](#rm-09), [F-02](#f-02) |
| <a id="qo-04"></a>**QO-04** | Un poste peut-il accueillir plusieurs équipes en même temps ? | **Résolue** : oui pour les duels (exactement deux équipes), sinon une seule. | [RM-03](#rm-03), [EF-02.2](#ef-02-2), [EF-02.4](#ef-02-4) |
| <a id="qo-05"></a>**QO-05** | Que signifie exactement « décaler une équipe » : de combien de temps, et avec quelles conséquences sur la suite ? | **Partiellement résolue** : le client veut refaire la suite des rotations à partir du moment de l’imprévu. Lors d’un jeu passé, l’équipe en retard a passé son tour. Reste à préciser : une épreuve manquée est-elle perdue ou reprogrammée ? Les autres équipes sont-elles décalées ? | [F-06](#f-06), [EF-06.2](#ef-06-2), [EF-06.4](#ef-06-4) |
| <a id="qo-06"></a>**QO-06** | Le créneau de 20 minutes comprend-il l’épreuve de 15 minutes ? Certains postes étant à 10-15 minutes l’un de l’autre, 15 minutes d’épreuve et 15 minutes de marche dépassent 20 minutes. | Ouverte | [RM-06](#rm-06), [F-02](#f-02) |
| <a id="qo-07"></a>**QO-07** | Une équipe peut-elle refaire un poste qu’elle a déjà fait ? | Ouverte (hypothèse de l’équipe : non) | [RM-09](#rm-09), [EF-02.8](#ef-02-8) |
| <a id="qo-08"></a>**QO-08** | Comment afficher une épreuve terminée dont le score n’a pas encore été annoncé ? | Ouverte (proposition de l’équipe : état « score en attente », distinct de « jouée ») | [D-03](#d-03), [EF-03.3](#ef-03-3) |
| <a id="qo-09"></a>**QO-09** | Comment un duel est-il noté : chaque équipe reçoit-elle un score sur 10, ou seul le gagnant marque-t-il des points ? Combien de duels y a-t-il en général ? | Ouverte | [RM-02](#rm-02), [EF-02.4](#ef-02-4), [F-04](#f-04) |
| <a id="qo-10"></a>**QO-10** | L’énigme finale rapporte-t-elle des points à intégrer au classement ? | Ouverte | [RM-04](#rm-04), [F-05](#f-05) |
| <a id="qo-11"></a>**QO-11** | Qui peut voir l’écran du QG pendant le jeu ? Le masquage du classement ([F-07](#f-07)) n’a d’intérêt que si d’autres personnes que Fennec peuvent le voir. | Ouverte | [C-03](#c-03), [F-07](#f-07) |
| <a id="qo-12"></a>**QO-12** | Quand aura lieu le prochain grand jeu ? | Ouverte | [Échéances](#livrables-et-planning) |
| <a id="qo-13"></a>**QO-13** | Combien d’équipes le poste d’attente peut-il accueillir en même temps ? | Ouverte (hypothèse de l’équipe : pas de limite) | [RM-08](#rm-08), [F-02](#f-02) |
| <a id="qo-14"></a>**QO-14** | Le client indique que chaque équipe fait 8 à 12 postes ; or un jeu de 14h00 à 17h30 compte au plus 10 créneaux de 20 minutes. Les jeux sont-ils parfois plus longs, ou les créneaux plus courts ? | Ouverte | [RM-06](#rm-06), [RM-07](#rm-07) |
| <a id="qo-15"></a>**QO-15** | Quand un poste est fermé pendant un créneau, que deviennent les équipes qui s’y trouvent ? | Ouverte (hypothèse de l’équipe : leur passage est conservé tel quel, les équipes étant sur place) | [F-06](#f-06), [EF-06.3](#ef-06-3), [EF-06.5](#ef-06-5) |
| <a id="qo-16"></a>**QO-16** | Si la fermeture d’un poste rend toute rotation impossible, le comportement proposé (refus, poste maintenu ouvert, planning inchangé) convient-il à Fennec ? | Ouverte (proposition de l’équipe) | [F-06](#f-06), [EF-06.6](#ef-06-6) |

---

<a id="glossaire"></a>

## 10. Glossaire

| Terme | Définition |
|---|---|
| Grand jeu | Après-midi de jeu dans les bois : des équipes de jeunes tournent entre une dizaine de postes, autour d’un scénario. |
| Poste | Lieu où se déroule une épreuve, tenu par un animateur. Un poste est simple, duel ou d’attente. |
| Poste simple | Poste qui accueille une seule équipe à la fois ([RM-03](#rm-03)). |
| Poste duel | Poste où exactement deux équipes s’affrontent en même temps ([RM-03](#rm-03)). |
| Poste d’attente | Poste situé au QG, proposant un petit jeu sans points, qui accueille les équipes sans poste sur un créneau ; chaque équipe y passe au plus une fois ([RM-08](#rm-08)). |
| Épreuve | Activité, sportive ou de réflexion, proposée à un poste ; elle dure 15 minutes ([RM-01](#rm-01)). |
| Équipe | Groupe de 4 à 6 jeunes qui participent ensemble au grand jeu. |
| Animateur | Encadrant qui tient un poste, note le score et l’annonce par talkie-walkie. |
| QG | Poste de commandement du jeu, où se trouve Fennec avec son ordinateur. |
| Rotation / planning | Ordre de passage des équipes aux postes, créneau par créneau. |
| Créneau | Période de 20 minutes, comprenant l’épreuve et le déplacement, pendant laquelle chaque équipe est à un poste ou au poste d’attente ([RM-06](#rm-06)). |
| Énigme finale | Épreuve commune à 17h30, au QG, qui clôture le grand jeu. |
| Score | Points (de 0 à 10) obtenus par une équipe à une épreuve. |
| Classement | Liste des équipes ordonnée selon leur total de points. |
| Imprévu | Événement qui perturbe la rotation prévue : fermeture d’un poste ou retard d’une équipe. |
| MVP | Minimum Viable Product : première version du produit, minimale mais utile (voir [3.1](#exigences)). |
| TUI / GUI | Interface textuelle (dans un terminal) / interface graphique (fenêtres, boutons). |
| Recette | Phase de vérification, par le client, que le produit livré respecte les exigences et les critères d’acceptation. |

---

<a id="annexe-a"></a>

## Annexe A : Synthèse des échanges avec le client

Les transcripts complets des échanges peuvent être joints au dossier sur demande.

### A.1. Première série d’échanges (18/10/2026, menée par Emilien Henskens)

Les éléments suivants ont été confirmés par le client :

- **Contexte :** chef de troupe des Hérons (Wavre), environ 30 jeunes et 10 animateurs ; organisation de grands jeux avec une dizaine de postes dans les bois.
- **Situation actuelle :** rotation préparée sur feuille quadrillée ; scores notés par les animateurs, annoncés par talkie-walkie, puis notés et additionnés à la main au QG ; incident lors d’un jeu de l’année dernière (collision, 20 minutes d’attente, classement en retard d’une heure).
- **Situation idéale :** des équipes qui tournent sans bousculade, des épreuves de 15 minutes, et un suivi en direct depuis le QG, qui « changerait tout ».
- **Imprévus :** fermer un poste ou décaler une équipe, puis voir le planning se refaire tout seul sans toucher à ce qui est déjà joué.
- **Scores :** chaque épreuve donne de 0 à 10 points ; le classement doit se calculer tout seul.
- **Utilisation :** Fennec seul, au QG, sur ordinateur portable sur batterie, sans Internet.
- **Équipes :** généralement 6 à 12 équipes de 4 à 6 jeunes ; le client annonce le prochain grand jeu « dans trois semaines » : « La malédiction du capitaine Barbe-Grise ».
- **Périmètre :** exclusions confirmées : communication avec les animateurs (talkie-walkie) et contenu des épreuves (Fennec et son staff).

<a id="annexe-a-2"></a>

### A.2. Deuxième série d’échanges (02/11, menée par Théo Vanroy)

Les éléments suivants ont été apportés ou confirmés par le client :

- **Rotation :** les équipes ne passent pas par tous les postes (8 à 12 postes par équipe selon le client, voir [QO-14](#qo-14)). Les équipes en surnombre vont au poste d’attente au QG, un petit jeu sans points, une seule fois par équipe.
- **Duels :** certains postes sont des duels qui occupent exactement deux équipes en même temps ; les autres postes accueillent une seule équipe.
- **Horaires :** un grand jeu dure un après-midi, de 14h00 à 18h00. Fin à heure fixe : à 17h30, retour au QG pour l’énigme finale, puis annonce du classement au feu de camp.
- **Créneaux :** l’épreuve dure 15 minutes ; certains postes étant éloignés de 10 à 15 minutes, des créneaux de 20 minutes sont prévus (voir [QO-06](#qo-06)).
- **Retards :** lors d’un jeu passé, une équipe a mis quinze minutes à trouver un poste ; le poste a été fermé et l’équipe a passé son tour, ce qui a décalé tout le planning. Le client souhaite pouvoir refaire la suite des rotations à partir de ce moment, sans toucher à ce qui est joué.
- **Scores :** pas de règle de départage des égalités (le client attend une proposition) ; souhait de pouvoir corriger un score mal compris en cliquant dessus.
- **Classement :** il doit être disponible dès que le dernier score tombe. Sur proposition de l’équipe, le client trouve intéressante l’idée d’un classement visible en cours de jeu puis masqué en fin de jeu ([F-07](#f-07)).
- **Données :** confirmation explicite que l’outil ne gère aucune donnée sur les jeunes eux-mêmes.
- **Exigences non fonctionnelles :** le client s’en remet à l’équipe pour les valeurs chiffrées ; il souhaite l’outil le plus simple et direct possible.
- **Démonstration :** l’équipe a annoncé une première démonstration le 16/11/2026.

**Incohérence relevée.** Lors de la première série d’échanges (18/10/2026), le client annonçait « La malédiction du capitaine Barbe-Grise » « dans trois semaines ». Lors de la deuxième, il indique que ce jeu a eu lieu le 12/10/2026. L’équipe retient la seconde réponse et a retiré ce jeu des échéances ; la date du prochain grand jeu est demandée ([QO-12](#qo-12)).

---

<a id="annexe-b"></a>

## Annexe B : Maquette indicative de l’écran de suivi

Cette maquette illustre le besoin (suivi en direct et classement automatique) ; elle n’impose pas le design final. Elle est simplifiée : 6 équipes et 6 postes simples, donc ni duel ni poste d’attente. Exemple à 14h45 : les épreuves jouées affichent leur score entre parenthèses, les épreuves en cours sont en gras, les épreuves à venir n’affichent que l’heure de début du créneau. Elle correspond aux fonctionnalités [F-03](#f-03) et [F-05](#f-05).

### Planning

|  | Poste 1 | Poste 2 | Poste 3 | Poste 4 | Poste 5 | Poste 6 |
|---|---|---|---|---|---|---|
| **Équipe 1** | 14h00 (7 pts) | 14h20 (8 pts) | **14h40 (en cours)** | 15h00 | 15h20 | 15h40 |
| **Équipe 2** | 15h40 | 14h00 (9 pts) | 14h20 (4 pts) | **14h40 (en cours)** | 15h00 | 15h20 |
| **Équipe 3** | 15h20 | 15h40 | 14h00 (6 pts) | 14h20 (5 pts) | **14h40 (en cours)** | 15h00 |
| **Équipe 4** | 15h00 | 15h20 | 15h40 | 14h00 (8 pts) | 14h20 (9 pts) | **14h40 (en cours)** |
| **Équipe 5** | **14h40 (en cours)** | 15h00 | 15h20 | 15h40 | 14h00 (5 pts) | 14h20 (7 pts) |
| **Équipe 6** | 14h20 (6 pts) | **14h40 (en cours)** | 15h00 | 15h20 | 15h40 | 14h00 (10 pts) |

### Classement

| Rang | Équipe | Total |
|---|---|---|
| 1 | Équipe 4 | 17 |
| 2 | Équipe 6 | 16 |
| 3 | Équipe 1 | 15 |
| 4 | Équipe 2 | 13 |
| 5 | Équipe 5 | 12 |
| 6 | Équipe 3 | 11 |