
# Diagramme de classes

Ce diagramme a été créé sur base du [[cahier des charges]].  
La version présentée ci-dessous est celle obtenue après de nombreuses itérations issue à la fois d'une première proposition manuscrite et d'une proposition de l'IA Claude.  

L'historique de ces itérations est repris dans [[cette page|historique diagramme classes]]. Une version (antérieure à l'IA) d'un autre diagramme de classes pour cette même problématique est également montrée dans cet historique.  

Ce diagramme est exprimé au format textuel Mermaid, dont le rendu est supporté nativement par les Wikis Github.  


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
- Dépendances (pointillés) : sans multiplicité ni rôle, car aucun attribut n'est conservé."
