**Page générée par IA :** *Cette page a été générée par l'IA Claude (Anthropic), modèle Sonnet 5.5, le 22 novembre 2026. Elle s'appuie sur l'historique Git du projet-démo (commits, tags et extraits de code cités), sur le diaporama du cours « Séparer et synchroniser les interfaces : Observer, MVC et MVP » et sur des échanges avec l'enseignante, qui en a relu et ajusté le contenu. Les exécutions mentionnées (exemple d'abonnement, recherches grep, scénarios de test manuels du présentateur simple) ont été vérifiées dans le dépôt lors de la génération ; le lancement des interfaces et du dashboard n'a pas été testé.*

---

Cette page accompagne le cours sur l'architecture (Observer, MVC et MVP). Elle permet de **rejouer le cours en naviguant dans le projet-démo** : à chaque étape sont indiqués les commits concernés, la commande pour lancer le projet et les éléments à observer.

## Mode d'emploi

Les commandes se lancent depuis la racine du projet.

```bash
git switch --detach <commit ou tag>   # se placer sur un état du projet
git show <commit>                     # lire ce que le commit a changé
git switch main                       # revenir à l'état le plus récent
```

- Python 3.12 est requis. Le dashboard (scénarios 2 et 3) utilise Tkinter, livré avec Python sur la plupart des systèmes.
- L'option `--demo` précharge quelques sites d'essai ; sans elle, le registre démarre vide.
- Les modules contiennent des scénarios de test manuels, qui se lancent par exemple avec `python -m moniteur.interface.presentateur_simple`. Ils n'accèdent jamais au réseau.

| Scénario | Question posée | Repères dans l'historique |
|---|---|---|
| 1. Une interface à la fois | Comment séparer le métier de l'interface ? | `028c5b6`, `b122de3` |
| 2. Une interface active et une passive | Comment la passive apprend-elle que le modèle a changé ? | `698e498`, `eead84c`, `9066df4`, `a70d4be`, tag `dashboard-passif` |
| 3. Deux interfaces actives | Où placer la logique de chaque interface ? | `5b1533d`, `d409ef5`, `fb2337c`, `002225c` à `c9a3963`, tag `dashboard-actif` |

---

## Scénario 1 : une seule interface à la fois

**Situation.** Le projet offre deux interfaces texte, l'interface simple (`print` et `input`) et l'interface Textual. L'utilisatrice en choisit une au lancement, et une seule tourne.

**Commits à lire**
- `028c5b6` : le point d'entrée `main.py` et l'interface texte simple.
- `b122de3` : l'interface Textual.
- `3cdd858` : dernier état avant l'ajout du mécanisme Observer (`git switch --detach 3cdd858`).

**À observer**

`main.py` crée les objets du domaine, puis lance une seule interface selon l'argument de la ligne de commande. Seule l'interface choisie est importée : l'interface simple fonctionne donc sans Textual.

```python
registre = RegistreSites()
...
elif arguments.interface == "simple":
    from moniteur.interface import tui_simple
    tui_simple.lancer(registre, testeurs, config, datetime.now, FREQUENCE_MIN)
else:
    from moniteur.interface import tui_textual
    tui_textual.lancer(registre, testeurs, config, datetime.now, FREQUENCE_MIN)
```

La séparation entre le domaine et les interfaces se vérifie par une recherche. Cette commande ne doit renvoyer aucune ligne :

```bash
grep -rn "^from moniteur.interface" moniteur/domaine/
```

**Essayer**

```bash
python main.py --interface simple --demo
python main.py --interface textual --demo     # nécessite : pip install textual
```

**Limites à identifier**
- Une seule vue à la fois : changer d'interface oblige à relancer.
- Le registre est recréé à chaque lancement : l'état est perdu en quittant.
- Du code d'affichage se retrouve dans les deux interfaces. Les commits `f65cc01` (formatage des durées mis en commun) et la suite de la page montrent comment le projet y répond.

---

## Scénario 2 : une interface active et une interface passive

**Situation.** Le tableau de bord de l'utilisatrice (exigence ENF-05) s'affiche sur un second écran : il n'agit pas sur le modèle, il affiche son état. Trois événements changent le modèle : l'ajout d'un site, un test demandé par l'utilisatrice, et un test périodique lancé sans action de sa part.

**Comment le tableau de bord apprend-il qu'un changement a eu lieu ?**

 Trois réponses sont possibles :

| Option | Principe | Limite |
|---|---|---|
| a | L'interface active prévient directement la passive | Les deux interfaces se connaissent ; les tests périodiques ne sont pas couverts |
| b | La vue passive relit le modèle à intervalle régulier | Décalage égal à la période |
| c | Le modèle informe ses observateurs (patron Observer) | Le domaine doit gérer une liste de rappels |

Le projet a retenu l'option **c**.

**Commits à lire**
- `698e498` : *Ajoute la notification des changements d'état (patron Observer)*. Seuls `registre_sites.py` et `site.py` changent.
- `eead84c` : le présentateur du dashboard, qui s'abonne au registre.
- `9066df4` : la vue Tkinter du dashboard, sans bouton ni saisie.
- `a70d4be` : l'option `--dashboard` de `main.py`.
- Tag `dashboard-passif` (`git switch --detach dashboard-passif`) : l'état complet de ce scénario.

**À observer : le mécanisme Observer dans le domaine**

```python
# moniteur/domaine/registre_sites.py
def abonner(self, rappel: Callable[[], None]) -> None:
    self.__observateurs.append(rappel)

def __notifier(self) -> None:
    """Appelle chaque rappel abonné, une fois l'état cohérent."""
    for rappel in tuple(self.__observateurs):
        rappel()
```

- Le registre ne connaît aucune interface : il garde une liste de fonctions et les appelle.
- Aucune classe `Observateur` n'est nécessaire en Python : toute fonction ou méthode appelable convient.
- `__notifier` parcourt une copie de la liste (`tuple(...)`) : un abonnement ou un désabonnement pendant la notification ne perturbe pas la boucle.
- Le registre relaie aussi les changements de ses sites : lors de l'ajout d'un site, il s'abonne à lui avec `site.abonner(self.__notifier)`. `Site` possède le même couple `abonner` / `__notifier`.

**À observer : l'abonnement côté interface**

```python
# moniteur/interface/presentateur_dashboard.py
registre.abonner(self.rafraichir)
```

**Essayer**

Dans un terminal :

```bash
python main.py --interface simple --demo --dashboard
```

Ajouter un site dans l'interface simple : le dashboard se met à jour sans qu'aucune interface ne connaisse l'autre.

Un abonnement se teste aussi sans interface, dans un script :

```python
from moniteur.domaine.registre_sites import RegistreSites

registre = RegistreSites()
registre.abonner(lambda: print("changement !"))
registre.ajouter_site("A", "http://a")      # affiche : changement !
registre.ajouter_site("a", "http://b")      # ValueError : le nom existe déjà
```

Le refus du nom en double est une exception, pas un changement d'état : aucun rappel n'est appelé.

**Pour aller plus loin**

Le temps qui passe modifie l'affichage sans modifier le modèle : le marqueur « (ancien) » d'un statut dépend de l'horloge. Le dashboard combine donc les options b et c. Le présentateur est appelé par le registre à chaque changement, et la vue rappelle aussi `rafraichir` à intervalle régulier (`vue.boucler(presentateur.rafraichir, INTERVALLE_REVEIL_S, arret)`).

---

## Scénario 3 : deux interfaces actives

**Situation.** Le dashboard reçoit deux boutons : « Tester le site sélectionné » et « Tester tous les sites ». Il agit désormais sur le modèle, comme l'interface simple, et les deux doivent rester synchronisées.

**Commits à lire**
- `5b1533d` : *Rend le dashboard actif pour le lancement des tests*.
- `d409ef5` : correction des boutons, cachés derrière leur barre.
- `fb2337c` : l'interface simple se réaffiche quand un autre fil modifie le registre.
- Tag `dashboard-actif` (`git switch --detach dashboard-actif`) : l'état complet, présentateurs compris.

**Déroulement d'une action : un clic sur « Tester tous les sites »**

1. La vue transmet le clic à son présentateur (`vue.definir_actions(presentateur.tester_site, presentateur.tester_tous)`).
2. Le présentateur lance les tests dans un fil de travail : la fenêtre reste utilisable.
3. Chaque batterie de tests modifie un site. Le registre signale le changement.
4. Le registre appelle chacun de ses rappels.
5. Chaque interface relit le registre et se redessine : le dashboard et l'interface simple.

Le résultat d'un test n'est donc pas dessiné par la vue qui l'a demandé : il arrive par la notification, comme pour l'autre interface.

**À observer : l'assemblage des deux interfaces**

Tkinter exige le fil d'exécution principal. Le dashboard y tourne donc, et l'interface simple tourne dans un fil secondaire. Les deux ne se connaissent pas : elles partagent seulement le registre.

```python
# main.py, lancer_avec_dashboard (abrégé)
def lancer_tui() -> None:
    try:
        tui_simple.lancer(registre, testeurs, config, datetime.now,
                          FREQUENCE_MIN, interruption)
    finally:
        arret.set()

def demarrer_tui() -> None:
    threading.Thread(target=lancer_tui, daemon=True).start()

dashboard_tk.lancer(registre, testeurs, config, datetime.now, arret,
                    demarrer_tui)
```

Du côté de l'interface simple (`fb2337c`), le rappel n'affiche l'écran que si l'interface attend un choix du menu :

```python
# moniteur/interface/tui_simple.py (avant l'introduction du présentateur)
def reafficher() -> None:
    if en_attente.is_set():
        print()
        afficher_sites(registre, config, horloge)
        afficher_menu()
        print("Votre choix : ", end="", flush=True)

registre.abonner(reafficher)
```

**Le cas d'erreur**

Un refus métier est une exception, pas un changement d'état : le registre n'informe personne. Le présentateur de la vue qui a agi intercepte l'exception et transmet le message à sa vue ; l'autre interface ne voit rien et reste exacte.

```python
# moniteur/interface/presentateur_dashboard.py, tester_site
try:
    site = self.__registre.trouver_site(nom)
except ValueError as erreur:
    self.__afficher_message(str(erreur))
    return
```

**Essayer**

```bash
python main.py --interface simple --demo --dashboard
```

Cliquer sur « Tester tous les sites » et observer les deux interfaces. Ctrl+C arrête seulement la surveillance de l'interface simple ; le dashboard se ferme quand l'utilisatrice quitte l'interface simple ou ferme la fenêtre.

**Limites à identifier**
- Le dashboard n'agit que pour lancer des tests : il ne comporte aucun champ de saisie.
- L'interface Textual est exclusive : `--dashboard` n'est accepté qu'avec l'interface simple.
- La cohabitation de deux boucles d'événements (fenêtre et console) passe par des fils d'exécution.

---

## Où mettre la logique de l'interface ? MVP et MVC

**Le besoin.** Quand plusieurs interfaces coexistent, trois responsabilités n'ont pas de lieu naturel avec seulement un modèle et une vue :

1. traduire l'action de l'utilisatrice en appel au modèle et gérer les refus ;
2. préparer l'affichage (formater une durée, choisir la couleur d'une ligne) ;
3. coordonner (lancer un test, déclencher le rafraîchissement).

