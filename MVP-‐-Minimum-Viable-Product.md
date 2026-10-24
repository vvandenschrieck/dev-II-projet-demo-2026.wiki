# MVP — Minimum Viable Product
 
> **Page générée par IA.** Cette page a été rédigée par l'IA Claude (Anthropic), modèle Opus 5.5, le 17 octobre 2026, à partir du cahier des charges v0.9, du diagramme de classes v0.7, des diagrammes de séquence de F-03 et d'échanges avec l'enseignante, qui a décidé de recentrer le MVP sur la couche applicative (L7).
 
## 1. Pourquoi un MVP sur la couche 7
 
La version v0.8 du cahier des charges prévoyait un MVP fondé sur des tests de disponibilité Layer 3 (ICMP) uniquement. Ce choix a été remis en question pour trois raisons :
 
- **Le résultat aurait été peu fiable.** De nombreux hébergeurs bloquent l'ICMP, ce que le cahier des charges reconnaît lui-même (RM-06 : une disponibilité L4 compense une indisponibilité L3). Sans test L4 pour compenser, des sites en parfait état seraient apparus comme indisponibles.
- **Il ne répondait pas à la question de la cliente.** M. Durant veut savoir si ses sites fonctionnent, et pas seulement si le serveur répond au ping. Un site qui renvoie une erreur 500 répond pourtant au ping.
- **Il n'était pas plus simple à réaliser.** En Python, l'envoi de paquets ICMP demande des droits administrateur, ou l'appel de la commande `ping` du système, dont la sortie diffère selon le système d'exploitation. Une requête HTTP, au contraire, ne demande aucun privilège et se comporte de la même façon sur toutes les plateformes.
Un MVP doit apporter dès sa première version une valeur réelle à l'utilisateur, même limitée. Le test HTTP de la page principale de chaque site répond directement à l'objectif n°1 de la cliente : vérifier « en un coup d'œil » l'état global de ses sites.
 
## 2. Périmètre fonctionnel
 
Le MVP repose sur une version allégée des fonctionnalités F-01 à F-03 : l'utilisatrice indique un ou plusieurs sites à surveiller, lance un test HTTP sur leur URI principale et obtient une vue d'ensemble de leur disponibilité.
  
### 2.1. Règle de disponibilité appliquée
 
Le MVP ne contient qu'un seul test par site. La règle RM-06 se réduit donc au cas suivant, conforme à RM-03 :
 
| Situation de la dernière batterie | Statut affiché |
|---|---|
| Aucun test encore réalisé | INCONNU |
| Réponse HTTP 2xx ou 3xx | DISPONIBLE |
| Réponse HTTP 4xx ou 5xx | INDISPONIBLE |
| Connexion impossible (nom non résolu, connexion refusée, erreur TLS) | INDISPONIBLE |
| Aucune réponse avant le délai maximal | INDISPONIBLE |
 
Les redirections ne sont pas suivies, et une réponse 3xx est comptée comme un succès (Q-03). Le code HTTP est conservé en diagnostic, et la durée jusqu'à la première réponse est enregistrée dans chaque mesure, même si le MVP ne calcule pas encore de statut de performance.
 
### 2.2. Hors périmètre du MVP
 
| Élément | Raison |
|---|---|
| Tests Layer 3 et Layer 4 (RM-01, RM-02, EF-03.2) | Ajoutés lors d'une itération suivante, sous forme de nouveaux testeurs. |
| Pages supplémentaires (EF-01.4 à EF-01.6) et indisponibilité partielle (RM-04) | Le MVP ne teste que l'URI principale. |
| Modification et suppression de sites | Non indispensables pour démontrer la valeur du produit. |
| Statut de performance (RM-07, RM-08, EF-03.3) | La durée est déjà mesurée et enregistrée, mais le calcul sur une fenêtre de temps suppose des tests réguliers. |
| Tests périodiques (EF-03.7, EF-03.8), rafraîchissement automatique (EF-02.3) et fonctionnement autonome (ENF-03) | Le MVP fonctionne uniquement à la demande. L'écran est réaffiché après chaque test lancé. |
| Historique (F-04), alertes (F-05), configuration par site (F-06) | Fonctionnalités souhaitables ou optionnelles. |
| Interface GUI de type « dashboard » (ENF-05) | Ajoutée après la TUI. |
| Conservation des sites et des résultats entre deux exécutions | Les données sont gardées en mémoire (voir section 5). |
 
## 3. Diagramme de classes du MVP
 
### 3.1. Diagramme
 
Le diagramme du MVP est un **sous-ensemble du diagramme de classes v0.7** : toutes les classes conservées gardent leurs noms et les signatures de leurs méthodes, afin que les itérations suivantes ajoutent des éléments sans remettre en cause le code existant. Il compte 7 classes et 2 énumérations, contre 10 classes et 5 énumérations dans la v0.7.
 
