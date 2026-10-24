# Diagrammes de séquence — F-03 « Lancer un test sur un site web »

> **Diagrammes générés en collaboration avec l'IA.** Ces diagrammes ont été produits par l'IA Claude (Anthropic), modèle Opus 5.5, les 16 et 17 octobre 2026, à partir du diagramme de classes v0.7 et du cahier des charges v0.8, sous la direction de l'enseignante. Les textes explicatifs ont été rédigés par l'IA le 17 octobre 2026.

Les deux diagrammes ci-dessous (au format Mermaid) décrivent le cas d'utilisation F-03. Ils vérifient que le diagramme de classes v0.7 permet de réaliser ce scénario : chaque message correspond à une méthode ou à une propriété du diagramme de classes.

Ces diagrammes permettent de compléter le diagramme de classes par les méthodes, et permettent de requestionner la modélisation : qui fait quelle action?  En général, la responsabilité d'une action (le destinataire d'un message) est attribué à la classe qui possède les données (état) nécessaires pour sa réalisation.   

## Scénario nominal : test lancé à la demande

Ce diagramme suit le scénario nominal de la fiche F-03 : l'utilisatrice demande un test sur un site, et le système affiche les statuts recalculés.

**Déroulement.** L'interface retrouve le site par son nom dans le registre (`site(nom)`), puis lui demande de lancer une batterie (`lancer_batterie`). Le site crée la batterie et appelle successivement chaque testeur. Il ne retient que les testeurs dont la couche figure dans ses couches à tester, et les appelle dans l'ordre L3, L4, L7. Chaque testeur lit l'URI principale du site, résout l'adresse IPv4 de l'hôte, interroge l'hôte distant et renvoie ses mesures. Le site les transmet à la batterie, puis lui demande si elle est interrompue. La boucle s'arrête dès qu'une mesure KO porte sur une couche bloquante, c'est-à-dire L4 (EF-03.2). Le site ajoute ensuite la batterie à son historique et la renvoie à l'interface. L'interface lit l'horodatage de la batterie et les deux statuts du site, puis les affiche.

**Choix de conception illustrés.**

- **Le site orchestre la batterie, les testeurs mesurent.** `Site` ne connaît que la classe `Testeur` et sa méthode `executer()`. Le participant `t : Testeur` représente donc indifféremment un `TesteurIcmp`, un `TesteurTcp` ou un `TesteurHttp` : c'est le polymorphisme du patron Stratégie.
- **Les testeurs et la configuration sont créés une seule fois, au démarrage**, puis passés en paramètre. Ils ne font pas partie des données du site.
- **La règle d'arrêt est portée par le domaine.** C'est la batterie qui détermine si elle est interrompue, en consultant la propriété `bloquante` de chaque couche. Un échec L3 n'interrompt donc pas la batterie : le test L4 peut encore montrer que l'hôte répond (Q-02, RM-06).
- **Les statuts ne sont pas enregistrés** : l'interface les demande au site, qui les calcule à partir de la dernière batterie (RM-06) et des mesures de la fenêtre de performance (RM-08).

**Simplifications.** Les appels à l'horloge qui fournissent les horodatages ne sont pas représentés, pour alléger le diagramme. Le message envoyé à l'hôte distant résume en une ligne les trois types de sondes (ICMP, TCP, HTTP) ; le détail du testeur HTTP fait l'objet du diagramme suivant. Le déclenchement périodique et le test de tous les sites (EF-03.4, EF-03.7) ne sont pas représentés ici.

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisatrice
    participant I as :InterfaceTUI
    participant G as registre : RegistreSites
    participant S as site : Site
    participant B as batterie : BatterieTests
    participant T as t : Testeur
    participant D as Serveur DNS
    participant R as Hôte distant

    Note over I: testeurs = [TesteurIcmp, TesteurTcp, TesteurHttp]<br/>et config créés au démarrage
    U->>I: demande un test sur le site « nom »
    I->>G: trouver_site(nom)
    G-->>I: site
    I->>+S: lancer_batterie(testeurs, config, MANUEL, horloge)
    S->>B: «create» BatterieTests(horodatage, MANUEL)
    loop pour chaque testeur dont la couche est dans site.couches, dans l'ordre L3, L4, L7, tant que la batterie n'est pas interrompue
        S->>+T: executer(site, config.timeout_s, horodatage)
        T->>S: uri_principale
        S-->>T: URI principale
        T->>D: résolution IPv4 de l'hôte (Q-05)
        D-->>T: première adresse IPv4 reçue
        T->>R: 6 sondes ICMP (Q-04), connexion TCP ou requêtes HTTP selon le testeur
        R-->>T: réponses, ou rien avant timeout_s
        Note over T: crée une Mesure par couche (une par page pour L7)<br/>L3 : KO si moins de 50 % des sondes aboutissent (RM-01)
        T-->>-S: mesures
        S->>B: ajouter(mesures)
        S->>B: interrompue
        B-->>S: vrai si une mesure KO porte sur une couche bloquante (L4, EF-03.2)
    end
    S->>S: ajouter la batterie à l'historique
    S-->>-I: batterie
    I->>B: horodatage
    B-->>I: horodatage de la batterie (EF-02.2)
    I->>S: statut_disponibilite
    S-->>I: statut de disponibilité (RM-06 : un succès L4 compense un échec L3)
    I->>S: statut_performance(config)
    S-->>I: statut de performance (RM-08)
    I-->>U: affiche les statuts et l'horodatage

