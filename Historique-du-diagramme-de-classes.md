# Diagramme de classes du projet-démo — Historique des versions

> **Usage de l'IA.** La démarche de conception a été pilotée par l'enseignante, qui a confronté sa propre version papier du diagramme de classes aux propositions de l'IA Claude (Anthropic), modèle Opus 5.5. Chaque révision est née de ses questions et de ses objections. Le texte de ce document a été rédigé par l'IA le 16 octobre 2026, à partir de ces échanges, du cahier des charges v0.7 et des fiches Use Case F-01a, F-01b et F-03, puis relu et ajusté par l'enseignante.

Le diagramme de classes du projet-démo est passé par sept versions. Chaque révision part d'une question posée sur la version précédente, et la plupart des révisions ont **simplifié** le modèle plutôt que de l'enrichir ; la dernière l'a complété là où les diagrammes de séquence ont montré des manques. Ce document conserve chaque version et la justification de chaque changement, pour servir d'exemple de démarche de conception itérative.

## Vue d'ensemble

La v0.7 est la version de référence : 15 classes (dont 5 énumérations), contre 19 classes (dont 6 énumérations) en v0.1, domaine et exécution réunis. Les deux modules de fonctions apparus en v0.2 et v0.3 ont disparu depuis.

| Version | Changement principal | Question qui l'a déclenché |
| --- | --- | --- |
| v0.7 | Méthodes manquantes ajoutées (accès en lecture, ajouter, interrompue, site(nom)) ; couches testées par site ; historique d'une page | Les diagrammes de séquence de F-03, puis « Peut-on configurer les testeurs par site ? » et « Peut-on afficher l'historique d'une page ? » |
| v0.6 | Le lancement de la batterie passe dans Site ; le module execution disparaît ; Testeur rattaché au domaine | « Je ne vois toujours pas pourquoi les batteries de tests ne peuvent pas être lancées dans Site. » |
| v0.5 | Les statuts passent dans Site (module evaluation supprimé) ; EtapeBatterie remplacée par Couche.bloquante | « Qu'est-ce que ça apporte de mettre evaluation à part de Site ? » et « À quoi sert EtapeBatterie ? » |
| v0.4 | `ConfigurationTests` devient un objet de valeurs sans associations ; `BatterieTests` est conservée | « BatterieTests et ConfigurationTests sont-ils indispensables ? » |
| v0.3 | La classe `ExecuteurBatterie` est remplacée par la fonction `lancer_batterie` du module `execution` | « Ne pourrait-on pas laisser le rôle de "ExécuteurBatterie" à la classe Site ? » |
| v0.2 | Une mesure par couche (L3, L4, L7) ; les deux classes de résultats fusionnent en `Mesure` ; la règle d'arrêt passe dans `EtapeBatterie` | « Si on a des tests de performance et de disponibilité pour chaque couche, ne pourrait-on pas regrouper ces deux concepts ? », et la discussion sur les testeurs sans état |
| v0.1 | Ébauche initiale du domaine, puis des classes d'exécution des tests | Demande d'une ébauche à partir du cahier des charges v0.7 |

## Version 0.1 : traduire le cahier des charges

La v0.1 transpose presque mot pour mot les données D-01 à D-03 du cahier des charges, puis ajoute les classes qui exécutent les tests selon le patron Stratégie. Elle a été produite en deux temps : le domaine d'abord, l'exécution ensuite.

*Diagramme du domaine v0.1*

```mermaid
classDiagram
    direction TB

    class RegistreSites

    class Site {
        -nom: str
        -uri_principale: str
        -/statut_disponibilite: StatutDisponibilite
        -/statut_performance: StatutPerformance
    }

    class Page {
        -nom: str
        -uri: str
    }

    class ConfigurationTests {
        -frequence_min: int = 10
        -timeout_s: float
        -rtt_max_ms: float = 100
        -rtt_slot_min: int = 30
        -max_loading_time_s: float = 0.5
        -time_slot_min: int = 30
    }

    class BatterieTests {
        -horodatage: datetime
        -declenchement: Declenchement
    }

    class ResultatTest {
        <<abstract>>
        -horodatage: datetime
    }

    class ResultatDisponibilite {
        -niveau: NiveauDisponibilite
        -verdict: Verdict
    }

    class ResultatPerformance {
        -mesure: TypeMesure
        -valeur: float | None
    }

    class NiveauDisponibilite {
        <<enumeration>>
        LAYER3
        LAYER4
        APPLICATIF
    }
    class Verdict {
        <<enumeration>>
        OK
        KO
        INCONNU
    }
    class TypeMesure {
        <<enumeration>>
        RTT
        CHARGEMENT
    }
    class Declenchement {
        <<enumeration>>
        MANUEL
        PERIODIQUE
    }
    class StatutDisponibilite {
        <<enumeration>>
        DISPONIBLE
        PARTIELLEMENT_INDISPONIBLE
        INDISPONIBLE
        INCONNU
    }
    class StatutPerformance {
        <<enumeration>>
        NORMALES
        DEGRADEES
        INCONNU
    }

    RegistreSites "1" *-- "0..*" Site : sites
    RegistreSites "1" --> "1" ConfigurationTests : configuration par défaut
    Site "1" *-- "1..*" Page : pages
    Site "1" --> "0..1" ConfigurationTests : configuration spécifique (F-06)
    Site "1" *-- "0..*" BatterieTests : historique
    BatterieTests "1" *-- "1..*" ResultatTest : résultats
    ResultatTest "0..*" --> "0..1" Page : page testée
    ResultatTest <|-- ResultatDisponibilite
    ResultatTest <|-- ResultatPerformance
```

**Choix de modélisation du domaine**

- **`ResultatTest` plutôt que `Test`** : un objet représente le résultat d'un test, pas l'action de tester, et le nom évite la confusion avec les tests unitaires.
- **`BatterieTests` comme classe** : RM-05 à RM-07 raisonnent par batterie, et l'arrêt anticipé d'EF-03.2 porte sur une batterie.
- **Héritage `ResultatDisponibilite` / `ResultatPerformance`** : les deux partagent horodatage et page testée, mais l'un porte un verdict (OK, KO, inconnu), l'autre une valeur mesurée (D-02, D-03).
- **Statuts dérivés** (`/statut_disponibilite`, `/statut_performance`) : calculés à partir des résultats (RM-06, RM-08), jamais stockés.
- **Page testée en 0..1** : les tests L3, L4 et RTT visent l'hôte, les tests applicatifs visent une page.
- **`ConfigurationTests`** associée au registre (valeurs par défaut) et, en option, à chaque site (F-06).

