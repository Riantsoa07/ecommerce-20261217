# Journal de travail : TD E-commerce FlightPHP, partie 1 (site public)

> Fichier à remplir **pendant** le TD (et non à la fin) et à rendre à la racine du dépôt Git, sous le nom `JOURNAL-DE-TRAVAIL-partie1.md`. La partie 2 aura son propre journal.
> Chaque ligne doit permettre d'identifier **qui** a fait **quoi**, **quand**, avec **quel commit** et **quel prompt**.
> Supprimer les lignes d'exemple (marquées *Exemple*) avant le rendu.

---

## 1. Identification

| Champ | Valeur |
|---|---|
| Promotion / groupe | DSP6|
| Date du TD |17 Decembre 2026 |
| Dépôt Git (URL) | https://github.com/Riantsoa07/ecommerce4891-4911.git|
| Branche rendue | `main` |
| Dernier commit rendu (hash) | |
| Lien vers le dépôt public ou accès donné à l'enseignant | https://github.com/Riantsoa07/ecommerce4891-4911.git|

### Membres du groupe

| N° | Nom | Prénom | Numéro d'étudiant | E-mail | Identifiant Git (pseudo et e-mail des commits) |
|---|---|---|---|---|---|
| 1 | MAMIZO|Ida Riantsoa | ETU4891| idariantsoamamizo@gmail.com| Riantsoa07|
| 2|RAFALIARISOA  |Felaniaina Lucie |ETU4911 |rafaliarisoafelana@gmail.com | Felana42|

> L'identifiant Git doit correspondre aux auteurs des commits (`git config user.name` et `git config user.email`). Chaque membre fait ses propres commits depuis son compte.

---

## 2. Répartition des tâches

Une ligne par étape de la partie 1 (étapes 0 à 3). Le statut prend l'une des valeurs : `à faire`, `en cours`, `terminé`, `non fait`.

| Étape | Tâche | Responsable principal | Aide apportée par | Statut | Commits (hash courts) |
|---|---|---|---|---|---|
| 0 | Installation FlightPHP, layout, header, footer, extraction du CSS (`style.css`), chemins `/assets/images` |Riantsoa |amis | | |
| 1 | Table `categorie`, menu, bande, vignettes et footer issus de la base | Felana|amis| | |
| 2 | Table `produit`, page `/produits` et filtre par catégorie, nouveautés de l'accueil | Riantsoa| ChatGPT| | |
| 3 | Fiche produit dynamique (prix, quantité et total), produits similaires | Felana|ChatGPT | | |

---

## 3. Journal chronologique

Une entrée par séance de travail et par personne. Écrire l'entrée au moment du travail.

| Date | Début | Fin | Auteur | Étape | Travail réalisé | Fichiers touchés | Commit(s) | Résultat (OK, partiel, bloqué) |
|---|---|---|---|---|---|---|---|---|
| *Exemple* 17/12/2026 | 08:30 | 09:10 | Prénom NOM | 1 | Création de `categorie`, fonction `liste_categories()`, menu et vignettes de l'accueil en boucle | `sql/schema.sql`, `app/models/categorie.php`, `app/views/partials/header.php`, `app/views/home.php` | `a1b2c3d` | OK |
| 17-12-2026| 09:10| 10:12| MAMIZO Ida Riantosa| 0|Css et l'image avec creation footer et header |footer.php et header.php | code| ok|
| 17-12-2026| 09:10| 10:12| RAFALIARISOA Felaniaina Lucie| 1|creation du code produit et views | produit.php et home,fiche|produit |ok|
| 17-12-2026 |10:20 | 11:30| MAMIZO Ida Riantosa| 2 et 3|Faire le fiche dynamique du produit |index |accueil | ok|

---

## 4. Journal des prompts (usage d'une IA)

Tout prompt envoyé à une IA (ChatGPT, Claude, Copilot, Gemini, etc.) est consigné ici, y compris les questions courtes. Le prompt est copié **tel quel**. Si aucune IA n'a été utilisée, l'écrire clairement : « Aucune IA utilisée ».

Un bloc par prompt. Copier le modèle.

### Prompt n° 1

- **Date et heure :**17/12/2026 – vers 09:38
- **Auteur :** MAMIZO Ida Riantsoa
- **Outil et modèle :** ChatGPT – GPT-6
- **Étape concernée :**Intégration du design Hexashop
- **Objectif visé :**Comprendre le rôle du CSS et son fonctionnement dans l'affichage du site.

**Prompt envoyé :**

```text
Explique-moi comment fonctionne le design du template Hexashop,
le rôle des fichiers CSS et comment ils sont liés aux pages
de mon application.
```

**Réponse de l'IA (résumé en 2 à 5 lignes) :**
L'IA a expliqué le rôle des fichiers CSS dans la présentation du site.
Elle a également expliqué comment les feuilles de style sont liées
aux pages HTML/PHP pour afficher les couleurs, les tailles,
les espacements et la mise en page.
> ...

**Utilisation de la réponse :** `utilisée telle quelle` / `utilisée après modification` / `rejetée`

- **Modifications faites par l'étudiant et raison :** Les explications ont été adaptées aux fichiers réellement présents dans le projet afin de mieux comprendre leur utilisation.
- **Vérification :** Lecture du fichier CSS, vérification de son lien dans layout.php et observation du rendu dans le navigateur
- **Fichier(s) et commit concernés :** public/assets/css/style.css, public/assets/images/, app/views/layout.php. Commit : à compléter.
- **Explication personnelle :**  public/assets/css/style.css, public/assets/images/, app/views/layout.php. Commit : à compléter.