Elles ne vont pas dans le modèle, qui ne contient ni affichage ni saisie. Placées dans la vue, elles se mélangent au code de dessin et ne se testent qu'avec une fenêtre. Un **troisième rôle** les accueille : le contrôleur en MVC, le présentateur en MVP.

**Ce que le projet a retenu : MVP, avec un présentateur par interface**

| Commit | Contenu |
|---|---|
| `eead84c` | `PresentateurDashboard` |
| `002225c` et `1cddaf1` | `PresentateurSimple`, puis l'interface simple devient une vue sans logique |
| `352cc67` et `c9a3963` | `PresentateurTextual`, puis l'interface Textual devient une vue sans logique |

Dans chaque interface, le présentateur s'abonne au registre, prépare les lignes à afficher et les donne à la vue. La vue lit les saisies, affiche ce qu'elle reçoit et ne connaît ni le registre ni les règles de couleur.

```python
# moniteur/interface/tui_simple.py
presentateur = PresentateurSimple(
    registre, testeurs, config, horloge, reafficher, print
)
```

```python
# moniteur/interface/dashboard_tk.py
vue = VueDashboardTk("Surveillance des sites")
presentateur = PresentateurDashboard(
    registre, testeurs, vue.afficher, vue.afficher_message, config, horloge,
)
vue.definir_actions(presentateur.tester_site, presentateur.tester_tous)
```