*Classes d'exécution des tests v0.1*

```mermaid
classDiagram
    direction TB

    class ExecuteurBatterie {
        -testeurs: list[Testeur]
        -configuration: ConfigurationTests
        -horloge: Callable[[], datetime]
        +executer(site: Site, declenchement: Declenchement) BatterieTests
    }

    class Testeur {
        <<abstract>>
        +est_bloquant() bool
        +executer(site: Site, timeout_s: float, horodatage: datetime)* list[ResultatTest]
    }

    class TesteurPing {
        -nb_sondes: int
        +est_bloquant() bool
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[ResultatTest]
    }

    class TesteurPort {
        -ports: tuple[int, ...]
        +est_bloquant() bool
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[ResultatTest]
    }

    class TesteurHttp {
        +est_bloquant() bool
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[ResultatTest]
    }

    ExecuteurBatterie "1" o-- "1..*" Testeur : testeurs (ordre L3, L4, HTTP)
    ExecuteurBatterie --> "1" ConfigurationTests : configuration
    Testeur <|-- TesteurPing
    Testeur <|-- TesteurPort
    Testeur <|-- TesteurHttp
    ExecuteurBatterie ..> BatterieTests : crée
    ExecuteurBatterie ..> Site : utilise
    Testeur ..> ResultatTest : crée

    class ConfigurationTests
    class BatterieTests
    class Site
    class ResultatTest {
        <<abstract>>
    }
```

**Choix de conception pour l'exécution**

- **`ExecuteurBatterie`** orchestre : ordre des tests, arrêt après un échec bloquant, construction de la batterie. Il ne connaît pas le réseau.
- **`Testeur`** abstrait, avec trois stratégies concrètes (`TesteurPing`, `TesteurPort`, `TesteurHttp`) de même signature. Chaque testeur indique s'il est bloquant (`est_bloquant()`).
- **Testeurs et horloge injectés** dans le constructeur, pour pouvoir tester la règle d'arrêt sans réseau et fixer l'instant dans les tests.

Trois points de cette version ont ensuite été remis en question : la séparation en deux classes de résultats, la place de la règle d'arrêt dans le testeur, et l'existence d'une classe dont la seule méthode est `executer`.

## De v0.1 à v0.2 : une mesure par couche

La v0.2 repose sur une observation de l'enseignante : chaque couche donne à la fois une disponibilité et une performance, en une seule opération réseau. Le modèle des résultats se simplifie, et le domaine et l'exécution sont réunis dans un seul diagramme.

| Couche | Disponibilité | Performance |
| --- | --- | --- |
| L3 (réseau) | Réponse à l'écho ICMP | RTT du ping |
| L4 (transport) | Connexion TCP établie | Durée de la poignée de main |
| L7 (application) | Code HTTP 2xx ou 3xx | Temps de chargement de la page |

*Diagramme de classes complet v0.2*

```mermaid
classDiagram
    direction TB

    class RegistreSites

    class Site {
        -nom: str
        -uri_principale: str
        -/statut_disponibilite: StatutDisponibilite
        -/statut_performance: StatutPerformance
    }

    class Page {
        -nom: str
        -uri: str
    }

    class ConfigurationTests {
        -frequence_min: int = 10
        -timeout_s: float
        -fenetre_performance_min: int = 30
        -seuil_l3_s: float = 0.1
        -seuil_l4_s: float
        -seuil_l7_s: float = 0.5
    }

    class BatterieTests {
        -horodatage: datetime
        -declenchement: Declenchement
    }

    class Mesure {
        -horodatage: datetime
        -couche: Couche
        -verdict: Verdict
        -duree_s: float | None
        -diagnostic: str | None
    }

    class Couche {
        <<enumeration>>
        L3
        L4
        L7
    }
    class Verdict {
        <<enumeration>>
        OK
        KO
        INCONNU
    }
    class Declenchement {
        <<enumeration>>
        MANUEL
        PERIODIQUE
    }
    class StatutDisponibilite {
        <<enumeration>>
        DISPONIBLE
        PARTIELLEMENT_INDISPONIBLE
        INDISPONIBLE
        INCONNU
    }
    class StatutPerformance {
        <<enumeration>>
        NORMALES
        DEGRADEES
        INCONNU
    }

    RegistreSites "1" *-- "0..*" Site : sites
    RegistreSites "1" --> "1" ConfigurationTests : configuration par défaut
    Site "1" *-- "1..*" Page : pages
    Site "1" --> "0..1" ConfigurationTests : configuration spécifique (F-06)
    Site "1" *-- "0..*" BatterieTests : historique
    BatterieTests "1" *-- "1..*" Mesure : mesures
    Mesure "0..*" --> "0..1" Page : page testée (L7)

    class ExecuteurBatterie {
        -etapes: list[EtapeBatterie]
        -configuration: ConfigurationTests
        -horloge: Callable[[], datetime]
        +executer(site: Site, declenchement: Declenchement) BatterieTests
    }

    class EtapeBatterie {
        <<dataclass frozen>>
        -testeur: Testeur
        -bloquant: bool
    }

    class Testeur {
        <<abstract>>
        +executer(site: Site, timeout_s: float, horodatage: datetime)* list[Mesure]
    }

    class TesteurIcmp {
        -nb_sondes: int = 3
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurTcp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurHttp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    ExecuteurBatterie "1" o-- "1..*" EtapeBatterie : étapes (ordre L3, L4, L7)
    EtapeBatterie "0..*" --> "1" Testeur : testeur
    ExecuteurBatterie --> "1" ConfigurationTests : configuration
    Testeur <|-- TesteurIcmp
    Testeur <|-- TesteurTcp
    Testeur <|-- TesteurHttp
    ExecuteurBatterie ..> BatterieTests : crée
    ExecuteurBatterie ..> Site : utilise
    Testeur ..> Mesure : crée

    class evaluation {
        <<module>>
        +evaluer_disponibilite(mesures: list[Mesure]) StatutDisponibilite
        +evaluer_performance(mesures: list[Mesure], maintenant: datetime, config: ConfigurationTests) StatutPerformance
    }
    Site ..> evaluation : calcule ses statuts
```

