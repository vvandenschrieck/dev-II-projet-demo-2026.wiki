# Cahier des charges — Logiciel de monitoring (M. Durant)

> **Note concernant l'usage de l'IA.** Ce texte a été rédigé à la main, et corrigé sur base des commentaires de Claude Sonnet 5.5 portant sur la recherche d'incohérences et de zones d'ombre. La conversion au format Markdown a été réalisée par l'IA Claude (Anthropic), modèle Opus 5.5, le 9 octobre 2026, à partir de la version PDF v0.4, sans modification du contenu.

## Informations générales

**Auteurs du document :** M. Durant, M. Van den Schrieck

**Historique :**

| Version | Date | Modification | Usage IA
|---|---|---|---|
| v0.1 | 15/09/2026 | Version initiale | Aucun | 
| v0.2 | 01/10/2026 | Ajout de précisions concernant les tests à appliquer | Aucun | 
| v0.3 | 02/10/2026 | Identification de zones d'ombre et ajout de questions ouvertes | Relecture par Claude Sonnet 5.5 | 
| v0.4 | 04/10/2026 | Ajout des livrables | Aucun | 
| v0.5 | 09/10/2026 | Correction d'incohérences, ajout de la section validation | Incohérences repérées par Claude Sonnet 5.5. | 
| v0.6 | 09/10/2026 | Mise à jour des exigences suite à la conception du diagramme Use Case | Relecture par Claude Sonnet 5.5 | 
| v0.7 | 10/10/2026 | Ajout critère d'unicité des pages web | Aucun | 
| v0.8 | 16/10/2026 | Réponses aux questions ouvertes | Aucun | 
| v0.9 | 17/10/2026 | Modification du MVP : un test L7 apporte plus de valeur qu'un test L3, sans changer la complexité de l'implémentation | Changement suite à un questionnement de l'IA sur la qualité du MVP | 

 
**Validation par le client M. Durant :** Cahier des charges validé le 16 octobre 2026.

### Table des matières

