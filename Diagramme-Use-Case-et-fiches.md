# Diagramme Use Case
<img width="692" height="497" alt="use-case-projet-demo" src="https://github.com/user-attachments/assets/198225ac-b252-4ada-b933-e6774ab8ee8f" />

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v0.1 | 09/10/2026 | Version initiale | Aucun |

Fichier source : [use-case-projet-demo.drawio](https://github.com/user-attachments/files/33254726/use-case-projet-demo.drawio)

# Fiches Use Case

La fonctionnalité F-01 est découpée en plusieurs "sous-Use Case".  

## F-01a : Ajouter un site web

| Version | Date | Modification | Usage IA |
|---|---|---|---|
| v0.1 | 10/10/2026 | Version initiale | Aucun |

### Résumé
L'utilisatrice souhaite ajouter un site web et les informations associées (nom, page principale), ainsi que les pages secondaires  à surveiller. 

### Acteurs
- **Acteur principal :** Utilisatrice
- **Acteurs secondaires :** Aucun

### Préconditions
- Aucun

### Postconditions
- **En cas de succès :** Le site web est ajouté au système avec sa page d'accueil. 
- **En cas d'échec :** Aucune donnée modifiée. 

### Scénario nominal
1. L'utilisatrice encode le nom du site et son URL principale (page d'accueil).
2. Le système vérifie si le nom du site existe déjà puis enregistre le nouveau site. 
3. Le système ajoute la "page d'accueil" comme première page du site
4. Le système affiche un récapitulatif des informations du site. 

### Scénarios alternatifs
- **2.a. Site existant** : si le nom du site est déjà dans le système, l'ajout est refusé avec un message d'erreur explicatif. 

### Traçabilité
- **Exigences couvertes :** EF-01.1, EF-01.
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
- Aucun

### Postconditions
- **En cas de succès :** La page web est associée au site web dans le système. 
- **En cas d'échec :** Aucune donnée modifiée. 

### Scénario nominal
1. L'utilisatrice sélectionne le site web souhaité.
2. Le système affiche les informations du site web. 
3. L'utilisatrice encode les informations de la page à ajouter, à savoir son URL et son nom. 
4. Le système vérifie que la page n'est pas déjà encodée pour ce site, puis l'enregistre. 
5. Le système affiche le récapitulatif des informations du site, avec la liste de ses pages incluant la nouvelle URL. 

### Scénarios alternatifs
- **4.a. Double nom de page** : Si le site possède déjà une page avec ce nom, le système refuse l'encodage par un message d'erreur explicatif.  
- **4.b. Double URL** : Si le site possède déjà une page avec cette URL, le système refuse l'encodage par un message d'erreur explicatif.  

### Traçabilité
- **Exigences couvertes :** EF-01.1, EF-01.4
- **Données impliquées :** D-01 (lecture / création)

## Autres Use Cases liés à F-01, non détaillés
- Modification du nom d'un site
- Suppression d'un site
- Modification d'une page d'un site
- Suppression d'une page d'un site