**Changements et justifications**

| Changement | Justification |
| --- | --- |
| `ResultatDisponibilite` et `ResultatPerformance` fusionnent en `Mesure` (couche, verdict, durée) ; l'héritage disparaît du domaine | Chaque mesure porte désormais les deux informations ; deux classes n'auraient plus rien de différent. |
| `NiveauDisponibilite` et `TypeMesure` remplacées par une seule énumération `Couche` (L3, L4, L7) | Une même notion, la couche, décrit les deux familles de tests. HTTP relève de la couche 7, pas 5. |
| Nouvel attribut `Mesure.diagnostic` | Distinguer un port fermé (refus immédiat) d'un port filtré (aucune réponse), ou garder le code HTTP, sert l'objectif 3 du cahier des charges (« facilité d'analyse »). |
| `ConfigurationTests` : un seuil par couche, tous en secondes, une seule fenêtre de performance | Le cahier des charges mélangeait millisecondes et secondes dans le même champ `valeur` ; la mesure L4 demande un nouveau seuil. |
| Nouvelle classe `EtapeBatterie` (testeur, bloquant) ; `est_bloquant()` retiré des testeurs | Qu'un échec arrête la batterie est une règle de la batterie (EF-03.2), pas une propriété du ping. Cela permet de rendre L3 non bloquant (réponse à Q-02) sans toucher à aucune classe. |
| `TesteurPing` et `TesteurPort` renommés `TesteurIcmp` et `TesteurTcp` ; plus d'attribut `ports` | Les noms suivent le protocole. Le port se déduit du schéma de l'URI (443 pour https, 80 pour http, ou port explicite). |
| Nouveau module `evaluation` : `evaluer_disponibilite` et `evaluer_performance` | Les deux statuts ne se calculent pas pareil : RM-06 lit la dernière batterie, RM-08 une fenêtre de temps. Ce sont des fonctions pures, testables sans réseau ni horloge. |

La discussion qui a précédé cette version a aussi posé la question des classes représentants les testeurs (ping, TCP, HTTP). Ces classe sont sans états, est-ce intéressant de les garder, ou peut-on travailler avec de simples fonctions ? Le diagramme garde des classes, qui illustrent l'héritage et le polymorphisme ; une écriture par fonctions serait une alternative tout aussi valable. Le choix de garder les classes se fait pour des raisons pédagogiques.

## De v0.2 à v0.3 : une fonction plutôt qu'un exécuteur

La v0.2 confiait le lancement des tests à une classe dédiée, `ExecuteurBatterie`. La question de cette révision : ce rôle pourrait-il revenir à `Site`, qui détient déjà l'URI et les pages ?

Trois emplacements pour ce rôle ont été comparés. Le tableau montre pourquoi le rôle ne va pas dans `Site`, et pourquoi la classe dédiée devient une simple fonction, `lancer_batterie`, dans le module `execution`. Seule autre modification : `Site` gagne la méthode `enregistrer(batterie)` ; le reste du diagramme ne change pas.

| Option | Avantage | Inconvénient | Décision |
| --- | --- | --- | --- |
| Dans `Site` | `Site` détient l'URI et les pages (« expert en information », GRASP) | `Site` devrait recevoir testeurs, configuration et horloge, et porter l'ordre des tests et la règle d'arrêt, qui relèvent de l'orchestration et non des données d'un site. | Rejetée |
| Classe `ExecuteurBatterie` (v0.2) | Orchestration séparée des données du site (« fabrication pure », GRASP) | Une classe dont la seule méthode, en plus du constructeur, est `executer` : une fonction déguisée | Remplacée |
| Fonction `lancer_batterie` | Même séparation que la classe, sans l'enveloppe | Aucun notable | Retenue |

*Diagramme de classes complet v0.3*

```mermaid
classDiagram
    direction TB

    class RegistreSites

    class Site {
        -nom: str
        -uri_principale: str
        -/statut_disponibilite: StatutDisponibilite
        -/statut_performance: StatutPerformance
        +enregistrer(batterie: BatterieTests)
    }

    class Page {
        -nom: str
        -uri: str
    }

    class ConfigurationTests {
        -frequence_min: int = 10
        -timeout_s: float
        -fenetre_performance_min: int = 30
        -seuil_l3_s: float = 0.1
        -seuil_l4_s: float
        -seuil_l7_s: float = 0.5
    }

    class BatterieTests {
        -horodatage: datetime
        -declenchement: Declenchement
    }

    class Mesure {
        -horodatage: datetime
        -couche: Couche
        -verdict: Verdict
        -duree_s: float | None
        -diagnostic: str | None
    }

    class Couche {
        <<enumeration>>
        L3
        L4
        L7
    }
    class Verdict {
        <<enumeration>>
        OK
        KO
        INCONNU
    }
    class Declenchement {
        <<enumeration>>
        MANUEL
        PERIODIQUE
    }
    class StatutDisponibilite {
        <<enumeration>>
        DISPONIBLE
        PARTIELLEMENT_INDISPONIBLE
        INDISPONIBLE
        INCONNU
    }
    class StatutPerformance {
        <<enumeration>>
        NORMALES
        DEGRADEES
        INCONNU
    }

    RegistreSites "1" *-- "0..*" Site : sites
    RegistreSites "1" --> "1" ConfigurationTests : configuration par défaut
    Site "1" *-- "1..*" Page : pages
    Site "1" --> "0..1" ConfigurationTests : configuration spécifique (F-06)
    Site "1" *-- "0..*" BatterieTests : historique
    BatterieTests "1" *-- "1..*" Mesure : mesures
    Mesure "0..*" --> "0..1" Page : page testée (L7)

    class execution {
        <<module>>
        +lancer_batterie(site: Site, etapes: list[EtapeBatterie], config: ConfigurationTests, declenchement: Declenchement, horloge: Callable[[], datetime]) BatterieTests
    }

    class EtapeBatterie {
        <<dataclass frozen>>
        -testeur: Testeur
        -bloquant: bool
    }

    class Testeur {
        <<abstract>>
        +executer(site: Site, timeout_s: float, horodatage: datetime)* list[Mesure]
    }

    class TesteurIcmp {
        -nb_sondes: int = 3
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurTcp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurHttp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    execution ..> EtapeBatterie : parcourt (ordre L3, L4, L7)
    EtapeBatterie "0..*" --> "1" Testeur : testeur
    execution ..> ConfigurationTests : utilise
    Testeur <|-- TesteurIcmp
    Testeur <|-- TesteurTcp
    Testeur <|-- TesteurHttp
    execution ..> BatterieTests : crée
    execution ..> Site : enregistre la batterie
    Testeur ..> Mesure : crée

    class evaluation {
        <<module>>
        +evaluer_disponibilite(mesures: list[Mesure]) StatutDisponibilite
        +evaluer_performance(mesures: list[Mesure], maintenant: datetime, config: ConfigurationTests) StatutPerformance
    }
    Site ..> evaluation : calcule ses statuts
```

**Conséquences dans le diagramme**

- Les liens de `execution` deviennent des dépendances (pointillés) : la fonction reçoit tout en paramètre et ne garde rien entre deux appels.
- Le diagramme montre désormais deux modules de fonctions (`execution` et `evaluation`). Le stéréotype « module » n'est pas standard en UML, mais il est d'usage courant pour représenter un module Python.
- `lancer_batterie` est appelée par le planificateur (tests périodiques) et par l'interface (test à la demande).

## De v0.3 à v0.4 : retirer ce qui ne porte rien

La v0.3 contenait encore deux classes dont l'utilité n'allait pas de soi : `BatterieTests` et `ConfigurationTests`. Sont-elles indispensables ? Pour trancher, un critère : une classe mérite sa place si elle porte un concept du métier, une règle à garantir ou un comportement. Appliqué aux deux classes, il conduit à conserver `BatterieTests` et à réduire `ConfigurationTests` à un simple objet de valeurs, sans associations.

*Diagramme de classes complet v0.4*

```mermaid
classDiagram
    direction TB

    class RegistreSites

    class Site {
        -nom: str
        -uri_principale: str
        -/statut_disponibilite: StatutDisponibilite
        -/statut_performance: StatutPerformance
        +enregistrer(batterie: BatterieTests)
    }

    class Page {
        -nom: str
        -uri: str
    }

    class ConfigurationTests {
        <<dataclass frozen>>
        -timeout_s: float
        -fenetre_performance_min: int = 30
        -seuil_l3_s: float = 0.1
        -seuil_l4_s: float
        -seuil_l7_s: float = 0.5
    }

    class BatterieTests {
        -horodatage: datetime
        -declenchement: Declenchement
    }

    class Mesure {
        -horodatage: datetime
        -couche: Couche
        -verdict: Verdict
        -duree_s: float | None
        -diagnostic: str | None
    }

    class Couche {
        <<enumeration>>
        L3
        L4
        L7
    }
    class Verdict {
        <<enumeration>>
        OK
        KO
        INCONNU
    }
    class Declenchement {
        <<enumeration>>
        MANUEL
        PERIODIQUE
    }
    class StatutDisponibilite {
        <<enumeration>>
        DISPONIBLE
        PARTIELLEMENT_INDISPONIBLE
        INDISPONIBLE
        INCONNU
    }
    class StatutPerformance {
        <<enumeration>>
        NORMALES
        DEGRADEES
        INCONNU
    }

    RegistreSites "1" *-- "0..*" Site : sites
    Site "1" *-- "1..*" Page : pages
    Site "1" *-- "0..*" BatterieTests : historique
    BatterieTests "1" *-- "1..*" Mesure : mesures
    Mesure "0..*" --> "0..1" Page : page testée (L7)

    class execution {
        <<module>>
        +lancer_batterie(site: Site, etapes: list[EtapeBatterie], config: ConfigurationTests, declenchement: Declenchement, horloge: Callable[[], datetime]) BatterieTests
    }

    class EtapeBatterie {
        <<dataclass frozen>>
        -testeur: Testeur
        -bloquant: bool
    }

    class Testeur {
        <<abstract>>
        +executer(site: Site, timeout_s: float, horodatage: datetime)* list[Mesure]
    }

    class TesteurIcmp {
        -nb_sondes: int = 3
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurTcp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurHttp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    execution ..> EtapeBatterie : parcourt (ordre L3, L4, L7)
    EtapeBatterie "0..*" --> "1" Testeur : testeur
    execution ..> ConfigurationTests : utilise (timeout)
    Testeur <|-- TesteurIcmp
    Testeur <|-- TesteurTcp
    Testeur <|-- TesteurHttp
    execution ..> BatterieTests : crée
    execution ..> Site : enregistre la batterie
    Testeur ..> Mesure : crée

    class evaluation {
        <<module>>
        +evaluer_disponibilite(mesures: list[Mesure]) StatutDisponibilite
        +evaluer_performance(mesures: list[Mesure], maintenant: datetime, config: ConfigurationTests) StatutPerformance
    }
    Site ..> evaluation : calcule ses statuts
    evaluation ..> ConfigurationTests : utilise (seuils, fenêtre)

    note for BatterieTests "Facultative pour le MVP (L3 seul :\nune mesure par batterie)"
```

| Classe | Ce qu'elle porte | Décision |
| --- | --- | --- |
| `BatterieTests` | Le vocabulaire de la cliente (RM-05 à RM-07) ; un calcul simple de RM-06 sur la dernière batterie, sans mélanger des mesures d'âges différents après un arrêt anticipé ; un regroupement naturel pour l'historique (F-04) | Conservée. Facultative pour le MVP, où une batterie ne contient qu'une mesure L3. |
| `ConfigurationTests` | Des valeurs seulement, sans règle ni comportement | Allégée en `dataclass` figée, passée en paramètre. |

**Changements apportés à `ConfigurationTests`**

- **Associations avec `RegistreSites` et `Site` supprimées.** La configuration par site relève de F-06, fonctionnalité optionnelle : inutile de la modéliser maintenant.
- **Attribut `frequence_min` retiré.** Seul le planificateur l'utilise ; il n'a pas sa place dans un objet lu par le domaine.
- **Dépendances rendues explicites.** `execution` lit le délai maximal ; `evaluation` lit les seuils et la fenêtre de performance.
- **Pour le MVP**, de simples constantes dans un module `config.py` suffiraient. La classe redevient utile quand la cliente veut modifier ces valeurs depuis l'interface (EF-03.8) et les retrouver au redémarrage.

## De v0.4 à v0.5 : les règles rejoignent les données

Deux questions ont mené à la v0.5. Qu'apporte le module `evaluation`, séparé de `Site` ? Et à quoi sert `EtapeBatterie`, qui n'est reliée à rien dans le domaine ? Dans les deux cas, la réponse a conduit à ramener une règle du cahier des charges dans la classe qui détient les données concernées.

*Diagramme de classes complet v0.5*

```mermaid
classDiagram
    direction TB

    class RegistreSites

    class Site {
        -nom: str
        -uri_principale: str
        +/statut_disponibilite: StatutDisponibilite
        +enregistrer(batterie: BatterieTests)
        +statut_performance(config: ConfigurationTests) StatutPerformance
    }

    class Page {
        -nom: str
        -uri: str
    }

    class ConfigurationTests {
        <<dataclass frozen>>
        -timeout_s: float
        -fenetre_performance_min: int = 30
        -seuil_l3_s: float = 0.1
        -seuil_l4_s: float
        -seuil_l7_s: float = 0.5
    }

    class BatterieTests {
        -horodatage: datetime
        -declenchement: Declenchement
    }

    class Mesure {
        -horodatage: datetime
        -couche: Couche
        -verdict: Verdict
        -duree_s: float | None
        -diagnostic: str | None
    }

    class Couche {
        <<enumeration>>
        L3
        L4
        L7
        +/bloquante: bool
    }
    class Verdict {
        <<enumeration>>
        OK
        KO
        INCONNU
    }
    class Declenchement {
        <<enumeration>>
        MANUEL
        PERIODIQUE
    }
    class StatutDisponibilite {
        <<enumeration>>
        DISPONIBLE
        PARTIELLEMENT_INDISPONIBLE
        INDISPONIBLE
        INCONNU
    }
    class StatutPerformance {
        <<enumeration>>
        NORMALES
        DEGRADEES
        INCONNU
    }

    RegistreSites "1" *-- "0..*" Site : sites
    Site "1" *-- "1..*" Page : pages
    Site "1" *-- "0..*" BatterieTests : historique
    BatterieTests "1" *-- "1..*" Mesure : mesures
    Mesure "0..*" --> "0..1" Page : page testée (L7)

    class execution {
        <<module>>
        +lancer_batterie(site: Site, testeurs: list[Testeur], config: ConfigurationTests, declenchement: Declenchement, horloge: Callable[[], datetime]) BatterieTests
    }

    class Testeur {
        <<abstract>>
        +executer(site: Site, timeout_s: float, horodatage: datetime)* list[Mesure]
    }

    class TesteurIcmp {
        -nb_sondes: int = 3
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurTcp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    class TesteurHttp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    execution ..> Testeur : utilise (ordre L3, L4, L7)
    execution ..> ConfigurationTests : utilise (timeout)
    Testeur <|-- TesteurIcmp
    Testeur <|-- TesteurTcp
    Testeur <|-- TesteurHttp
    execution ..> BatterieTests : crée
    execution ..> Site : enregistre la batterie
    Testeur ..> Mesure : crée

    Site ..> ConfigurationTests : utilise (seuils, fenêtre)
    execution ..> Couche : lit bloquante (EF-03.2)

    note for BatterieTests "Facultative pour le MVP (L3 seul :\nune mesure par batterie)"
    note for Site "statut_performance : moyennes sur la fenêtre\nqui précède la dernière batterie (RM-08)"
```

| Changement | Justification |
| --- | --- |
| Module `evaluation` supprimé ; les deux statuts deviennent des membres de `Site` | Le cahier des charges définit le statut d'un site (RM-06, RM-08) et F-02 affiche des sites. L'appelant interroge le site sans connaître sa structure interne, et un site sans batterie renvoie `INCONNU`. Garder les calculs hors des classes qui portent les données aurait produit un « modèle anémique ». |
| Fenêtre de performance ancrée sur la dernière batterie, et non sur l'instant présent (décision de l'enseignante) | Ancré sur l'instant présent, le statut changerait sans nouvelle mesure et exigerait un paramètre `maintenant` ; le rafraîchissement d'EF-02.3 ne suffirait plus. Ancré sur la dernière batterie, il ne change qu'avec une nouvelle batterie, et l'horodatage affiché (EF-02.2) signale des données anciennes. |
| `statut_disponibilite` est une propriété ; `statut_performance(config)` une méthode | Le calcul de performance a besoin des seuils. La configuration est passée en paramètre, choix provisoire tant que F-06 reste hors périmètre. |
| `EtapeBatterie` supprimée ; la règle d'arrêt devient la propriété `bloquante` de `Couche` | Après la fusion proposée d'EF-03.1 et EF-03.3, il ne reste qu'un seul déroulement de batterie. « L4 est bloquante » est une règle métier sur les couches (RM-01, RM-02, EF-03.2) : elle a sa place dans le domaine, pas dans un paramètre d'exécution. `lancer_batterie` reçoit désormais une simple liste de testeurs. |

