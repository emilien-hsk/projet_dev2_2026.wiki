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
| 0.1 | 18/10/2026 | Première version, rédigée à partir des échanges avec le client (voir [annexe A](#annexe-a)). |

## Conventions d’identification

Chaque élément du document reçoit un identifiant unique, utilisé partout (exigences, tests, recette, suivi des anomalies). Dans ce document, chaque identifiant cité est un lien vers sa définition.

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
    - [F-04 : Encoder le score d'une équipe](#f-04)
    - [F-05 : Consulter le classement](#f-05)
    - [F-06 : Gérer un imprévu](#f-06)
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

Les Hérons sont une unité d’éclaireurs de Wavre, qui compte une trentaine de jeunes et une dizaine d’animateurs. Antoine Dewez, surnommé « Fennec », en est le chef de troupe. Il organise notamment les grands jeux : des après-midis dans les bois, construits autour d’un scénario, où des équipes de jeunes tournent entre une dizaine de postes. Chaque poste propose une épreuve, sportive ou de réflexion, tenue par un animateur. Fennec conçoit le contenu des épreuves avec son staff.

### 1.2. Présentation du projet

**Situation actuelle.** Fennec prépare la rotation chez lui, sur une feuille quadrillée (postes en colonnes, équipes en lignes, flèches pour les déplacements). Le jour du jeu, les animateurs lui annoncent les scores par talkie-walkie ; depuis le QG, il les note puis les additionne à la main.

**Problèmes posés.**

- La rotation papier est fragile : si une équipe est en retard ou si un poste ferme, tout le tableau est à refaire.
- Au dernier grand jeu, deux équipes se sont retrouvées au même poste en même temps, une autre a attendu vingt minutes, et le classement est sorti avec une heure de retard.
- Les scores sont additionnés à la main, ce qui retarde le classement final.
- Fennec souhaite pouvoir suivre le déroulement du jeu en direct depuis le QG, ce qu’il ne peut pas faire aujourd’hui.

**Parties prenantes.**

| Partie prenante | Rôle dans le projet |
|---|---|
| Fennec (Antoine Dewez) | Client ; seul utilisateur de l’outil, au QG. |
| Équipe étudiante (4 auteurs) | Prestataire : analyse, conception et réalisation de l’outil. Liée contractuellement au client par le présent cahier des charges. |
| Animateurs | Tiennent les postes et annoncent les scores à Fennec par talkie-walkie. N’utilisent pas l’outil. |
| Jeunes (équipes de 4 à 6) | Participants au jeu. N’utilisent pas l’outil. |
| Staff de Fennec | Conçoit avec lui le contenu des épreuves (hors projet). |

**Grandes lignes du projet.** Un outil installé sur l’ordinateur portable du QG, sans connexion Internet, qui permet de préparer la rotation des équipes, de suivre le jeu en direct, de réorganiser la suite quand un imprévu survient, et d’obtenir un classement calculé automatiquement.

### 1.3. Objectifs du projet

| ID | Objectif | Mesure de réussite | Plus-value pour le client |
|---|---|---|---|
| <a id="o-01"></a>**O-01** | Supprimer les collisions entre équipes | Nombre de cas où deux équipes sont planifiées au même poste au même moment : 0 (au dernier jeu : au moins 1). | Plus de bousculade ni de temps d’attente causés par la rotation. |
| <a id="o-02"></a>**O-02** | Obtenir le classement sans calcul manuel et sans retard | Aucune addition manuelle ; classement disponible dès le dernier score encodé (délai maximal souhaité : [QO-01](#qo-01) ; au dernier jeu : 1 h de retard). | Classement annoncé à temps ; fin des erreurs de calcul à la main. |
| <a id="o-03"></a>**O-03** | Réorganiser la suite du jeu après un imprévu sans refaire le tableau à la main | Après la fermeture d’un poste ou le décalage d’une équipe, le planning des épreuves restantes est recalculé à partir de la seule indication de Fennec, épreuves jouées inchangées. | Gain de temps et de sérénité quand un imprévu survient. |
| <a id="o-04"></a>**O-04** | Suivre le jeu en direct depuis le QG | À tout moment du jeu, le poste actuel et le poste suivant de chaque équipe sont affichés. | Vue d’ensemble permanente, sans quitter le QG. |

**Risques en cas de non-réalisation.** Les collisions, les temps d’attente et le retard du classement observés au dernier jeu risquent de se reproduire. **Alternative :** poursuivre avec la feuille quadrillée et le calcul manuel.

---

<a id="description-generale"></a>

## 2. Description générale

### 2.1. Vue d’ensemble du produit et de son environnement

L’outil est utilisé par Fennec seul, au QG, sur un ordinateur portable alimenté par batterie et sans Internet. Les animateurs ne l’utilisent pas : ils lui communiquent les scores par talkie-walkie, et Fennec les encode. Aucun système existant n’est à connecter.

### 2.2. Profils utilisateurs (acteurs)

| Acteur | Qui, attentes et particularités |
|---|---|
| Fennec (utilisateur unique) | Chef de troupe et organisateur des grands jeux. Il attend un tableau qui se met à jour tout seul, une rotation qui se refait quand un imprévu survient, et un classement automatique. Il travaille au QG pendant le jeu, en recevant les scores par talkie-walkie : l’outil doit donc pouvoir être manipulé rapidement. Son niveau de familiarité avec l’informatique n’a pas été précisé. |
| Animateurs (acteurs externes) | Annoncent les scores par talkie-walkie ; n’ont aucun accès à l’outil. |

### 2.3. Périmètre

**Inclus :** la préparation d’un grand jeu (équipes, postes, heure de début), l’établissement de la rotation, le suivi en direct, l’encodage des scores, le classement automatique, ainsi que la fermeture d’un poste et le décalage d’une équipe avec recalcul de la suite du planning ([F-01](#f-01) à [F-06](#f-06)).

**Explicitement exclu :**

| Exclusion | Précision | Validation par le client |
|---|---|---|
| Communication avec les animateurs et les jeunes | Elle reste assurée par talkie-walkie ; aucune application de communication. | Confirmée explicitement par Fennec. |
| Création du contenu des épreuves et du scénario | Assurée par Fennec et son staff ; l’outil n’a pas à les créer. | Confirmée explicitement par Fennec. |
| Gestion des inscriptions et des fiches des jeunes | L’outil ne gère aucune donnée personnelle de jeune. | Confirmée de façon générale (« c’est bien ça ») ; à reconfirmer lors de la validation du document. |

### 2.4. Règles métier

Les règles ci-dessous concernent plusieurs fonctionnalités ; chacune n’est décrite qu’ici.

| ID | Règle | Source |
|---|---|---|
| <a id="rm-01"></a>**RM-01** | Une épreuve dure 15 minutes. | Client |
| <a id="rm-02"></a>**RM-02** | Une épreuve rapporte à l’équipe un score de 0 à 10 points. | Client |
| <a id="rm-03"></a>**RM-03** | Un poste ne peut accueillir qu’une seule équipe à la fois. | Déduite de l’incident décrit par le client ; à confirmer ([QO-04](#qo-04)) |
| <a id="rm-04"></a>**RM-04** | Le total d’une équipe est la somme de ses scores ; le classement range les équipes du plus grand au plus petit total. | Client (scores additionnés) ; départage des égalités : [QO-02](#qo-02) |
| <a id="rm-05"></a>**RM-05** | Les épreuves déjà jouées ne sont jamais modifiées par une réorganisation du planning. | Client |

### 2.5. Données

Les données sont décrites telles que le client les voit. Aucune donnée personnelle de jeune n’est gérée. La durée de conservation n’a pas été précisée par le client.

| Donnée | Contenu | Volume | Origine | Conservation | Opérations (acteur, fonctionnalité) |
|---|---|---|---|---|---|
| <a id="d-01"></a>**D-01** Équipe | Nom ou numéro de l’équipe. | 6 à 12 par jeu | Encodée par Fennec avant le jeu. | Non précisée | Créer (Fennec, [F-01](#f-01)) ; consulter (Fennec, [F-02](#f-02), [F-03](#f-03), [F-05](#f-05)). |
| <a id="d-02"></a>**D-02** Poste | Nom ou numéro du poste ; état ouvert ou fermé. | Environ 10 par jeu | Encodé par Fennec avant le jeu. | Non précisée | Créer (Fennec, [F-01](#f-01)) ; fermer (Fennec, [F-06](#f-06)) ; consulter (Fennec, [F-02](#f-02), [F-03](#f-03)). |
| <a id="d-03"></a>**D-03** Passage | Épreuve d’une équipe ([D-01](#d-01)) à un poste ([D-02](#d-02)) à un créneau de 15 minutes ([RM-01](#rm-01)) ; état : à venir, en cours ou jouée. | Jusqu’à environ 120 par jeu si chaque équipe passe par tous les postes ([QO-03](#qo-03)) | Établi par le système, puis recalculé en cas d’imprévu. | Non précisée | Établir (système, [F-02](#f-02)) ; consulter (Fennec, [F-03](#f-03)) ; réorganiser (système sur demande de Fennec, [F-06](#f-06)). |
| <a id="d-04"></a>**D-04** Score | Valeur de 0 à 10 ([RM-02](#rm-02)) liée à un passage ([D-03](#d-03)). | Un par passage joué | Annoncé par l’animateur par talkie-walkie, encodé par Fennec. | Non précisée | Encoder (Fennec, [F-04](#f-04)) ; consulter (Fennec, [F-05](#f-05)). |
| <a id="d-05"></a>**D-05** Classement | Pour chaque équipe : total des scores ([RM-04](#rm-04)) et rang. | Une ligne par équipe | Calculé par le système. | Non précisée | Consulter (Fennec, [F-05](#f-05)). |
| <a id="d-06"></a>**D-06** Grand jeu | Nom du jeu ; heure de début. | Un jeu à la fois | Encodé par Fennec avant le jeu. | Non précisée | Créer, consulter (Fennec, [F-01](#f-01)). |

---

<a id="exigences"></a>

## 3. Exigences

### 3.1. Exigences fonctionnelles

**Vue d’ensemble.** Priorités : indispensable, souhaitable, optionnelle. Toutes les fonctionnalités ci-dessous découlent de besoins exprimés par le client ; les points restant à clarifier figurent dans les [questions ouvertes](#questions-ouvertes).

| ID | Fonctionnalité | Acteur(s) | Priorité | MVP |
|---|---|---|---|---|
| [F-01](#f-01) | Préparer un grand jeu (équipes, postes, heure de début) | Fennec | Indispensable | Oui |
| [F-02](#f-02) | Établir la rotation des équipes entre les postes | Fennec | Indispensable | Oui |
| [F-03](#f-03) | Suivre le déroulement du jeu en direct | Fennec | Indispensable | Oui |
| [F-04](#f-04) | Encoder le score d’une équipe | Fennec | Indispensable | Oui |
| [F-05](#f-05) | Consulter le classement | Fennec | Indispensable | Oui |
| [F-06](#f-06) | Gérer un imprévu : fermer un poste ou décaler une équipe | Fennec | Indispensable | Non (itération suivante) |

#### Minimum Viable Product (MVP) : F-01 à F-05

Ce premier produit permet à Fennec de préparer un jeu, d’obtenir une rotation sans collision, de la suivre en direct, d’encoder les scores et de lire un classement calculé automatiquement. Il répond ainsi à trois des quatre objectifs ([O-01](#o-01), [O-02](#o-02), [O-04](#o-04)) et reste cohérent : un jeu complet peut se dérouler avec lui dans des conditions normales. Il est plus rapide à développer que [F-06](#f-06), dont le recalcul du planning est la partie la plus complexe, et il permet une démonstration rapide à Fennec pour vérifier que la solution répond à son besoin. En attendant [F-06](#f-06), Fennec gère manuellement les imprévus.

---

<a id="f-01"></a>

### F-01 : Préparer un grand jeu

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

Avant le jeu, Fennec encode le nom du jeu, les équipes participantes, les postes et l’heure de début.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-01-1"></a>**EF-01.1** | Le système permet à Fennec d’encoder les équipes d’un grand jeu ([D-01](#d-01)). |
| <a id="ef-01-2"></a>**EF-01.2** | Le système permet à Fennec d’encoder les postes d’un grand jeu ([D-02](#d-02)). |
| <a id="ef-01-3"></a>**EF-01.3** | Le système permet à Fennec d’indiquer l’heure de début du jeu ([D-06](#d-06)). |
| <a id="ef-01-4"></a>**EF-01.4** | Le système permet à Fennec de donner un nom au grand jeu ([D-06](#d-06)). |
| <a id="ef-01-5"></a>**EF-01.5** | Le système permet de gérer au moins 12 équipes dans un même jeu ([D-01](#d-01)). |
| <a id="ef-01-6"></a>**EF-01.6** | Le système permet de gérer au moins 12 postes dans un même jeu ([D-02](#d-02)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-01.1](#ef-01-1) | Fennec encode 8 équipes. | Les 8 équipes figurent dans la liste, chacune une seule fois. |
| [EF-01.2](#ef-01-2) | Fennec encode 10 postes. | Les 10 postes figurent dans la liste, tous à l’état ouvert. |
| [EF-01.3](#ef-01-3) | Fennec indique 14h00 comme heure de début. | 14h00 est l’heure du premier créneau du planning ([F-02](#f-02)). |
| [EF-01.4](#ef-01-4) | Fennec saisit le nom « La malédiction du capitaine Barbe-Grise ». | Ce nom est affiché sur l’écran de planning. |
| [EF-01.5](#ef-01-5) | Fennec encode 12 équipes. | Les 12 équipes sont acceptées sans erreur. |
| [EF-01.6](#ef-01-6) | Fennec encode 12 postes. | Les 12 postes sont acceptés sans erreur. |

#### Données impliquées

Crée [D-01](#d-01), [D-02](#d-02) et [D-06](#d-06).

<a id="f-02"></a>

### F-02 : Établir la rotation des équipes

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

À partir des équipes, des postes et de l’heure de début, le système établit le planning des passages : à chaque créneau de 15 minutes ([RM-01](#rm-01)), chaque équipe a un poste, et jamais deux équipes ne sont au même poste en même temps ([RM-03](#rm-03)). Fennec consulte ce planning avant le jeu.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-02-1"></a>**EF-02.1** | Le système attribue à chaque équipe un poste pour chaque créneau de 15 minutes du jeu ([RM-01](#rm-01), [D-03](#d-03)). |
| <a id="ef-02-2"></a>**EF-02.2** | Le système n’attribue jamais le même poste à deux équipes sur un même créneau ([RM-03](#rm-03)). |
| <a id="ef-02-3"></a>**EF-02.3** | Le système permet à Fennec de consulter le planning complet avant le début du jeu ([D-03](#d-03)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-02.1](#ef-02-1) | 6 équipes, 6 postes, début à 14h00. | Pour chacun des 6 créneaux de 14h00 à 15h15, chaque équipe a exactement un poste. |
| [EF-02.2](#ef-02-2) | Même planning que ci-dessus. | Aucun couple (poste, créneau) n’est attribué à deux équipes. |
| [EF-02.3](#ef-02-3) | Le planning est établi et le jeu n’a pas commencé. | Fennec voit, pour chaque équipe, tous ses passages avec le poste et l’heure. |

#### Données impliquées

Lit [D-01](#d-01), [D-02](#d-02) et [D-06](#d-06) ; crée [D-03](#d-03).

<a id="f-03"></a>

### F-03 : Suivre le déroulement du jeu en direct

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

Pendant le jeu, Fennec voit en permanence où se trouve chaque équipe, où elle ira ensuite, et quelles épreuves sont jouées, en cours ou à venir.

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-03-1"></a>**EF-03.1** | Le système affiche à Fennec le poste actuel de chaque équipe ([D-03](#d-03)). |
| <a id="ef-03-2"></a>**EF-03.2** | Le système affiche à Fennec le prochain poste de chaque équipe ([D-03](#d-03)). |
| <a id="ef-03-3"></a>**EF-03.3** | Le système distingue les épreuves jouées, en cours et à venir ([D-03](#d-03)). |
| <a id="ef-03-4"></a>**EF-03.4** | Le système met l’affichage à jour au fil de l’heure, sans action de Fennec. |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-03.1](#ef-03-1) | Il est 14h20 ; l’équipe 1 est prévue au poste 2 de 14h15 à 14h30. | L’écran indique le poste 2 comme poste actuel de l’équipe 1. |
| [EF-03.2](#ef-03-2) | Même situation ; l’équipe 1 est prévue au poste 3 à 14h30. | L’écran indique le poste 3 comme poste suivant de l’équipe 1. |
| [EF-03.3](#ef-03-3) | Même situation. | L’épreuve de 14h00 est affichée comme jouée, celle de 14h15 comme en cours, celle de 14h30 comme à venir. |
| [EF-03.4](#ef-03-4) | Il est 14h29, puis l’horloge passe à 14h30. | L’écran passe au créneau suivant sans aucune action de Fennec. |

#### Données impliquées

Lit [D-01](#d-01), [D-02](#d-02) et [D-03](#d-03).

#### Maquette

Voir l'[annexe B](#annexe-b) (écran de suivi).

<a id="f-04"></a>

### F-04 : Encoder le score d’une équipe

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

Quand une animatrice ou un animateur annonce un score par talkie-walkie, Fennec l’encode pour l’équipe et l’épreuve concernées. Le score est compris entre 0 et 10 ([RM-02](#rm-02)).

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-04-1"></a>**EF-04.1** | Le système permet à Fennec d’encoder le score d’une équipe pour une épreuve jouée ([D-04](#d-04)). |
| <a id="ef-04-2"></a>**EF-04.2** | Le système refuse un score inférieur à 0 ([RM-02](#rm-02)). |
| <a id="ef-04-3"></a>**EF-04.3** | Le système refuse un score supérieur à 10 ([RM-02](#rm-02)). |
| <a id="ef-04-4"></a>**EF-04.4** | Le système n’accepte qu’un seul score par épreuve d’une équipe ([D-04](#d-04)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-04.1](#ef-04-1) | L’équipe 3 a joué au poste 2 à 14h15 ; Fennec encode 7. | Le score 7 est enregistré pour cette équipe et cette épreuve. |
| [EF-04.2](#ef-04-2) | Fennec encode -1, puis 0. | -1 est refusé avec un message rappelant la plage de 0 à 10 ; 0 est accepté. |
| [EF-04.3](#ef-04-3) | Fennec encode 11, puis 10. | 11 est refusé avec un message rappelant la plage de 0 à 10 ; 10 est accepté. |
| [EF-04.4](#ef-04-4) | Un score est déjà encodé pour cette épreuve ; Fennec tente d’en encoder un second. | Le second score est refusé et le message indique le score déjà enregistré. |

#### Données impliquées

Lit [D-03](#d-03) ; crée [D-04](#d-04).

<a id="f-05"></a>

### F-05 : Consulter le classement

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Oui.

#### Description

Le système calcule le total de chaque équipe et affiche le classement, mis à jour à chaque score encodé, sans calcul manuel ([RM-04](#rm-04)).

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-05-1"></a>**EF-05.1** | Le système calcule le total des scores de chaque équipe ([RM-04](#rm-04), [D-05](#d-05)). |
| <a id="ef-05-2"></a>**EF-05.2** | Le système affiche les équipes classées du plus grand au plus petit total ([RM-04](#rm-04)). |
| <a id="ef-05-3"></a>**EF-05.3** | Le système met le classement à jour dès qu’un score est encodé ([F-04](#f-04)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-05.1](#ef-05-1) | L’équipe A a obtenu 7 et 8 ; l’équipe B a obtenu 9 et 4. | Les totaux affichés sont 15 pour A et 13 pour B. |
| [EF-05.2](#ef-05-2) | Même situation. | A est affichée en première position et B en deuxième. |
| [EF-05.3](#ef-05-3) | B obtient 10 à une nouvelle épreuve (total 23) et Fennec l’encode. | B apparaît en première position, sans action supplémentaire de Fennec. |

#### Données impliquées

Lit [D-01](#d-01) et [D-04](#d-04) ; calcule [D-05](#d-05).

#### Maquette

Voir l'[annexe B](#annexe-b) (écran de suivi).

<a id="f-06"></a>

### F-06 : Gérer un imprévu

**Acteur(s) :** Fennec. **Priorité :** Indispensable. **MVP :** Non (itération suivante).

#### Description

Quand un poste doit fermer (par exemple parce qu’un animateur est malade) ou qu’une équipe est en retard, Fennec l’indique au système depuis le QG. Le système recalcule alors le planning des épreuves non encore jouées, sans toucher à ce qui s’est déjà joué ([RM-05](#rm-05)) et toujours sans collision ([RM-03](#rm-03)).

#### Exigences

| ID | Exigence |
|---|---|
| <a id="ef-06-1"></a>**EF-06.1** | Le système permet à Fennec de fermer un poste en cours de jeu ([D-02](#d-02)). |
| <a id="ef-06-2"></a>**EF-06.2** | Le système permet à Fennec de décaler une équipe en retard ([D-03](#d-03)). |
| <a id="ef-06-3"></a>**EF-06.3** | Après la fermeture d’un poste, le système recalcule le planning des épreuves non encore jouées ([D-03](#d-03)). |
| <a id="ef-06-4"></a>**EF-06.4** | Après le décalage d’une équipe, le système recalcule le planning des épreuves non encore jouées ([D-03](#d-03)). |
| <a id="ef-06-5"></a>**EF-06.5** | Le système ne modifie aucune épreuve déjà jouée lors d’un recalcul ([RM-05](#rm-05)). |
| <a id="ef-06-6"></a>**EF-06.6** | Le système n’attribue jamais le même poste à deux équipes sur un même créneau dans le planning recalculé ([RM-03](#rm-03)). |
| <a id="ef-06-7"></a>**EF-06.7** | Le système n’attribue aucune épreuve à venir à un poste fermé ([D-02](#d-02)). |

#### Critères d’acceptation

| Exigence | Situation | Résultat attendu |
|---|---|---|
| [EF-06.1](#ef-06-1) | Il est 14h40 ; Fennec ferme le poste 4. | Le poste 4 est affiché comme fermé. |
| [EF-06.2](#ef-06-2) | Fennec indique que l’équipe 5 est en retard. | L’équipe 5 est affichée comme décalée (modalités précises : [QO-05](#qo-05)). |
| [EF-06.3](#ef-06-3) | Le poste 4 vient d’être fermé. | Chaque équipe a un nouveau planning pour les créneaux restants, sans le poste 4. |
| [EF-06.4](#ef-06-4) | L’équipe 5 vient d’être décalée. | Les épreuves à venir sont recalculées en tenant compte du retard de l’équipe 5. |
| [EF-06.5](#ef-06-5) | Quatre épreuves sont jouées, avec leurs scores, avant l’imprévu. | Après le recalcul, ces épreuves et ces scores sont identiques. |
| [EF-06.6](#ef-06-6) | Un planning vient d’être recalculé. | Aucun couple (poste, créneau) n’est attribué à deux équipes. |
| [EF-06.7](#ef-06-7) | Le poste 4 est fermé. | Aucune épreuve à venir n’est attribuée au poste 4. |

#### Données impliquées

Consulte [D-01](#d-01) et [D-04](#d-04) (scores conservés) ; met à jour [D-02](#d-02) (fermeture) et [D-03](#d-03) (nouveau planning).

---

### 3.2. Exigences non fonctionnelles

Les valeurs chiffrées de [ENF-02](#enf-02), [ENF-03](#enf-03) et [ENF-05](#enf-05) sont des propositions de l’équipe, à valider avec le client lors de la validation du document.

| ID | Exigence | Vérification |
|---|---|---|
| <a id="enf-01"></a>**ENF-01** | Le système doit fonctionner sans connexion Internet pour toutes les fonctionnalités ([F-01](#f-01) à [F-06](#f-06)). | Connexion désactivée sur l’ordinateur : exécution d’un jeu de test complet (préparation, rotation, scores, classement, imprévu). |
| <a id="enf-02"></a>**ENF-02** | Le système doit afficher le classement mis à jour en moins de 2 secondes après l’encodage d’un score (12 équipes). | Mesure du délai sur 20 encodages. |
| <a id="enf-03"></a>**ENF-03** | Le système doit recalculer le planning en moins de 5 secondes après la fermeture d’un poste ou le décalage d’une équipe (12 équipes, 12 postes). | Mesure du délai sur 10 imprévus simulés. |
| <a id="enf-04"></a>**ENF-04** | Le système ne doit perdre aucune donnée encodée en cas d’arrêt brutal de l’ordinateur (par exemple batterie vide). | Arrêt brutal pendant un jeu de test, puis relance : équipes, postes, planning et scores sont présents. |
| <a id="enf-05"></a>**ENF-05** | Une personne non informaticienne doit pouvoir encoder un score en moins de 30 secondes, sans aide extérieure. | Test avec 3 personnes extérieures à l’équipe, chronométrées. |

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
| <a id="c-06"></a>**C-06** | Aucune donnée personnelle de jeune n’étant gérée, aucune exigence réglementaire spécifique (RGPD) n’est identifiée à ce stade. À réexaminer si les jeunes devaient être identifiés (voir les exclusions du [périmètre](#description-generale)). | Analyse de l’équipe |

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
| 18/10/2026 | Remise du cahier des charges (première échéance du projet). | Confirmée |
| Début novembre 2026 (dans environ 3 semaines) | Prochain grand jeu du client : « La malédiction du capitaine Barbe-Grise ». | Date exacte à confirmer ; utilisation de l’outil à ce jeu non confirmée |
| À définir | Livraison du MVP ([F-01](#f-01) à [F-05](#f-05)). | Selon le calendrier du cours |
| À définir | Livraison de la version finale ([F-01](#f-01) à [F-06](#f-06)). | Avant la fin du Q1 |

### 6.3. Retours vers le client

Une démonstration du MVP à Fennec dès qu’il est disponible, une relecture et validation du présent cahier des charges, puis une démonstration de la version finale. Les dates seront fixées avec le client.

---

<a id="validation"></a>

## 7. Validation du projet

- **Qui :** Fennec, en tant que client, valide la recette.
- **Quand :** à la livraison du MVP, puis à la livraison de la version finale.
- **Sur quelle base :** les critères d’acceptation des [fiches de fonctionnalités](#exigences) ; les exigences non fonctionnelles sont vérifiées selon la colonne « Vérification » de la section [3.2](#exigences).
- **Suivi des anomalies :** toute anomalie est signalée par écrit en citant l’identifiant de l’exigence concernée (par exemple [EF-04.2](#ef-04-2)), puis suivie jusqu’à sa correction.

---

<a id="maintenance"></a>

## 8. Maintenance (optionnel)

Les modalités de correction des anomalies après livraison et de demande d’évolutions n’ont pas encore été discutées avec le client.

---

<a id="questions-ouvertes"></a>

## 9. Questions ouvertes

Ces points ne sont pas encore tranchés et seront clarifiés avec le client.

| ID | Question | À qui | Parties impactées |
|---|---|---|---|
| <a id="qo-01"></a>**QO-01** | Dans quel délai maximal après le dernier score le classement final doit-il être disponible ? | Fennec | [O-02](#o-02), [F-05](#f-05), [ENF-02](#enf-02) |
| <a id="qo-02"></a>**QO-02** | Comment départager deux équipes à égalité de points ? | Fennec | [RM-04](#rm-04), [F-05](#f-05) |
| <a id="qo-03"></a>**QO-03** | Chaque équipe passe-t-elle par tous les postes ? Que faire s’il y a plus d’équipes que de postes, ou l’inverse ? | Fennec | [F-02](#f-02), [EF-02.1](#ef-02-1), [D-03](#d-03) |
| <a id="qo-04"></a>**QO-04** | Un poste peut-il accueillir plusieurs équipes en même temps ? ([RM-03](#rm-03) est déduite de l’incident décrit.) | Fennec | [RM-03](#rm-03), [EF-02.2](#ef-02-2), [EF-06.6](#ef-06-6) |
| <a id="qo-05"></a>**QO-05** | Que signifie exactement « décaler une équipe » : de combien de temps, et avec quelles conséquences sur la suite ? | Fennec | [F-06](#f-06), [EF-06.2](#ef-06-2), [EF-06.4](#ef-06-4) |

---

<a id="glossaire"></a>

## 10. Glossaire

| Terme | Définition |
|---|---|
| Grand jeu | Après-midi de jeu dans les bois : des équipes de jeunes tournent entre une dizaine de postes, autour d’un scénario. |
| Poste | Lieu où se déroule une épreuve, tenu par un animateur. |
| Épreuve | Activité, sportive ou de réflexion, proposée à un poste ; elle dure 15 minutes ([RM-01](#rm-01)). |
| Équipe | Groupe de 4 à 6 jeunes qui participent ensemble au grand jeu. |
| Animateur | Encadrant qui tient un poste et annonce les scores par talkie-walkie. |
| QG | Poste de commandement du jeu, où se trouve Fennec avec son ordinateur. |
| Rotation / planning | Ordre de passage des équipes aux postes, créneau par créneau. |
| Créneau | Période de 15 minutes pendant laquelle chaque équipe est à un poste. |
| Score | Points (de 0 à 10) obtenus par une équipe à une épreuve. |
| Classement | Liste des équipes ordonnée selon leur total de points. |
| Imprévu | Événement qui perturbe la rotation prévue : fermeture d’un poste ou retard d’une équipe. |
| MVP | Minimum Viable Product : première version du produit, minimale mais utile (voir [3.1](#exigences)). |
| Recette | Phase de vérification, par le client, que le produit livré respecte les exigences et les critères d’acceptation. |

---

<a id="annexe-a"></a>

## Annexe A : Synthèse des échanges avec le client

Échanges menés par écrit avec Fennec en octobre 2026. Les éléments suivants ont été confirmés par le client :

- **Contexte :** chef de troupe des Hérons (Wavre), environ 30 jeunes et 10 animateurs ; organisation de grands jeux avec une dizaine de postes dans les bois.
- **Situation actuelle :** rotation préparée sur feuille quadrillée ; scores annoncés par talkie-walkie, notés et additionnés à la main au QG ; incident du dernier camp (collision, 20 minutes d’attente, classement en retard d’une heure).
- **Situation idéale :** des équipes qui tournent sans bousculade, des épreuves de 15 minutes, et un suivi en direct depuis le QG, qui « changerait tout ».
- **Imprévus :** fermer un poste ou décaler une équipe, puis voir le planning se refaire tout seul sans toucher à ce qui est déjà joué.
- **Scores :** chaque épreuve donne de 0 à 10 points ; le classement doit se calculer tout seul.
- **Utilisation :** Fennec seul, au QG, sur ordinateur portable sur batterie, sans Internet.
- **Équipes :** généralement 6 à 12 équipes de 4 à 6 jeunes ; prochain grand jeu dans trois semaines, « La malédiction du capitaine Barbe-Grise ».
- **Périmètre :** exclusions confirmées : communication avec les animateurs (talkie-walkie) et contenu des épreuves (Fennec et son staff).

Les transcripts complets des échanges peuvent être joints au dossier sur demande.

---

<a id="annexe-b"></a>

## Annexe B : Maquette indicative de l’écran de suivi

Cette maquette illustre le besoin (suivi en direct et classement automatique) ; elle n’impose pas le design final. Exemple à 14h35 : les épreuves jouées affichent leur score entre parenthèses, les épreuves en cours sont en gras, les épreuves à venir n’affichent que l’heure. Elle correspond aux fonctionnalités [F-03](#f-03) et [F-05](#f-05).

### Planning

|  | Poste 1 | Poste 2 | Poste 3 | Poste 4 | Poste 5 | Poste 6 |
|---|---|---|---|---|---|---|
| **Équipe 1** | 14h00 (7 pts) | 14h15 (8 pts) | **14h30 (en cours)** | 14h45 | 15h00 | 15h15 |
| **Équipe 2** | 15h15 | 14h00 (9 pts) | 14h15 (4 pts) | **14h30 (en cours)** | 14h45 | 15h00 |
| **Équipe 3** | 15h00 | 15h15 | 14h00 (6 pts) | 14h15 (5 pts) | **14h30 (en cours)** | 14h45 |
| **Équipe 4** | 14h45 | 15h00 | 15h15 | 14h00 (8 pts) | 14h15 (9 pts) | **14h30 (en cours)** |
| **Équipe 5** | **14h30 (en cours)** | 14h45 | 15h00 | 15h15 | 14h00 (5 pts) | 14h15 (7 pts) |
| **Équipe 6** | 14h15 (6 pts) | **14h30 (en cours)** | 14h45 | 15h00 | 15h15 | 14h00 (10 pts) |

### Classement

| Rang | Équipe | Total |
|---|---|---|
| 1 | Équipe 4 | 17 |
| 2 | Équipe 6 | 16 |
| 3 | Équipe 1 | 15 |
| 4 | Équipe 2 | 13 |
| 5 | Équipe 5 | 12 |
| 6 | Équipe 3 | 11 |