```mermaid
classDiagram
    direction TB
 
    class RegistreSites {
        +ajouter_site(nom: str, uri_principale: str) Site
        +trouver_site(nom: str) Site
        +sites() tuple[Site, ...]
    }
    class Site {
        -nom: str
        -uri_principale: str
        +nom() str
        +uri_principale() str
        +derniere_batterie() BatterieTests | None
        +/statut_disponibilite: StatutDisponibilite
        +lancer_batterie(testeurs: list[Testeur], config: ConfigurationTests, horloge: Callable[[], datetime]) BatterieTests
    }
    class BatterieTests {
        -horodatage: datetime
        +horodatage() datetime
        +mesures() tuple[Mesure, ...]
        +ajouter(mesures: list[Mesure])
    }
    class Mesure {
        <<dataclass frozen>>
        -horodatage: datetime
        -verdict: Verdict
        -duree_s: float | None
        -diagnostic: str | None
    }
    class Testeur {
        +executer(site: Site, timeout_s: float, horodatage: datetime)* list[Mesure]
    }
    class TesteurHttp {
        +executer(site: Site, timeout_s: float, horodatage: datetime) list[Mesure]
    }
    class ConfigurationTests {
        <<dataclass frozen>>
        -timeout_s: float
    }
 
    RegistreSites "1" *--> "0..* -sites" Site : contient
    Site "1" *--> "0..* -historique" BatterieTests : conserve
    BatterieTests "1" *--> "1..* -mesures" Mesure : regroupe
    ConfigurationTests <.. Site : utilise
    Site ..> Testeur : utilise
    Site <.. Testeur : lit
    Testeur ..> Mesure : crée
    Testeur <|-- TesteurHttp
 
    class Verdict {
        <<enumeration>>
        OK
        KO
    }
    class StatutDisponibilite {
        <<enumeration>>
        DISPONIBLE
        INDISPONIBLE
        INCONNU
    }
 
    style Site fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Testeur fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style BatterieTests fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
    style Mesure fill:#dbe7ff,stroke:#2f5bb7,stroke-width:2px
```
 
**Légende des éléments non UML** : identique à celle du [[diagramme de classes|Le diagramme de classes]].
 
- Fond bleu : classes centrales du modèle.
- «dataclass frozen» : classe Python immuable (`@dataclass(frozen=True)`).
- Méthode sans paramètre (`nom()`, `uri_principale()`, `derniere_batterie()`, `horodatage()`, `mesures()`, `sites()`) : propriété en lecture seule (`@property`).
- Méthode suivie de `*` : méthode abstraite ; `Testeur` est donc une classe abstraite (ABC).
- Rôle d'une association : `-nom` à côté de la multiplicité = attribut privé de la classe source.
- Dépendances (pointillés) : sans multiplicité ni rôle, car aucun attribut n'est conservé.

### 3.2. Calcul du statut de disponibilité
 
`Site.statut_disponibilite` est une propriété dérivée, calculée à partir de la dernière batterie :
 
- INCONNU si le site n'a jamais été testé ;
- DISPONIBLE si toutes les mesures de la dernière batterie ont le verdict OK ;
- INDISPONIBLE sinon.
Avec une seule mesure par batterie, cette règle revient au tableau de la section 2.2. Formulée sur « toutes les mesures », elle restera valable lorsque les pages supplémentaires seront ajoutées, le cas partiellement indisponible (RM-04) venant alors la compléter.
 
## 4. Critères d'acceptation du MVP
 
Le MVP est validé lorsque les scénarios suivants sont démontrés, par des tests unitaires ou lors d'une démonstration manuelle :
 
| # | Scénario | Résultat attendu |
|---|---|---|
| 1 | Ajout du site « ClientABC » avec une URI valide | Le site apparaît dans la liste avec le statut INCONNU et sans horodatage. |
| 2 | Ajout d'un second site nommé « ClientABC » | Refus (EF-01.2). |
| 3 | Ajout d'un site avec une URI principale vide | Refus (EF-01.3). |
| 4 | Test d'un site qui répond 200 | Statut DISPONIBLE, horodatage du test affiché. |
| 5 | Test d'un site qui répond 301 (redirection vers HTTPS, par exemple) | Statut DISPONIBLE, code 301 en diagnostic. |
| 6 | Test d'une URI qui répond 404 ou 500 | Statut INDISPONIBLE, site mis en évidence (EF-02.4). |
| 7 | Test d'une URI dont le nom de domaine n'existe pas | Statut INDISPONIBLE, site mis en évidence. |
| 8 | Test d'un serveur qui ne répond pas avant le délai maximal | Statut INDISPONIBLE, diagnostic « délai dépassé » (EF-03.5). |
| 9 | Test de l'ensemble des sites | Chaque site est testé et son statut et son horodatage sont mis à jour (EF-03.4). |
 
## 5. Points ouverts
 
- **Délai maximal (Q-07)** : une valeur provisoire de 5 secondes est utilisée en attendant la réponse de la cliente.
- **Verdict d'un nom non résolu** : KO dans le MVP (statut INDISPONIBLE). Si la cliente préfère le considérer comme inconnu, la valeur `Verdict.INCONNU` sera réintroduite.
- **Conservation des sites entre deux exécutions** : le MVP garde les sites en mémoire, et l'utilisatrice doit donc les ressaisir à chaque lancement. Une solution légère, comme la lecture d'une liste de sites dans un fichier au démarrage, peut être discutée avec la cliente lors de la démonstration.
- **Prochaine itération** : la priorité proposée est le lancement périodique des tests (EF-03.7), sans lequel le produit ne surveille pas encore les sites de façon continue. Viennent ensuite les pages supplémentaires, puis les tests L3 et L4.