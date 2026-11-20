Après le [[MVP | MVP ‐ Minimum Viable Product]], le projet évoluera selon les étapes suivantes : 

# [DONE] Sprint 1 : Compléter et automatiser la surveillance

- [x] EF-03.2 : Développer l'ensemble des testeurs (Layer 3, Layer 4, Layer 7)
- [x] EF-03.3 : Tests de performance
- [x] EF-02.1 : Visualiser dispo et performances
- [x] EF-02.3 : Affichage rafraîchit à chaque test
- [x] EF-03.7 : Déclencher automatiquement les tests à une fréquence donnée

# Sprint 2 : Gestion des pages d'un site

- [ ] EF-01.4 : Ajout de pages web
- [ ] EF-01.5 : Suppression de pages web
- [ ] EF-01.6 : Unicité des pages web
- [ ] EF-01.2 et EF-01.3 : Modification d'un site

# Sprint 3 : Interfaces utilisateur

- [ ] Ajout du dashboard (TUI active, GUI passive)
- [ ] GUI et TUI actives


# Etat d'avancement global

## F-01 : Gérer les sites web à surveiller
- [x] EF-01.1 Un site est ajouté dans le système avec son URI principal et un nom permettant de l'identifier de manière unique. La première page est créée sur base de l'URI principal.
- [ ] EF-01.2 L'ajout ou la modification d'un site est refusé si le nom du site existe déjà dans le système.
- [ ] EF-01.3 L'ajout ou la modification d'un site est refusé si l'URI principale est vide.
- [ ] EF-01.4 L'utilisateur peut entrer des pages supplémentaires, identifiées par un nom de page unique pour ce site et par une URI.
- [ ] EF-01.5 L'utilisateur peut supprimer des pages associées à un site Web, à l'exception de sa page principale.
- [ ] EF-01.6 Le système s'assure que les pages d'un site web sont toutes différentes (critère d'unicité = URL)

## [DONE] F-02 : Consulter l'état global des sites web

- [x] EF-02.1 L'utilisateur visualise sur un écran unique la liste des sites web avec leur statut au niveau de disponibilité (RM-06) et de performance (RM-08).
- [x] EF-02.2 L'écran indique l'horodatage du dernier test de chaque site.
- [x] EF-02.3 L'affichage est rafraîchi automatiquement à chaque nouveau résultat, sans action de l'utilisateur.
- [x] EF-02.4 Les sites présentant un souci sont visuellement mis en évidence.

## F-03 : Lancer un test sur un site web

- [x] EF-03.1 Lorsque l'utilisateur le demande, une batterie de tests de disponibilité est lancée sur un site et le statut de ce site est mis à jour en fonction des résultats (D-02).
- [x] EF-03.2 Les tests de disponibilité sont appliqués sur un site dans l'ordre Layer 3 – Layer 4 – Applicatif. Si un test Layer 4 échoue, la batterie de tests s'arrête.
- [x] EF-03.3 Lorsque l'utilisateur le demande, une batterie de tests de performance est lancée sur un site et le statut de ce site est mis à jour en fonction des résultats (D-03).
- [x] EF-03.4 L'utilisateur peut également déclencher une batterie de tests sur l'ensemble des sites.
- [x] EF-03.5 Un test qui dépasse un délai maximal (timeout, à définir, voir Q-07) est considéré en échec.
- [x] EF-03.6 Le système ne modifie ni n'instrumente le code des sites surveillés (périmètre 2.3).
- [x] EF-03.7 Le système lance périodiquement des batteries de tests complets (disponibilité et performances) sur l'ensemble des sites.
- [ ] EF-03.8 La fréquence de test est configurable, avec une valeur de 10 minutes par défaut.

## F-04 : Examiner l'historique d'un site web
## F-05 : Recevoir une alerte en cas d'indisponibilité d'un site web
## F-06 : Configurer les tests pour chaque site