Explication personnelle : Le fichier CSS sert à définir l'apparence du site, comme les couleurs, les dimensions et les espacements

### Prompt n° 2

- **Date et heure :** 17/12/2026 – vers 09:20
- **Auteur :**RAFALIARISOA Felaniaina Lucie
- **Outil et modèle :**ChatGPT – GPT-6
- **Étape concernée :**Développement de l'application e-commerce avec FlightPHP et SQLite.
- **Objectif visé :**Obtenir une application e-commerce fonctionnelle, organisée en plusieurs fichiers et respectant l'architecture demandée.

**Prompt envoyé :**

```text
Explique-moi comment fonctionne ce projet e-commerce avec PHP,
FlightPHP et SQLite. Aide-moi à comprendre le rôle de chaque fichier
et comment les différentes parties communiquent entre elles.
```

**Réponse de l'IA (résumé) :**
L'IA a expliqué l'organisation du projet et le rôle des différents fichiers.
Elle a présenté le fonctionnement des routes, des modèles et des vues,
ainsi que la communication avec la base de données SQLite.
> ...

**Utilisation de la réponse :** utilisée après modification

- **Modifications faites par l'étudiant et raison :** Les explications ont été reformulées et adaptées à la structure réelle du projet pour mieux comprendre le fonctionnement de chaque fichier.
- **Vérification :**Lecture des fichiers PHP, vérification des routes et observation du fonctionnement de l'application dans le navigateur.
- **Fichier(s) et commit concernés :**public/index.php, app/models/, app/views/, data/shop.db. Commit : à compléter
- **Explication personnelle :**Les routes permettent d'accéder aux différentes pages du site. Les modèles récupèrent les informations dans la base SQLite et les vues affichent ces informations à l'utilisateur

*(ajouter autant de blocs que nécessaire)*

### Récapitulatif des prompts

| N° | Auteur | Étape | Utilisation (telle quelle, modifiée, rejetée) | Commit |
|---|---|---|---|---|
| 1 |Riantsoa | Développement de l'application e-commerce| Modifie| |
| 2 |FELANA | ntégration du design Hexashop|Modifie | |

---

## 5. Difficultés rencontrées

| Date | Auteur | Étape | Problème (message d'erreur exact) | Cause trouvée | Solution appliquée | Source utilisée (cours, documentation, IA, camarade) |
|---|---|---|---|---|---|---|
| 17/12/2026 | MAMIZO Ida Riantsoa | Accès au dossier du projet | `bash: cd: ecommerce-flightphp-partie1: Aucun fichier ou dossier de ce nom` | Le dossier du projet avait été renommé `ecommerce`. | Utiliser la commande `cd ecommerce` pour accéder au bon dossier. | IA |
| 17/12/2026 | MAMIZO Ida Riantsoa | Lancement de l'application PHP | `Failed to open stream: No such file or directory` concernant `vendor/autoload.php` | Les dépendances Composer n'étaient pas encore installées. | Exécuter `composer install` depuis le dossier racine du projet. | IA, documentation Composer |
| 17/12/2026 | MAMIZO Ida Riantsoa | Intégration du design | Le design obtenu ne correspondait pas exactement au template original Hexashop. | Les fichiers CSS originaux du template n'étaient pas encore retrouvés et intégrés. | Rechercher les fichiers originaux du template et vérifier les chemins des ressources. | IA 

---

## 6. Contribution et compréhension

### Contribution de chaque membre

Coller ici le résultat de la commande suivante, exécutée à la fin du TD :

```text
git shortlog -sne --all
```

| Membre | Nombre de commits | Part estimée du travail (%) | Parties réalisées |
|---|---|---|---|
| Riantsoa| 4| | Mise en place et compréhension du projet e-commerce, lancement de l'application et intégration du design.|
| Felana| | 3| |

### Questions de compréhension (réponses individuelles, 3 lignes maximum)

| Question | Réponse de l'étudiant 1 | Réponse de l'étudiant 2 |
|---|---|---|
| Pourquoi les chemins `assets/images/...` du template ont-ils été remplacés par `/assets/images/...` ? | | |
| Pourquoi les styles écrits en ligne dans les pages du template ont-ils été regroupés dans `style.css` avec des variables CSS ? | | |
| Pourquoi utilise-t-on une requête préparée au lieu de concaténer l'identifiant dans le SQL ? | | |
| Quelle partie du code a été la plus difficile à écrire, et pourquoi ? | | |

---

## 7. Auto-évaluation

| Étape | Terminé (oui, partiel, non) | Reste à faire ou limites connues |
|---|---|---|
| 0 | | |
| 1 | | |
| 2 | | |
| 3 | | |

---

## 8. Liste de contrôle avant rendu

- [ ] Le dépôt est accessible à l'enseignant (public ou accès accordé)
- [ ] Le lien du dépôt et le hash du dernier commit sont renseignés (section 1)
- [ ] Tous les membres ont des commits à leur nom
- [ ] Les messages de commit suivent le format `[etape-N] description courte`
- [ ] Le fichier `sql/schema.sql` crée la base et insère des données de test (catégories et produits)
- [ ] Le projet démarre avec `composer install` puis `php -S localhost:8000 -t public`
- [ ] Les pages d'accueil, de liste et de fiche sont fidèles à `index.html`, `products.html` et `single-product.html` (couleurs, polices, images)
- [ ] Les chemins des images et des feuilles CSS commencent par `/` et les styles sont dans `public/assets/css/`
- [ ] Les sections 2, 3, 4 et 6 sont remplies
- [ ] Chaque prompt IA figure dans la section 4, avec son auteur
- [ ] Les lignes d'exemple ont été supprimées