`EtapeBatterie` n'était pas reliée à `BatterieTests` parce que les deux classes n'ont pas la même nature : la première décrivait le plan d'exécution, avec des objets techniques ; la seconde est le compte rendu d'une exécution, conservé dans l'historique.

## De v0.5 à v0.6 : une décision réévaluée

Pourquoi les batteries de tests ne pourraient-elles pas être lancées par `Site` ? La v0.3 avait écarté cette option, mais la v0.5 en a retiré les raisons : la règle d'arrêt est passée dans le domaine, et le module `execution` ne contenait plus qu'une boucle de cinq lignes. La v0.6 confie donc le lancement à `Site`.

*Diagramme de classes complet v0.6*

```mermaid
classDiagram
    direction TB

    namespace domaine {
        class RegistreSites

        class Site {
            -nom: str
            -uri_principale: str
            +/statut_disponibilite: StatutDisponibilite
            +statut_performance(config: ConfigurationTests) StatutPerformance
            +lancer_batterie(testeurs: list[Testeur], config: ConfigurationTests, declenchement: Declenchement, horloge: Callable[[], datetime]) BatterieTests
        }

        class Page {
            -nom: str
            -uri: str
        }

        class ConfigurationTests {
            <<dataclass frozen>>
            -timeout_s: float
            -fenetre_performance_min: int = 30
            -seuil_l3_s: float = 0.1
            -seuil_l4_s: float
            -seuil_l7_s: float = 0.5
        }

        class BatterieTests {
            -horodatage: datetime
            -declenchement: Declenchement
        }

        class Mesure {
            -horodatage: datetime
            -couche: Couche
            -verdict: Verdict
            -duree_s: float | None
            -diagnostic: str | None
        }

        class Testeur {
            <<abstract>>
            +executer(site: Site, timeout_s: float, horodatage: datetime)* list[Mesure]
        }

        class Couche {
            <<enumeration>>
            L3
            L4
            L7
            +/bloquante: bool
        }
        class Verdict {
            <<enumeration>>
            OK
            KO
            INCONNU
        }
        class Declenchement {
            <<enumeration>>
            MANUEL
            PERIODIQUE
        }
        class StatutDisponibilite {
            <<enumeration>>
            DISPONIBLE
            PARTIELLEMENT_INDISPONIBLE
            INDISPONIBLE
            INCONNU
        }
        class StatutPerformance {
            <<enumeration>>
            NORMALES
            DEGRADEES
            INCONNU
        }
    }

    namespace testeurs {
        class TesteurIcmp {
            -nb_sondes: int = 3
            +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
        }
        class TesteurTcp {
            +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
        }
        class TesteurHttp {
            +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
        }
    }

    RegistreSites "1" *-- "0..*" Site : sites
    Site "1" *-- "1..*" Page : pages
    Site "1" *-- "0..*" BatterieTests : historique
    BatterieTests "1" *-- "1..*" Mesure : mesures
    Mesure "0..*" --> "0..1" Page : page testée (L7)

    Site ..> Testeur : utilise (ordre L3, L4, L7)
    Site ..> ConfigurationTests : utilise (timeout, seuils, fenêtre)
    Site ..> Couche : lit bloquante (EF-03.2)
    Testeur ..> Mesure : crée
    Testeur <|-- TesteurIcmp
    Testeur <|-- TesteurTcp
    Testeur <|-- TesteurHttp

    note for BatterieTests "Facultative pour le MVP (L3 seul :\nune mesure par batterie)"
    note for Site "statut_performance : moyennes sur la fenêtre\nqui précède la dernière batterie (RM-08)"
```