1. [Contexte](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#1-contexte)
2. [Description générale](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#2-description-générale) (dont [règles métier](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#24-règles-métier) et [données](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#25-données))
3. Exigences [fonctionnelles](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#31-exigences-fonctionnelles) et [non fonctionnelles](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#32-exigences-non-fonctionnelles)
4. [Contraintes](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#4-contraintes)
5. [Enveloppe budgétaire](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#5-enveloppe-budgétaire)
6. [Planification et livrables](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#6-planification-et-livrables)
7. [Validation du projet](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#7--validation-du-projet)
8. [Questions ouvertes](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Cahier-des-charges#8-questions-ouvertes)


### Convention d'identification

| Élément | Format | Exemple |
|---|---|---|
| Règle métier | RM-xR | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité associée) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |

## 1. Contexte

### 1.1. Présentation du client

M. Durant, indépendante complémentaire, est active sur le marché du développement informatique depuis quelques années. Elle propose ses services à des particuliers, ASBL ou TPME.

M. Durant développe non seulement des sites web pour ses clients, mais elle assure aussi leur mise en production et leur maintenance.

### 1.2. Présentation du projet

M. Durant trouve que le monitoring des sites web qu'elle gère pour ses clients est pénible à effectuer en fonction de l'hétérogénéité des hébergements utilisés. Chaque hébergeur possède en effet sa propre interface de monitoring, si tant est qu'il en propose. M. Durant doit donc manuellement se connecter sur la plateforme propre à chaque hébergeur, vérifier l'état du site correspondant, ou bien doit elle-même effectuer des sondages manuels (ping, nmap, test manuel du site, …).

M. Durant souhaiterait disposer d'un outil lui permettant de réaliser toutes ces étapes depuis une seule et même interface.

Les parties prenantes du projet sont M. Durant, qui sera la seule utilisatrice de la solution développée. Le prestataire, EPHEC-TI, est représenté par M. Van den Schrieck.

### 1.3. Objectif du client

M. Durant estime passer une heure chaque jour à la surveillance des sites web. Elle espère, en automatisant ce processus, pouvoir se consacrer essentiellement au développement web et ainsi pouvoir répondre aux demandes de plus de clients.

Plus précisément, ses objectifs sont :

1. Vérification « en un coup d'œil » de l'état global des sites web.
2. Alerte automatisée en cas d'indisponibilité ou de perte de performance d'un site.
3. Facilité d'analyse : l'utilisatrice peut accéder à l'historique d'un site web pour comprendre l'origine du problème.

## 2. Description générale

### 2.1. Vue d'ensemble du produit

Le système à développer viendra s'insérer dans le processus de travail de M. Durant. Il devra donc tourner sur son poste de travail et s'intégrer avec ses outils professionnels, sans nécessiter l'achat de nouveau matériel.

### 2.2. Profils utilisateur

Ce produit est destiné à un seul utilisateur : M. Durant, commanditaire du projet. M. Durant est informaticienne, et est donc à l'aise avec les outils logiciels. Elle est désireuse d'une interface utilisateur efficace (ex. : interface TUI, raccourcis clavier, …).

### 2.3. Périmètre

Le produit visé doit permettre la surveillance de la disponibilité et des performances des sites web de la cliente sans toucher au code des sites/applications eux-mêmes. Les tests à appliquer sont des tests externes, le projet n'inclut pas l'instrumentation du code des sites web eux-mêmes.

### 2.4. Règles métier

- **RM-01** : Un site est considéré indisponible au niveau Layer 3 si moins de la moitié des sondes ICMP envoyées aboutissent (taux de succès < 50 %).
- **RM-02** : Un site est considéré indisponible au niveau Layer 4 si les ports 80 et 443 sont fermés ou filtrés au niveau de l'hôte.
- **RM-03** : Un site est considéré indisponible au niveau applicatif s'il est disponible au niveau Layer 3 et Layer 4 mais aucune de ses pages ne se charge, ou elles se chargent mais avec une erreur HTTP 4xx ou 5xx.
- **RM-04** : Un site est considéré partiellement indisponible au niveau applicatif si au moins une de ses pages ne se charge pas ou se charge avec une erreur HTTP 4xx ou 5xx mais que d'autres pages se chargent correctement.
- **RM-05** : Une batterie de tests de disponibilité contient les tests Layer 3, Layer 4 et applicatif.
- **RM-06** : Le statut global de disponibilité d'un site est défini sur base d'une batterie de tests de disponibilité. Un site est considéré comme disponible si tous les tests sont positifs. Il est partiellement indisponible si les tests Layer 3 et Layer 4 sont positifs mais certains tests applicatifs sont négatifs. Il est indisponible s'il est indisponible au niveau Layer 4 ou au niveau applicatif (une disponibilité L4 compense une indisponibilité L3 - cela indique probablement l'ICMP bloqué.)
- **RM-07** : Une batterie de tests de performances contient les tests suivants :
  - RTT vers l'hôte ;
  - temps de chargement de chaque page.
- **RM-08** : Un site web est considéré en « performances dégradées » dès qu'une de ces deux conditions est remplie. Sinon, il est considéré en « performances normales ».
  - Le RTT moyen au cours d'une période `RTT_SLOT` est supérieur à `RTT_MAX`. `RTT_SLOT` est de 30 minutes par défaut et `RTT_MAX` de 100 ms.
  - Une de ses pages a un temps de chargement moyen supérieur à `MAX_LOADING_TIME` secondes au cours d'un intervalle de temps de `TIME_SLOT` minutes. Sauf indication contraire, `MAX_LOADING_TIME` est de 0,5 seconde et `TIME_SLOT` de 30 minutes.

### 2.5. Données

> Note : le produit étant destiné à un seul utilisateur, les acteurs concernés par les opérations ne sont pas mentionnés.

- **D-01 Site** : Un site web est défini par son nom, son URI principale, et par la liste des URIs des pages à monitorer sur ce site.
  - *Volume* : 20 à 50 sites, chacun pouvant avoir entre 1 et 20 pages à surveiller.
  - *Conservation* : durée du contrat avec le client.
  - *Opérations* : ajout d'un site web, modification de son URI, ajout/retrait de page, suppression d'un site web.
- **D-02 Test de disponibilité** : Un test de disponibilité est défini par son type (layer 3, layer 4, applicatif), son timestamp, sa cible (site ou page web) et son résultat (OK/KO/inconnu).
  - *Volume* : dépend de la fréquence. Si fréquence = 1 test par 15 minutes par page, cela peut monter à 4 × 24 × 20, soit près de 2000 tests par jour pour un site de 20 pages.
  - *Conservation* : Un mois dans l'application, aggrégation ou archivage après. (voir Q-01)
  - *Opérations* : ajout d'un test, suppression d'un test lorsque sa durée de conservation est dépassée.
- **D-03 Test de performance** : Un test de performance est défini par son type (RTT ou chargement de page), son timestamp, sa cible (hôte ou page web) et son résultat (valeur ou inconnu).
  - *Volume* : dépend de la fréquence. Si fréquence = 1 test par 10 minutes par page, cela peut monter à 6 × 24 × 10, soit près de 1500 tests par jour pour un site de 10 pages.
  - *Conservation* : à définir avec le client (voir Q-01).
  - *Opérations* : ajout d'un test, suppression d'un test lorsque sa durée de conservation est dépassée.

## 3. Exigences

### 3.1. Exigences fonctionnelles

#### Vue d'ensemble et MVP

| ID | Fonctionnalité | Acteur(s) | Priorité |
|---|---|---|---|
| F-01 | Gérer les sites Web à surveiller | Utilisateur | Indispensable |
| F-02 | Consulter l'état global des sites web | Utilisateur | Indispensable |
| F-03 | Lancer un test sur un site web | Utilisateur | Indispensable |
| F-04 | Examiner l'historique d'un site web | Utilisateur | Souhaitable |
| F-05 | Recevoir une alerte en cas d'indisponibilité d'un site web | Utilisateur | Souhaitable |
| F-06 | Configurer les tests pour chaque site | Utilisateur | Optionnel |

Le MVP sera basé sur une version allégée des fonctionnalités F-01 à F-02 : le système permettra à l'utilisateur d'indiquer un ou plusieurs sites web à surveiller et lui donnera une vue d'ensemble de l'état global des sites web sur base d'une batterie de tests de disponibilité applicative sur la page principal.

Les fonctionnalités F-01 à F-03 sont détaillées ci-dessous sous forme d'exigences. Les autres fonctionnalités seront précisées au fur et à mesure de l'avancement du projet, après ajustement du périmètre et validation par M. Durant.

#### F-01 : Gérer les sites web à surveiller

L'utilisateur ajoute un site web à surveiller en précisant l'URI principale du site et en lui donnant un nom. Il ajoute ensuite les URIs des pages à surveiller. Il peut ensuite modifier ou supprimer des sites ou des pages.  

**Exigences :**

- **EF-01.1** Un site est ajouté dans le système avec son URI principal et un nom permettant de l'identifier de manière unique.  La première page est créée sur base de l'URI principal. 
- **EF-01.2** L'ajout ou la modification d'un site est refusé si le nom du site existe déjà dans le système.
  - *Critère d'acceptation* : le site dénommé « ClientABC » est déjà dans le système. L'ajout d'un nouveau site avec ce même nom est refusé.
- **EF-01.3** L'ajout ou la modification d'un site est refusé si l'URI principale est vide.
  - *Critère d'acceptation* : ajout URI vide ⇒ refus.
- **EF-01.4** L'utilisateur peut entrer des pages supplémentaires, identifiées par un nom de page unique pour ce site et par une URI.
  - *Critères d'acceptation* :
    - Sur le site « ClientABC », l'utilisateur ajoute une page « PageA » et une page « PageB ». Les deux pages sont correctement ajoutées.
    - Sur le site « ClientABC », l'utilisateur ajoute deux fois une page « PageA ». Le second ajout est refusé.
- **EF-01.5** L'utilisateur peut supprimer des pages associées à un site Web, à l'exception de sa page principale.
  - *Critères d'acceptation* :
    - Sur le site « ClientABC », l'utilisateur supprime la page PageA, qui existe dans le système.  Le retrait est effectué.
    - Sur le site « ClientABC », l'utilisateur supprime la page PageA, qui n'existe pas dans le système => refus
- **EF-01.6** Le système s'assure que les pages d'un site web sont toutes différentes (critère d'unicité = URL) 

**Données impliquées :** D-01 (données du site)

#### F-02 : Consulter l'état global des sites web

**Exigences :**

- **EF-02.1** L'utilisateur visualise sur un écran unique la liste des sites web avec leur statut au niveau de disponibilité (RM-06) et de performance (RM-08).
- **EF-02.2** L'écran indique l'horodatage du dernier test de chaque site.
- **EF-02.3** L'affichage est rafraîchi automatiquement à chaque nouveau résultat, sans action de l'utilisateur.
- **EF-02.4** Les sites présentant un souci sont visuellement mis en évidence.

**Données impliquées :** D-01 (données du site), D-02 (données de test de disponibilité), D-03 (données de test de performance)

#### F-03 : Lancer un test sur un site web

- **EF-03.1** Lorsque l'utilisateur le demande, une batterie de tests de disponibilité est lancée sur un site et le statut de ce site est mis à jour en fonction des résultats (D-02).
- **EF-03.2** Les tests de disponibilité sont appliqués sur un site dans l'ordre Layer 3 – Layer 4 – Applicatif. Si un test Layer 4 échoue, la batterie de tests s'arrête.
- **EF-03.3** Lorsque l'utilisateur le demande, une batterie de tests de performance est lancée sur un site et le statut de ce site est mis à jour en fonction des résultats (D-03).
- **EF-03.4** L'utilisateur peut également déclencher une batterie de tests sur l'ensemble des sites.
- **EF-03.5** Un test qui dépasse un délai maximal (timeout, à définir, voir Q-07) est considéré en échec.
- **EF-03.6** Le système ne modifie ni n'instrumente le code des sites surveillés (périmètre 2.3).
- **EF-03.7** Le système lance périodiquement des batteries de tests complets (disponibilité et performances) sur l'ensemble des sites.
- **EF-03.8** La fréquence de test est configurable, avec une valeur de 10 minutes par défaut.

### 3.2. Exigences non fonctionnelles

- **ENF-01** Le système s'exécute sur le poste de travail de M. Durant, sans achat de matériel supplémentaire.
  - *Critère d'acceptation* : installation et exécution réussies sur le poste cible.
- **ENF-02** Le code source est fourni sous licence Open Source. Toutes ses dépendances doivent également l'être.
- **ENF-03** Le système doit tourner de manière autonome dès que le poste de travail est allumé, et même si l'interface utilisateur n'est pas active.
  - *Critère d'acceptation* : après redémarrage, le système est démarré et les tests périodiques sont effectués.
- **ENF-04** L'interface utilisateur principale est une Terminal User Interface puisque M. Durant travaille essentiellement en console.
- **ENF-05** Une interface passive de type « dashboard » (GUI) est disponible sur une fenêtre séparée, permettant à M. Durant d'afficher le statut des sites sur un de ses écrans secondaires.
- **ENF-06** Le code est écrit selon les règles de l'art pour permettre une maintenance aisée par M. Durant.
- **ENF-07** Une documentation utilisateur est fournie pour permettre une bonne prise en main par l'utilisatrice.
- **ENF-08** Une documentation développeur est fournie pour permettre la maintenance technique autonome.

## 4. Contraintes

La cliente souhaite que le développement de l'application soit effectué en Python, puisque c'est le langage avec lequel elle se sent le plus à l'aise, et qu'elle souhaite être en mesure de maintenir l'application une fois mise en production.

Les données doivent être traitées dans le respect du RGPD.

## 5. Enveloppe budgétaire

Le prestataire et le client se mettent d'accord sur un budget correspondant à 30 heures-hommes de développement à 100 euros/h HTVA, soit 3000 euros.

L'avancement du projet et de l'enveloppe attribuée seront revus une fois le MVP réalisé et le périmètre du produit sera ajusté en fonction.

## 6. Planification et livrables

Le projet est prévu sur une période de 2 mois, par itérations de 2 semaines. Chaque itération donnera lieu à une démonstration de l'état d'avancement, les vendredis des semaines paires à 11h, et à un ajustement des demandes en fonction de cet avancement.

- **L-01** Le code source sera fourni sur un repository GitHub public, sous licence MIT.
- **L-02** Un guide d'utilisation reprenant l'ensemble des fonctionnalités disponibles, à destination de M. Durant.
- **L-03** L'application sera également disponible sous forme de package exécutable, installable rapidement. Un guide d'installation l'accompagnera.
- **L-04** La documentation du projet sous forme de wiki GitHub : diagrammes de conception (Use Case, séquence, classe, architecture) avec les notes et justifications associées, conventions de codage, et documentation du code (historique Git, commentaires, …).

## 7.  Validation du projet

Le projet sera considéré comme terminé lorsque : 
- Le prestataire aura démontré que les critères d'acceptation sont couverts par des tests logiciels ou manuels, et qu'ils sont remplis. 
- La cliente a pu également valider les fonctionnalités lors d'une démo finale où elle aura pu elle-même tester l'outil
- Les livrables auront été remis.  

## 8. Questions ouvertes

| ID | Question | À poser à | Éléments impactés | Statut |
|---|---|---|---|---|
| Q-01 | Quelle fréquence pour les tests ? Cela a un impact sur le volume de données à sauvegarder. Quelle est la durée de l'historique à maintenir ? | M. Durant | D-02 | Réponse 16/10 : Par défaut, un test toutes les 15 minutes.  L'historique doit être navigable au moins sur un mois.  Par après, les données pourraient être agrégées ou archivées. |
| Q-02 | Que faire si un hébergeur bloque les sondes ICMP ? Un site sera déclaré indisponible alors qu'il est peut-être tout à fait fonctionnel. | M. Durant | RM-01, RM-06, EF-03.2 | Réponse 16/10 : Compléter avec test Layer 4 |
| Q-03 | Comment le temps de chargement applicatif doit-il être mesuré ? Chargement du HTML uniquement, ou bien de l'ensemble des ressources de la page dans le navigateur ? Faut-il suivre les redirections ? | M. Durant | RM-03, RM-04, RM-08 | 16/10 : Réflexion en cours, la réponse sera apportée en cours de projet.  En attendant : Simple mesure de la première réponse HTTP. |
| Q-04 | Pour la disponibilité Layer 3, quels sont les paramétrages à prévoir ? Nombre/fréquences des sondes ? Quel taux de réussite ? | M. Durant | RM-01 | Réponse 16/10 : Envoi de 6 sondes, test OK si min. 50% de réussite |
| Q-05 | Comment l'hôte est-il déduit de l'URL ? Comment gérer la résolution DNS, IPv4/IPv6, plusieurs IP et les sites derrière un CDN ? | M. Durant | RM-01, RM-02 | Réponse 16/10 : Faire une résolution DNS IPv4 et appliquer le test sur la première IP reçue. IPv6 pourrait être traité ultérieurement. |
| Q-06 | RGPD : quelles données personnelles sont réellement traitées (URL clients, logs) ? La conservation « durée du contrat » est-elle compatible ? | M. Durant | Contraintes, D-01 | Ouverte |
| Q-07 | Timeout : Après combien de temps sans réponse un test est-il considéré comme échoué? | M. Durant | EF-03.5 | Ouverte |
