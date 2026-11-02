# Cahier des charges

**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**

## Informations sur le document

- **Titre :** Cahier des charges de l’outil de gestion des grands jeux scouts
- **Cadre :** Développement informatique II, projet de groupe (première phase : analyse fonctionnelle)
- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Client :** Antoine Dewez, dit « Fennec », chef de troupe des Hérons (éclaireurs de Wavre)
- **Date de validation par le client :** non validé à ce jour, à compléter après relecture par le client

### Historique des versions

| Version | Date | Modifications |
|---|---|---|
| 0.1 | 18/10/2026 | Première version, rédigée à partir de la première série d’échanges avec le client (voir [annexe A](#annexe-a)). |
| 0.2 | 02/11/2026 | Intégration de la deuxième série d’échanges (voir [annexe A.2](#annexe-a-2)) : créneaux de 20 minutes ([RM-06](#rm-06)), heure de fin du jeu ([RM-07](#rm-07)), postes duels ([RM-03](#rm-03) réécrite), poste d’attente ([RM-08](#rm-08)), correction d’un score ([EF-04.5](#ef-04-5)), détection d’un planning impossible ([EF-02.7](#ef-02-7)), fonctionnalité optionnelle [F-07](#f-07). Questions ouvertes mises à jour (QO-01, QO-03 et QO-04 résolues ; QO-06 à QO-14 ajoutées). Critères d’acceptation et maquette recalculés sur des créneaux de 20 minutes. Correction de la section [Périmètre](#perimetre) (exclusion des données des jeunes désormais confirmée) et des échéances (date de « Barbe-Grise »). |

### Déclaration d’usage de l’IA

| Version | Outil | Usage | Contrôle humain |
|---|---|---|---|
| 0.1 | *[à compléter par l’équipe]* | *[à compléter]* | *[à compléter]* |
| 0.2 | Claude Opus 5.5 (Anthropic), via claude.ai | Analyse critique de la v0.1 et des échanges client, rédaction des questions de la deuxième série d’échanges, proposition et rédaction des modifications de cette version. | 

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
| Animateurs (acteurs externes) | Annoncent les scores par talkie-walkie ; n’ont aucun accès à l’outil. |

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

| ID | Fonctionnalité | Acteur(s) | Priorité | MVP |
|---|---|---|---|---|
| [F-01](#f-01) | Préparer un grand jeu (équipes, postes, heures de début et de fin) | Fennec | Indispensable | Oui |
| [F-02](#f-02) | Établir la rotation des équipes entre les postes | Fennec | Indispensable | Oui, sans les postes duels |
| [F-03](#f-03) | Suivre le déroulement du jeu en direct | Fennec | Indispensable | Oui |
| [F-04](#f-04) | Encoder et corriger le score d’une équipe | Fennec | Indispensable | Oui |
| [F-05](#f-05) | Consulter le classement | Fennec | Indispensable | Oui |
| [F-06](#f-06) | Gérer un imprévu : fermer un poste ou décaler une équipe | Fennec | Indispensable | Non (itération suivante) |
| [F-07](#f-07) | Masquer le classement en fin de jeu | Fennec | Optionnelle | Non |

#### Minimum Viable Product (MVP) : F-01 à F-05

Ce premier produit permet à Fennec de préparer un jeu, d’obtenir une rotation sans collision, de la suivre en direct, d’encoder et de corriger les scores et de lire un classement calculé automatiquement. Il répond ainsi à trois des quatre objectifs ([O-01](#o-01), [O-02](#o-02), [O-04](#o-04)) et reste cohérent : un jeu complet peut se dérouler avec lui dans des conditions normales.

Dans le MVP, la rotation ([F-02](#f-02)) gère les postes simples et le poste d’attente ; les postes duels ([EF-02.4](#ef-02-4)) sont ajoutés à l’itération suivante, car ils compliquent sensiblement l’algorithme de rotation et dépendent d’une question encore ouverte ([QO-09](#qo-09)). En attendant, un duel peut être encodé comme poste simple. [F-06](#f-06), dont le recalcul du planning est la partie la plus complexe, vient également à l’itération suivante ; en attendant, Fennec gère manuellement les imprévus. Ce découpage permet une démonstration rapide à Fennec pour vérifier que la solution répond à son besoin.

---

<a id="f-01"></a>

### F-01 : Préparer un grand jeu

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

Avant le jeu, Fennec encode le nom du jeu, les équipes participantes, les postes (en précisant pour chacun s’il s’agit d’un poste simple ou d’un duel) et les heures de début et de fin.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-01-1"></a>**EF-01.1** | Le système permet à Fennec d’encoder les équipes d’un grand jeu ([D-01](#d-01)). |
| <a id="ef-01-2"></a>**EF-01.2** | Le système permet à Fennec d’encoder les postes d’un grand jeu ([D-02](#d-02)). |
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
| [EF-01.2](#ef-01-2) | Fennec encode 10 postes. | Les 10 postes figurent dans la liste, tous à l’état ouvert. |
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
| [EF-02.6](#ef-02-6) | 6 équipes, 6 postes simples, début à 14h00, fin à 17h30. | Le planning compte 10 créneaux ; le dernier va de 17h00 à 17h20. |
| [EF-02.7](#ef-02-7) | 12 équipes, 10 postes simples, début à 14h00, fin à 17h30 (10 créneaux, donc 20 passages au poste d’attente nécessaires pour 12 équipes). | Aucun planning n’est produit ; un message explique que le nombre de postes est insuffisant pour le nombre d’équipes. |
| [EF-02.8](#ef-02-8) | Même planning que pour [EF-02.1](#ef-02-1). | Aucune équipe n’a deux passages au même poste. |

#### Données impliquées

Lit [D-01](#d-01), [D-02](#d-02) et [D-06](#d-06) ; crée [D-03](#d-03).

<a id="f-03"></a>

### F-03 : Suivre le déroulement du jeu en direct

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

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

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

Quand une animatrice ou un animateur annonce un score par talkie-walkie, Fennec l’encode pour l’équipe et l’épreuve concernées. Le score est compris entre 0 et 10 ([RM-02](#rm-02)). Si Fennec a mal compris un score (« le talkie qui grésille »), il peut le corriger directement dans l’outil ([RM-10](#rm-10)). Le passage au poste d’attente ne donne lieu à aucun score ([RM-08](#rm-08)).

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-04-1"></a>**EF-04.1** | Le système permet à Fennec d’encoder le score d’une équipe pour une épreuve jouée ([D-04](#d-04)). |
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

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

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
| 18/10/2026 | Remise du cahier des charges, version 0.1 (première échéance du projet). | Réalisée |
| TP de la semaine 7 | Démonstration du MVP en TUI ([F-01](#f-01) à [F-05](#f-05)). | Calendrier du cours |
| 16/11/2026 | Première démonstration au client (nouvelles fonctionnalités TUI et première ébauche de GUI). | Annoncée au client |
| Semaine 12 | Deuxième démonstration au client (TUI et GUI fonctionnelles). | Calendrier du cours |
| Janvier 2027 | Version finale ([F-01](#f-01) à [F-06](#f-06), [F-07](#f-07) si confirmée) et défense. | Calendrier du cours |
| À déterminer | Prochain grand jeu du client. | Date inconnue ([QO-12](#qo-12)) |

Le grand jeu « La malédiction du capitaine Barbe-Grise » ne figure plus dans les échéances : lors de la deuxième série d’échanges, le client a indiqué qu’il avait eu lieu le 12/10/2026 (voir [annexe A.2](#annexe-a-2)).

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

# Modélisation
 
**Outil de gestion des grands jeux scouts des Hérons, éclaireurs de Wavre**
 
- **Auteurs :** HENSKENS Emilien, NANWOUNG KEUZOH Jason, TALA TAWEMBE William, VANROY Théo
- **Base :** [cahier des charges](Home), version 0.2. Chaque élément de cette page renvoie aux identifiants du cahier des charges (F-xx, EF-xx.y, RM-xx, D-xx).
- **Outil :** diagrammes au format Mermaid, rendus directement par GitHub.
- **Périmètre :** conformément au cours, cette première itération de conception ne modélise que le domaine. L’interface utilisateur et la persistance seront modélisées lors d’une seconde itération.
### Déclaration d’usage de l’IA
 
| Outil | Usage | Contrôle humain |
|---|---|---|
| Claude Opus 5.5 (Anthropic), via claude.ai | Proposition d’une première version des diagrammes, des fiches de cas d’utilisation et des textes de justification, à partir du cahier des charges v0.2 et du support de cours « Étape de conception et de modélisation ». | *[à compléter par chaque auteur : relecture, choix de conception remis en question, modifications apportées, éléments rejetés]* |
 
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
- Dans le MVP, les méthodes `fermer_poste`, `passages_figes` et `rouvrir` (F-06) ne sont pas implémentées.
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
- **EF-03.4 et choix de l’interface en terminal :** le rafraîchissement automatique impose une interface capable de se mettre à jour pendant qu’elle attend une saisie (par exemple avec la librairie Textual). Avec une interface à base de `input()` et `print()`, EF-03.4 devra être assouplie pour le MVP. Le choix retenu par l’équipe sera documenté.
 