Le présentateur reçoit les fonctions d'affichage de la vue : il ne connaît pas Tkinter. Cela se vérifie par une recherche, qui doit renvoyer 0 :

```bash
grep -hn "^import\|^from" moniteur/interface/presentateur_*.py | grep -ci "tkinter\|textual"
```

**Ce qui distingue les présentateurs**

| | `PresentateurSimple` | `PresentateurDashboard` |
|---|---|---|
| Demandes de la vue | ajouter ou modifier un site, gérer les pages, tester, surveiller | tester un site, tester tous les sites |
| Données données à la vue | des blocs (une ligne par site et par page) | une ligne par site, avec sa couleur |
| Exécution des tests | l'un après l'autre, dans le fil de l'appelant | dans un fil de travail |

`PresentateurTextual` (commits `352cc67` et `c9a3963`) joue le même rôle pour l'interface Textual.

**Constat de conception.** Un présentateur par interface ne supprime pas la duplication entre interfaces. Ce qui est identique se partage à part : `formater_duree` a été mis en commun dans `moniteur/domaine/formatage.py` (`f65cc01`).

**MVC : la variante absente du projet.** Dans MVC, la vue lit elle-même le modèle et le formatage reste dans la vue ; le contrôleur reçoit les actions. Le projet n'en contient pas, mais la comparaison éclaire le choix :

