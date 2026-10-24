
# Diagramme de classes



> **Diagramme généré en collaboration avec l'IA.** Ce diagramme a été rédigé par l'IA Claude (Anthropic), modèle Opus 5.5, les 15 et 16 octobre 2026, suite à de nombreuses itérations au départ d'une proposition manuscrite créée en parallèle d'une proposition IA.  La version présentée ci-dessous est la v0.7.   


> **Réflexions pédagogiques** 
> - L'historique de ces itérations est repris dans [[cette page|Historique du diagramme de classes]]. Cet historique illustre la démarche itérative de conception : chaque version est remise en question et les choix re-réfléchis.  L'objectif suivi est d'obtenir une version la plus simple possible tout en arrivant à intégrer l'entièreté des subtilités du cahier des charges.  L'établissement de [[diagrammes de séquence|Quelques diagrammes de séquence]] a également permis de faire évoluer le diagramme de classe.  De même, cette réflexion a mis à jour des manques au niveau du cahier des charges, illustrant là aussi l'importance des questionnements que cette phase de modélisation amène.  
> - [[Une version (antérieure à l'IA) d'un autre diagramme de classes|Ancien diagramme de classes]] pour cette même problématique est également donnée.  Notez que ce diagramme "manuscrit" n'est somme toute pas si éloigné de la version produite par IA, amenant à questionner l'apport concret de cet outil.  


Le diagramme de classes est exprimé au format textuel Mermaid, dont le rendu est supporté nativement par les Wikis Github.  


```mermaid
%%{init: {'themeVariables': {'noteBkgColor': '#ffffff', 'noteBorderColor': '#888888', 'noteTextColor': '#333333'}}}%%
classDiagram
    direction TB

    class RegistreSites {
        +trouver_site(nom: str) Site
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

    

    style Site fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Testeur fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style BatterieTests fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Mesure fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Page fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
```
## Légende des éléments non UML : 
- Fond bleu : classes centrales du modèle. 
- «dataclass frozen» : classe Python immuable (@dataclass(frozen=True)).
- Méthode sans paramètre (uri_principale(), pages(), uri()) : propriété en lecture seule (@property).
- Méthode suivie de * : méthode abstraite ; Testeur est donc une classe abstraite (ABC).
- Types notés en Python : str, float, datetime, X | None, list[X], tuple[X, ...], frozenset[X], Callable.
- Rôle d'une association : -nom à côté de la multiplicité = attribut privé de la classe source.
- Dépendances (pointillés) : sans multiplicité ni rôle, car aucun attribut n'est conservé.

## Explications et justification des choix de modélisation

> **Texte généré par IA.** Ce texte a été rédigé par l'IA Claude (Anthropic), modèle Opus 5.5, le 17 octobre 2026, à partir du diagramme de classes v0.7 et des échanges de conception avec l'enseignante, qui a piloté la démarche. 

### Vue d'ensemble

Le diagramme s'organise autour d'une chaîne de possession : le **registre** contient les **sites**, chaque site possède ses **pages** et son **historique de batteries de tests**, et chaque batterie regroupe ses **mesures**. À côté de cette chaîne, les **testeurs** réalisent les mesures réseau, et une **configuration** fournit les paramètres (délai maximal, seuils, fenêtre de performance).

Toutes les associations sont navigables dans un seul sens, du registre vers les mesures. RegistreSites constitue ainsi le point d’entrée unique du modèle. Chaque lien entre deux objets n’est représenté que par une seule référence : une navigation dans les deux sens imposerait de mettre à jour deux références à chaque ajout ou retrait, sous peine d’incohérence. Aucun cas d’utilisation ne justifie ce coût.

### Les compositions

Une composition est retenue lorsque la partie n'a pas d'existence propre en dehors du tout : elle lui appartient de façon exclusive et disparaît avec lui.

| Relation | Multiplicités | Justification |
|---|---|---|
| `RegistreSites` contient `Site` | 1 / 0..* | Un site n'existe que dans le registre, qui le crée lors de son ajout (F-01a) et le supprime lors de son retrait. Le registre peut être vide au premier lancement, d'où 0..*. |
| `Site` est composé de `Page` | 1 / 1..* | Une page appartient à un seul site et n'a pas de sens sans lui. Le minimum de 1 traduit EF-01.1 et EF-01.5 : la page principale est créée avec le site et ne peut pas être retirée. Une même URI suivie sur deux sites donne deux objets `Page` distincts. |
| `Site` conserve `BatterieTests` (rôle `historique`) | 1 / 0..* | Une batterie est créée par `Site.lancer_batterie()` et n'appartient qu'au site testé. Un site qui vient d'être ajouté n'a encore aucune batterie, d'où 0..*. |
| `BatterieTests` regroupe `Mesure` | 1 / 1..* | Une mesure n'a de sens que dans la batterie qui l'a produite et n'est jamais partagée. Une batterie contient au moins une mesure, puisque le premier testeur exécuté en produit toujours une. |

Deux remarques sur ces choix :

- **La composition `Site` – `BatterieTests` dépend d'une question encore ouverte** : l'historique doit-il être supprimé avec le site (Q-01, Q-06) ? Si la cliente souhaite le conserver, la relation deviendra une association simple.
- **Les mesures sont fabriquées par les testeurs, en dehors de `BatterieTests`.** Elles lui sont ensuite transmises par `ajouter()` et lui appartiennent dès ce moment, de façon exclusive. Le critère retenu ici est donc la propriété exclusive et la durée de vie, et non le lieu de création. Avec un critère plus strict, qui impose que les parties soient instanciées dans le composite, cette relation pourrait se lire comme une agrégation : c'est un cas limite intéressant à discuter.

### L'association simple

| Relation | Multiplicités | Justification |
|---|---|---|
| `Mesure` porte sur `Page` (rôle `page`) | 0..* / 0..1 | La page existe indépendamment de la mesure : il n'y a pas de relation tout-partie, donc une simple association. Seules les mesures de la couche L7 concernent une page ; les mesures L3 et L4 portent sur l'hôte du site, d'où 0..1. Une page est mesurée à chaque batterie, d'où 0..*. |

Une navigation dans les deux sens obligerait chaque page à tenir la liste de ses mesures, à compléter à chaque batterie et à nettoyer à chaque suppression d’historique, en cohérence avec les batteries.

### Les dépendances

Une dépendance (flèche en pointillés) indique qu'une classe utilise une autre de façon temporaire (paramètre, valeur de retour, objet créé puis transmis), sans la conserver comme attribut. Elle ne porte donc ni multiplicité ni rôle.

| Dépendance | Justification |
|---|---|
| `Site` utilise `ConfigurationTests` | La configuration est passée en paramètre de `lancer_batterie()` et `statut_performance()`. Elle n'est pas conservée par le site, car les mêmes paramètres valent pour tous les sites ; une configuration propre à chaque site relève de F-06, optionnelle. |
| `Site` utilise `Testeur` | Les testeurs sont passés en paramètre de `lancer_batterie()`. Ils ne sont pas associés au site : ce sont des services techniques, créés une seule fois au démarrage et partagés par tous les sites, qui ne peuvent pas être sauvegardés avec eux. Le site conserve seulement les couches à tester (`couches`), qui sont une donnée. |
| `Testeur` lit `Site` | Le testeur reçoit le site en paramètre de `executer()` et lit son URI principale et ses pages. |
| `Testeur` crée `Mesure` | Chaque testeur fabrique les mesures de sa couche et les renvoie au site. |
| `BatterieTests` consulte `Couche` | Pour savoir si elle a été interrompue, la batterie vérifie si une mesure KO porte sur une couche bloquante (`Couche.bloquante`, EF-03.2). |

### L'héritage

`TesteurIcmp`, `TesteurTcp` et `TesteurHttp` héritent de `Testeur`, qui définit la méthode abstraite `executer()`. C'est l'application du patron Stratégie : `Site` appelle `executer()` sans savoir quel testeur concret il utilise, ce qui permet d'ajouter un nouveau test sans modifier `Site`, et de tester `Site` avec de faux testeurs.

`Testeur` appartient au domaine, alors que les testeurs concrets dépendent du réseau. Le domaine ne connaît ainsi que l'abstraction dont il a besoin : c'est le principe d'inversion des dépendances.

Chaque testeur déclare la couche qu'il teste (`couche`). Cet attribut permet à `Site` de ne lancer que les testeurs des couches demandées, dans l'ordre L3, L4, L7.

### Les énumérations

Les énumérations représentent les ensembles fermés de valeurs du cahier des charges : les couches testées, les verdicts d'une mesure (OK, KO, inconnu), le mode de déclenchement d'une batterie (manuel ou périodique) et les statuts de disponibilité et de performance (RM-06, RM-08).

`Couche` porte en plus la propriété `bloquante`. La règle « un échec en L4 interrompt la batterie » (EF-03.2) est en effet une règle métier sur les couches ; elle a donc sa place dans le domaine, à côté des valeurs qu'elle concerne.

### Les attributs

- **Encapsulation.** Les attributs sont privés. Ceux que d'autres classes doivent lire sont exposés par des propriétés en lecture seule : `uri_principale`, `pages`, `uri`. La propriété `pages` renvoie une copie non modifiable, afin qu'aucun code extérieur ne puisse ajouter une page en contournant les règles d'unicité d'EF-01.4 et EF-01.6.
- **Attributs dérivés.** `statut_disponibilite` et `interrompue` (notés `/`) sont calculés à partir des données existantes et ne sont jamais enregistrés. Le statut de disponibilité est calculé sur la dernière batterie (RM-06) ; le statut de performance, sur les mesures de la fenêtre qui précède la dernière batterie (RM-08).
- **Objets immuables.** `Mesure` et `ConfigurationTests` sont des dataclasses figées : une mesure ne change plus après sa création, et une configuration se remplace plutôt qu'elle ne se modifie.
- **Horloge en paramètre.** `lancer_batterie()` reçoit l'horloge qui fournit les horodatages, plutôt que d'appeler directement `datetime.now()`. Les tests peuvent ainsi fixer l'instant et vérifier les résultats de façon reproductible.

### Points encore ouverts

- Le sort de l'historique à la suppression d'un site ou d'une page, qui peut transformer certaines compositions en associations.
- L'enregistrement éventuel des tests non exécutés après l'interruption d'une batterie.
- La configuration des couches par site (F-06), modélisée dès maintenant mais optionnelle dans le cahier des charges.