| Argument de la v0.3 contre `Site` | Ce qu'il en reste en v0.5 |
| --- | --- |
| L'orchestration est complexe (étapes, règle d'arrêt configurable) | La règle d'arrêt est portée par `Couche` ; il ne reste qu'une boucle |
| `Site` dépendrait du réseau | Faux : `Site` ne dépend que de l'abstraction `Testeur` |
| `Site` aurait deux raisons de changer | Faible : lancer une batterie et l'enregistrer, c'est tenir à jour l'historique du site |

**Changements et justifications**

- **`Site.lancer_batterie(testeurs, config, declenchement, horloge)` remplace le module `execution`.** L'appel correspond au nom du cas d'utilisation F-03, « Lancer un test sur un site web ».
- **`enregistrer` n'est plus publique.** Seul un test peut alimenter l'historique : c'est un invariant de `Site`, protégé par l'encapsulation.
- **Le diagramme est découpé en deux regroupements, `domaine` et `testeurs`.** La classe abstraite `Testeur` appartient au domaine ; les testeurs concrets vivent dans un module technique et respectent ce contrat. C'est le principe d'inversion des dépendances : le domaine ne connaît que l'abstraction, jamais le réseau.
- **Contrepartie acceptée :** une méthode de `Site` a désormais des effets de bord, à travers les testeurs. On la teste en lui passant de faux testeurs.