| Question de conception | MVC | MVP |
|---|---|---|
| Qui reçoit les actions ? | Le contrôleur | Le présentateur |
| Qui lit le modèle ? | La vue, directement | Le présentateur |
| La vue connaît-elle le modèle ? | Oui, en lecture | Non |
| Où va le formatage ? | Dans la vue | Dans le présentateur |

Les définitions de MVC et de MVP varient selon les auteurs. Le tableau suit celles du cours. Dans MVC, le nombre de contrôleurs n'est pas imposé : un contrôleur par vue (Smalltalk d'origine) ou un contrôleur partagé (MVC des frameworks web) sont possibles.

**Attention au sigle.** MVP désigne ici le patron Model-View-Presenter, à ne pas confondre avec le *Minimum Viable Product* du projet.

---

## Pour rejouer le cours : parcours conseillé

1. Scénario 1 : lire `main.py`, lancer les deux interfaces, exécuter la recherche `grep` sur le domaine.
2. Scénario 2 : lire `git show 698e498`, placer un abonné dans le script de test, puis lancer `--dashboard`.
3. Scénario 3 : lire `git show 5b1533d`, puis suivre le clic de l'étape 1 à l'étape 5 dans `presentateur_dashboard.py`.
4. MVP : comparer `git show 1cddaf1` (l'interface simple perd sa logique) avec `presentateur_simple.py`.

**Questions pour approfondir**
- Que se passe-t-il si un rappel abonné lève une exception ? (voir `__notifier`)
- Pourquoi `__notifier` parcourt-il une copie de la liste des observateurs ?
- Pourquoi le dashboard rappelle-t-il aussi `rafraichir` à intervalle régulier, alors qu'il est abonné au registre ?
- Quelle partie du code deviendrait difficile à tester si la préparation de l'affichage restait dans la vue ?
- Qu'est-ce qui empêche, dans le code actuel, de lancer l'interface Textual avec le dashboard ?