```

## Détail : TesteurHttp.executer

Ce diagramme détaille l'appel `executer()` lorsque le testeur est un `TesteurHttp`. Il montre où interviennent les pages, absentes du diagramme précédent.

**Déroulement.** Le testeur demande au site la liste de ses pages, qu'il reçoit sous forme de copie non modifiable. Pour chaque page, il lit son URI, démarre un chronomètre et envoie une requête GET au serveur web, avec un délai maximal. Selon la réponse, il crée une mesure L7 associée à la page, puis passe à la page suivante. Il renvoie enfin au site la liste des mesures, une par page.

**Les quatre issues possibles d'une requête.**

| Situation | Verdict | Durée | Diagnostic |
|---|---|---|---|
| Réponse 2xx ou 3xx | OK | temps jusqu'à la première réponse | code HTTP |
| Réponse 4xx ou 5xx | KO | temps jusqu'à la première réponse | code HTTP |
| Connexion impossible (nom non résolu, connexion refusée, erreur TLS) | KO | aucune | nature de l'erreur |
| Aucune réponse avant le délai maximal (EF-03.5) | KO | aucune | « délai dépassé » |

**Choix de conception illustrés.**

- **Une page en erreur n'arrête pas la boucle.** Toutes les pages sont testées, ce qui permet de distinguer un site partiellement indisponible (RM-04) d'un site indisponible au niveau applicatif (RM-03).
- **Les redirections ne sont pas suivies, et la durée mesurée s'arrête à la première réponse du serveur.** C'est la réponse provisoire de la cliente à Q-03. Une réponse 3xx est donc comptée comme un succès, et son code est conservé en diagnostic pour permettre l'analyse.
- **Le testeur ne modifie pas le site** : il lit ses pages par une propriété qui renvoie une copie, et produit des mesures immuables. Seul le site enregistre ensuite ces mesures dans la batterie.
- **Une durée absente (`None`) n'est pas un zéro** : lorsqu'aucune réponse n'a été reçue, aucune durée n'est enregistrée, afin de ne pas fausser les moyennes de performance (RM-08).

**Points encore ouverts.** Le verdict d'un nom non résolu (KO ou inconnu) reste à confirmer avec la cliente, de même que la valeur du délai maximal (Q-07).

```mermaid
sequenceDiagram
    autonumber
    participant S as site : Site
    participant T as th : TesteurHttp
    participant P as p : Page
    participant M as m : Mesure
    participant R as Serveur web distant

    S->>+T: executer(site, timeout_s, horodatage)
    T->>S: pages
    S-->>T: tuple[Page, ...] (copie non modifiable)
    loop pour chaque page p du site
        T->>P: uri
        P-->>T: uri
        T->>T: démarrer le chronomètre
        T->>R: requête GET sur l'URI, sans suivre les redirections (Q-03), délai maximal timeout_s
        alt première réponse reçue avant le délai maximal
            R-->>T: code HTTP
            T->>T: arrêter le chronomètre (durée jusqu'à la première réponse, Q-03)
            alt code 2xx ou 3xx
                T->>M: «create» Mesure(horodatage, L7, OK, durée, diagnostic=code, page=p)
            else code 4xx ou 5xx
                T->>M: «create» Mesure(horodatage, L7, KO, durée, diagnostic=code, page=p)
            end
        else connexion impossible (nom non résolu, connexion refusée, erreur TLS)
            T->>M: «create» Mesure(horodatage, L7, KO, None, diagnostic=erreur, page=p)
        else aucune réponse avant le délai maximal (EF-03.5)
            T->>M: «create» Mesure(horodatage, L7, KO, None, diagnostic="délai dépassé", page=p)
        end
    end
    T-->>-S: mesures (une par page)

```