Cette version montre qu'une décision raisonnable à un moment donné peut devenir discutable deux versions plus tard, quand ses raisons ont disparu. Une conception se réévalue à chaque version.

## De v0.6 à v0.7 : ce que les diagrammes de séquence ont révélé

Le diagramme de classes v0.6 permet-il vraiment de réaliser F-03 ? Pour le vérifier, deux diagrammes de séquence ont été dessinés à partir de lui. Ils ont fait apparaître des méthodes manquantes, et deux questions de l'enseignante ont ajouté deux besoins : configurer les couches testées par site, et consulter l'historique d'une page.

Le premier diagramme suit le scénario nominal de F-03, du clic de l'utilisatrice à l'affichage des statuts. Il est présenté ici dans sa version alignée sur la v0.7 ; les accès à l'horloge y ont été retirés pour la lisibilité.

*Diagramme de séquence « Lancer un test sur un site web »*

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisatrice
    participant I as :InterfaceTUI
    participant G as registre : RegistreSites
    participant S as site : Site
    participant B as batterie : BatterieTests
    participant T as t : Testeur
    participant R as Hôte distant

    Note over I: testeurs = [TesteurIcmp, TesteurTcp, TesteurHttp]<br/>et config créés au démarrage
    U->>I: demande un test sur le site « nom »
    I->>G: site(nom)
    G-->>I: site
    I->>+S: lancer_batterie(testeurs, config, MANUEL, horloge)
    S->>B: «create» BatterieTests(horodatage, MANUEL)
    loop pour chaque testeur dont la couche est dans site.couches, dans l'ordre L3, L4, L7, tant que la batterie n'est pas interrompue
        S->>+T: executer(site, config.timeout_s, horodatage)
        T->>R: sonde ICMP, TCP ou HTTP selon le testeur
        R-->>T: réponse, ou rien avant le délai maximal
        Note over T: crée une Mesure par couche<br/>(une par page pour L7)
        T-->>-S: mesures
        S->>B: ajouter(mesures)
        S->>B: interrompue
        B-->>S: vrai si une mesure KO porte sur une couche bloquante (EF-03.2)
    end
    S->>S: ajouter la batterie à l'historique
    S-->>-I: batterie
    I->>S: statut_disponibilite
    S-->>I: statut de disponibilité (RM-06)
    I->>S: statut_performance(config)
    S-->>I: statut de performance (RM-08)
    I-->>U: affiche les statuts et l'horodatage
