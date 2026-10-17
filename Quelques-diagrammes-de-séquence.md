# Diagrammes de séquence — F-03 « Lancer un test sur un site web »

> **Diagrammes générés en collaboration avec l'IA.** Ces diagrammes ont été produits par l'IA Claude (Anthropic), modèle Opus 5.5, les 16 et 17 octobre 2026, à partir du diagramme de classes v0.7 et du cahier des charges v0.8, sous la direction de l'enseignante.

## Scénario nominal : test lancé à la demande

Ce diagramme suit le scénario nominal de F-03, de la demande de l'utilisatrice à l'affichage des statuts. Le détail du travail d'un testeur HTTP fait l'objet du diagramme suivant.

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
    I->>G: site(nom)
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

Ce diagramme montre où interviennent les pages : le testeur HTTP lit les pages du site et produit une mesure L7 par page.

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
