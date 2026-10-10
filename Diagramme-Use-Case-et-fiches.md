# Diagramme Use Case
<img width="692" height="497" alt="use-case-projet-demo" src="https://github.com/user-attachments/assets/198225ac-b252-4ada-b933-e6774ab8ee8f" />

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v0.1 | 09/10/2026 | Version initiale | Aucun |

Fichier source : [use-case-projet-demo.drawio](https://github.com/user-attachments/files/33254726/use-case-projet-demo.drawio)

# Fiches Use Case

- F-01 est détaillé en plusieurs cas d’utilisation, selon les opérations à appliquer au site web. 
    - [F-01a : Ajouter un site web](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Diagramme-Use-Case-et-fiches#f-01a--ajouter-un-site-web)
    - [F-01b : Ajouter une page à un site web](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Diagramme-Use-Case-et-fiches#f-01b--ajouter-une-page-à-un-site-web)
- F-02 - Consulter l'état global : simple consultation de données, Use-Case non développé. 
- [F-03 - Lancer un test sur un site web](https://github.com/vvandenschrieck/dev-II-projet-demo-2026/wiki/Diagramme-Use-Case-et-fiches#f-03--lancer-un-test-sur-un-site-web)
- F-04, F-05, F-06 : non développés. 

## F-01a : Ajouter un site web

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v0.1 | 10/10/2026 | Version initiale F-01a | Aucun |

### Résumé
L'utilisatrice souhaite ajouter un site web et les informations associées (nom, page principale). 

### Acteurs
- **Acteur principal :** Utilisatrice
- **Acteurs secondaires :** Aucun

### Préconditions
- Aucun

### Postconditions
- **En cas de succès :** Le site web est ajouté au système avec sa page principale. 
- **En cas d'échec :** Aucune donnée modifiée. 

### Scénario nominal
1. L'utilisatrice encode le nom du site et son URI principale (page d'accueil).
2. Le système vérifie si le nom du site existe déjà puis enregistre le nouveau site. 
3. Le système ajoute la page principale comme première page du site si l'URI de cette page est non vide. 
4. Le système affiche un récapitulatif des informations du site. 

### Scénarios alternatifs
- **2.a. Site existant** : si le nom du site est déjà dans le système, l'ajout est refusé avec un message d'erreur explicatif. 
- **2.b. URI vide : si l'URI fournie pour la page principale est vide, l'ajout est refusé avec un message d'erreur explicatif. 

### Traçabilité
- **Exigences couvertes :** EF-01.1, EF-01.2, EF-01.3
- **Données impliquées :** D-01 (lecture / création)

## F-01b : Ajouter une page à un site web

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v0.1 | 10/10/2026 | Version initiale | Aucun |

### Résumé
L'utilisatrice souhaite ajouter une page à un site web.  

### Acteurs
- **Acteur principal :** Utilisatrice
- **Acteurs secondaires :** Aucun

### Préconditions
- Il existe au moins un site web dans le système. 

### Postconditions
- **En cas de succès :** La page web est associée au site web dans le système. 
- **En cas d'échec :** Aucune donnée modifiée. 

### Scénario nominal
1. L'utilisatrice sélectionne le site web souhaité.
2. Le système affiche les informations du site web. 
3. L'utilisatrice encode les informations de la page à ajouter, à savoir son URI et son nom. 
4. Le système vérifie que la page n'est pas déjà encodée pour ce site, puis l'enregistre. 
5. Le système affiche le récapitulatif des informations du site, avec la liste de ses pages incluant la nouvelle URL. 

### Scénarios alternatifs
- **4.a. Double nom de page** : Si le site possède déjà une page avec ce nom, le système refuse l'encodage par un message d'erreur explicatif.  
- **4.b. Double URI** : Si le site possède déjà une page avec cette URI, le système refuse l'encodage par un message d'erreur explicatif.  
- **4.c. URI ou nom invalide ** : Si l'URI ou le nom sont vides, le système refuse l'encodage de la page par un message d'erreur explicatif.  

### Traçabilité
- **Exigences couvertes :** EF-01.4, EF-01.6
- **Données impliquées :** D-01 (lecture / création)

## F-03 : F-03 - Lancer un test sur un site web

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v0.1 | 10/10/2026 | Proposition initiale | Rédigée par Claude Opus 5.5 (Anthropic) à partir du cahier des charges, relue et validée. |

### Résumé
Le système exécute une batterie de tests de disponibilité et de performance sur un site web (ou sur l'ensemble des sites), enregistre les résultats et met à jour le statut du site. La batterie est déclenchée soit à la demande de l'utilisateur, soit périodiquement par le planificateur de tests.

### Acteurs
- **Acteurs principaux :** Utilisateur (déclenchement à la demande), Planificateur de tests « system » (déclenchement périodique)

### Déclencheurs
- L'utilisateur demande l'exécution d'une batterie de tests sur un site (EF-03.1, EF-03.3) ou sur l'ensemble des sites (EF-03.4).
- La période de test configurée arrive à échéance (EF-03.7, EF-03.8).

### Préconditions
- Au moins un site est enregistré dans le système (D-01).

### Postconditions
- **En cas de succès :** les résultats de chaque test exécuté sont enregistrés avec leur horodatage (D-02, D-03) ; le statut de disponibilité (RM-06) et le statut de performance (RM-08) du site sont recalculés ; l'écran de consultation est rafraîchi s'il est ouvert (EF-02.3).
- **En cas d'échec :** aucun statut n'est modifié sur base de résultats non fiables ; l'utilisateur est informé de la cause.

### Scénario nominal
*Déclenchement par l'utilisateur, sur un site, batterie complète.*

1. L'utilisateur sélectionne un site et demande l'exécution d'une batterie de tests.
2. Le système teste l'accessibilité de l'hôte du site au niveau Layer 3 (RM-01), mesure le RTT (RM-07) et enregistre les résultats (D-02, D-03).
3. Le système teste l'ouverture des ports 80/443 de l'hôte au niveau Layer 4 (RM-02) et enregistre le résultat (D-02).
4. Pour chaque page du site, le système charge la page, vérifie le code de réponse HTTP (RM-03, RM-04) et mesure son temps de chargement (RM-07). Il enregistre les résultats (D-02, D-03).
5. Le système calcule le statut de disponibilité du site (RM-06) et son statut de performance (RM-08).
6. Le système affiche le résultat de la batterie et l'horodatage du test.

### Scénarios alternatifs
- **1.a. Déclenchement périodique** : à l'échéance de la période configurée (10 minutes par défaut), le planificateur déclenche une batterie complète sur chaque site enregistré. Les étapes 2 à 5 sont exécutées pour chaque site. L'étape 6 est remplacée par le rafraîchissement de l'écran de consultation, s'il est ouvert (EF-02.3).
- **1.b. Tous les sites** : l'utilisateur demande une batterie sur l'ensemble des sites (EF-03.4). Les étapes 2 à 5 sont exécutées pour chaque site ; l'étape 6 affiche un récapitulatif global.
- **1.c. Disponibilité seule** : l'utilisateur ne demande que les tests de disponibilité (EF-03.1). Les mesures de RTT et de temps de chargement ne sont pas effectuées ; seul le statut de disponibilité est recalculé.
- **1.d. Performance seule** : l'utilisateur ne demande que les tests de performance (EF-03.3). Seuls le RTT et les temps de chargement sont mesurés ; seul le statut de performance est recalculé.
- **2.a. Échec Layer 3** : l'hôte ne répond pas (RM-01). Le site est déclaré indisponible et la batterie s'arrête (EF-03.2). Les tests non exécutés sont enregistrés avec le résultat « inconnu » (voir Q-xx). Reprise à l'étape 5.
- **3.a. Échec Layer 4** : les ports 80/443 sont fermés ou filtrés (RM-02). Le site est déclaré indisponible et la batterie s'arrête (EF-03.2). Reprise à l'étape 5.
- **4.a. Pages en erreur** : une ou plusieurs pages ne se chargent pas ou renvoient une erreur 4xx/5xx. Le système poursuit avec les pages suivantes. Le site est déclaré partiellement indisponible (RM-04) ou indisponible si aucune page ne répond (RM-03).
- **2-4.a. Délai dépassé** : un test ne reçoit pas de réponse dans le délai maximal (Q-07). Il est considéré en échec (EF-03.5) et le scénario se poursuit comme pour l'échec correspondant (2.a, 3.a ou 4.a).

### Scénarios d'erreur
- **2.b. Perte de connectivité du poste** : le poste de l'utilisateur n'a plus accès au réseau. Tous les tests échoueraient et tous les sites seraient déclarés indisponibles à tort. Le système détecte la situation, enregistre les résultats comme « inconnus », ne modifie pas les statuts et informe l'utilisateur (voir Q-xx).
- **2.c. Hôte non résolu** : la résolution DNS de l'URI principale échoue. Le comportement attendu (indisponible ou inconnu) dépend de Q-05.
- **1.e. Batterie déjà en cours** : une batterie est demandée pour un site dont la batterie précédente n'est pas terminée. La nouvelle demande n'est pas lancée et l'utilisateur en est informé (voir Q-xx).


### Traçabilité
- **Exigences couvertes :** EF-03.1 à EF-03.8
- **Règles métier appliquées :** RM-01 à RM-08
- **Données impliquées :** D-01 (lecture), D-02 (création), D-03 (création)
- **Exigences non fonctionnelles concernées :** ENF-03 (exécution autonome des tests périodiques)
- **Questions ouvertes liées :** Q-01, Q-02, Q-03, Q-04, Q-05, Q-07