```

Le second détaille le travail d'un `TesteurHttp`, et montre où interviennent les pages.

*Diagramme de séquence de TesteurHttp.executer*

```mermaid
sequenceDiagram
    autonumber
    participant S as site : Site
    participant T as th : TesteurHttp
    participant P as p : Page
    participant M as :Mesure
    participant R as Serveur web distant

    S->>+T: executer(site, timeout_s, horodatage)
    T->>S: pages
    S-->>T: tuple[Page] (copie non modifiable)
    loop pour chaque page p du site
        T->>P: uri
        P-->>T: uri
        T->>T: démarrer le chronomètre
        T->>R: requête GET sur l'URI (délai maximal timeout_s)
        alt réponse reçue avant le délai maximal
            R-->>T: code HTTP
            T->>T: arrêter le chronomètre (durée)
            alt code 2xx ou 3xx
                T->>M: «create» Mesure(horodatage, L7, OK, durée, page=p)
            else code 4xx ou 5xx
                T->>M: «create» Mesure(horodatage, L7, KO, durée, diagnostic=code, page=p)
            end
        else aucune réponse avant le délai maximal (EF-03.5)
            T->>M: «create» Mesure(horodatage, L7, KO, None, diagnostic="délai dépassé", page=p)
        end
    end
    T-->>-S: mesures (une par page)
```

*Diagramme de classes complet v0.7*

```mermaid
%%{init: {'themeVariables': {'noteBkgColor': '#ffffff', 'noteBorderColor': '#888888', 'noteTextColor': '#333333'}}}%%
classDiagram
    direction TB

    class RegistreSites {
        +site(nom: str) Site
    }
    class Site {
        -nom: str
        -uri_principale: str
        -couches: frozenset[Couche] = L3, L4, L7
        +uri_principale() str
        +pages() tuple[Page, ...]
        +/statut_disponibilite: StatutDisponibilite
        +statut_performance(config: ConfigurationTests) StatutPerformance
        +lancer_batterie(testeurs: list[Testeur], config: ConfigurationTests, declenchement: Declenchement, horloge: Callable[[], datetime]) BatterieTests
        +historique_page(page: Page) tuple[Mesure, ...]
    }
    class Page {
        -nom: str
        -uri: str
        +uri() str
    }
    class BatterieTests {
        -horodatage: datetime
        -declenchement: Declenchement
        +/interrompue: bool
        +ajouter(mesures: list[Mesure])
    }
    class Mesure {
        <<dataclass frozen>>
        -horodatage: datetime
        -couche: Couche
        -verdict: Verdict
        -duree_s: float | None
        -diagnostic: str | None
    }
    class Testeur {
        +couche: Couche
        +executer(site: Site, timeout_s: float, horodatage: datetime)* list[Mesure]
    }
    class ConfigurationTests {
        <<dataclass frozen>>
        -timeout_s: float
        -fenetre_performance_min: int = 30
        -seuil_l3_s: float = 0.1
        -seuil_l4_s: float
        -seuil_l7_s: float = 0.5
    }
    class TesteurIcmp {
        -nb_sondes: int = 3
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }
    class TesteurTcp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }
    class TesteurHttp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }

    RegistreSites "1" *--> "0..* -sites" Site : contient
    ConfigurationTests <.. Site : utilise
    Site "1" *--> "1..* -pages" Page : est composé de
    Site "1" *--> "0..* -historique" BatterieTests : conserve
    BatterieTests "1" *--> "1..* -mesures" Mesure : regroupe
    Mesure "0..*" --> "0..1 -page" Page : porte sur
    Site ..> Testeur : utilise
    Site <.. Testeur : lit
    Testeur ..> Mesure : crée
    Couche <.. BatterieTests : consulte
    Testeur <|-- TesteurIcmp
    Testeur <|-- TesteurTcp
    Testeur <|-- TesteurHttp

    class Couche {
        <<enumeration>>
        L3
        L4
        L7
        +/bloquante: bool
    }
    class Verdict {
        <<enumeration>>
        OK
        KO
        INCONNU
    }
    class Declenchement {
        <<enumeration>>
        MANUEL
        PERIODIQUE
    }
    class StatutDisponibilite {
        <<enumeration>>
        DISPONIBLE
        PARTIELLEMENT_INDISPONIBLE
        INDISPONIBLE
        INCONNU
    }
    class StatutPerformance {
        <<enumeration>>
        NORMALES
        DEGRADEES
        INCONNU
    }

    note "Légende des éléments non UML\n• Fond bleu : classes centrales du modèle.\n• «dataclass frozen» : classe Python immuable (@dataclass(frozen=True)).\n• Méthode sans paramètre (uri_principale(), pages(), uri()) : propriété en lecture seule (@property).\n• Méthode suivie de * : méthode abstraite ; Testeur est donc une classe abstraite (ABC).\n• Types notés en Python : str, float, datetime, X | None, list[X], tuple[X, ...], frozenset[X], Callable.\n• Rôle d'une association : -nom à côté de la multiplicité = attribut privé de la classe source.\n• Dépendances (pointillés) : sans multiplicité ni rôle, car aucun attribut n'est conservé."

    style Site fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Testeur fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style BatterieTests fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Mesure fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Page fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
```

| Changement | Origine | Justification |
| --- | --- | --- |
| `RegistreSites.site(nom)` | Diagramme de séquence principal | L'interface doit retrouver le site à tester ; rien ne le permettait. |
| `BatterieTests.ajouter(mesures)` et propriété dérivée `interrompue` | Diagramme de séquence principal | `Site` appelait une méthode absente, et l'interruption n'était enregistrée nulle part. La règle d'arrêt est désormais lue par `BatterieTests`. |
| Propriétés `Site.uri_principale`, `Site.pages`, `Page.uri` | Diagramme de séquence de `TesteurHttp` | Les testeurs doivent lire ces informations, toutes privées en v0.6. `pages` renvoie une copie non modifiable, pour que personne ne contourne les règles d'unicité d'EF-01.4 et EF-01.6. |
| `Mesure` en dataclass figée, attributs lisibles par propriétés | Diagramme de séquence de `TesteurHttp` | Une mesure ne change plus après sa création, et l'interface doit pouvoir l'afficher. |
| `Site.couches` et `Testeur.couche` ; `lancer_batterie` filtre et trie les testeurs | Question : configurer les testeurs par site | Le choix des couches est une donnée du site, sauvegardable (F-06). Exemple : ne pas tester L3 sur un site dont l'hébergeur bloque le ping (Q-02). L'ordre L3, L4, L7 découle de `Couche` au lieu d'une convention. |
| `Site.historique_page(page)` | Question : afficher l'historique d'une page | Les données existaient déjà (`Mesure → Page`), mais aucun accès public ne permettait de les lire. Une association dans les deux sens aurait rangé les mêmes mesures à deux endroits. |

C'est le rôle attendu du diagramme de séquence : le diagramme de classes fixe la structure, et le diagramme de séquence vérifie qu'elle permet de réaliser un scénario, en trouvant les méthodes qui manquent.

## Conséquences pour le cahier des charges

La conception a fait évoluer l'analyse : sept modifications sont à intégrer dans une v0.8 du cahier des charges, avec une ligne d'historique indiquant qu'elles viennent de la conception.

| Élément | Aujourd'hui (v0.7) | Proposition |
| --- | --- | --- |
| D-02, D-03 | Test de disponibilité et test de performance séparés | Une seule donnée « Mesure » : couche, horodatage, cible, verdict, durée |
| RM-01 | Ping en échec = site indisponible | Ping en échec et connexion TCP réussie = L3 « inconnu » (répond à Q-02) |
| RM-02 | Ports 80/443 « fermés ou filtrés », sans préciser et/ou | Connexion TCP sur le port de l'URI principale (443, 80 ou port explicite) |
| RM-07, RM-08 | RTT en ms, chargement en s, deux fenêtres | Un seuil par couche, en secondes ; nouveau seuil L4 |
| EF-03.1, EF-03.3 | Batterie « disponibilité seule » et « performance seule » | Une seule exigence : lancer une batterie complète |
| RM-08 (fenêtre) | Moyennes « au cours d'une période », sans point de référence | Moyennes sur la fenêtre qui précède le dernier test du site (v0.5) |
| F-04 | Fonctionnalité non détaillée | Nouvelle exigence : l'utilisatrice consulte l'historique des mesures d'une page donnée (v0.7) |

**Questions à poser à la cliente**

- [ ] Quel seuil pour la durée de la poignée de main TCP (L4) ?
- [ ] La fenêtre de RM-08 est-elle glissante (« les 30 dernières minutes ») ou fixe (10 h 00 à 10 h 30) ?
- [ ] Les tests lancés à la main entrent-ils dans les moyennes de performance ?
- [ ] Après un arrêt anticipé, les tests non exécutés sont-ils enregistrés comme « inconnus » ou pas du tout ?
- [ ] Supprimer un site ou une page supprime-t-il son historique de mesures ? (Les compositions du diagramme supposent que oui.)
- [ ] Un site indisponible garde-t-il un statut de performance à l'écran ?

**Questions ajoutées par les versions v0.5 à v0.7**

- [ ] F-06 : la disponibilité (RM-06) s'évalue-t-elle sur les seules couches testées ? Une couche est-elle obligatoire (au moins L7) ?
- [ ] F-06 : sans test L4, la batterie ne s'interrompt jamais. Est-ce acceptable ?
- [ ] Q-03 : faut-il suivre les redirections (3xx) et mesurer la page finale ? Le temps de chargement porte-t-il sur le HTML seul ou sur toutes les ressources ?
- [ ] F-04 : l'historique d'une page affiche-t-il les batteries interrompues comme « non testée » ? Inclut-il les mesures L3 et L4 du site au même moment ?
- [ ] F-04 : si l'URI d'une page change, son historique continue-t-il ?

## Conclusion

Entre la v0.1 et la v0.7, le diagramme est passé de 19 à 15 classes, et deux modules de fonctions sont apparus puis ont disparu. Chaque révision est partie d'une question posée sur la version précédente, et la plupart ont retiré quelque chose plutôt qu'ajouté. Six enseignements s'en dégagent.

- **Une classe doit justifier sa place** par un concept du métier, une règle à garantir ou un comportement. `ConfigurationTests` n'en portait aucun et a été réduite ; `BatterieTests` portait les deux premiers et a été conservée.
- **Placer une responsabilité est un choix à argumenter.** Pour lancer une batterie de tests, trois emplacements étaient possibles : la classe `Site`, une classe dédiée ou une fonction. `Site` a d'abord été écartée (v0.3), car l'orchestration était alors complexe ; la classe dédiée a été remplacée par une fonction, car elle n'avait qu'une seule méthode. Une fois la règle d'arrêt passée dans le domaine, c'est finalement Site qui a reçu ce rôle (v0.6).
- **Un patron de conception décrit une idée, pas une forme de code imposée.** Le patron Stratégie rend interchangeables plusieurs façons de réaliser une même tâche, ici tester une couche (ICMP, TCP ou HTTP), derrière une signature commune. En Python, ces stratégies peuvent être des sous-classes d'une classe abstraite, comme dans le diagramme, ou de simples fonctions de même signature, puisqu'une fonction se range dans une liste et se passe en paramètre. Une stratégie qui porte un état ou plusieurs méthodes justifie une classe ; une seule opération sans état se contente d'une fonction.
- **La conception enrichit l'analyse.** Sept modifications du cahier des charges sont nées de ces révisions.

- **Une décision se réévalue.** Le module `execution`, justifié en v0.3, a perdu ses raisons d'être en v0.5 et a disparu en v0.6. Une décision vaut tant que ses raisons tiennent.
- **Le diagramme de séquence vérifie le diagramme de classes.** En déroulant F-03 pas à pas, il a révélé en v0.6 des méthodes et des accès en lecture qui manquaient.

Ces enseignements forment aussi une grille pour relire un diagramme produit par une IA, qui a tendance à créer des classes pour tout et à prendre en silence les décisions que personne n'a spécifiées.
