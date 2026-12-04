<p align="center">
  <img src="logos/logo-fds-bleu-transparent.png" alt="Fête de la Science" height="90">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="logos/logo_couleur_ua.png" alt="Université des Antilles" height="90">
</p>

<h1 align="center">YOLO cuisto 🍽️</h1>

---

## Sommaire

- [Sommaire](#sommaire)
- [Le projet](#le-projet)
- [Objectifs](#objectifs)
- [Déroulé de l'atelier](#déroulé-de-latelier)
- [Fonctionnement de l'application](#fonctionnement-de-lapplication)
- [Technologies utilisées](#technologies-utilisées)
- [Installation](#installation)
- [Lancement](#lancement)
- [Configuration](#configuration)
  - [Photos d'exemple (prompts visuels)](#photos-dexemple-prompts-visuels)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Le calcul du score](#le-calcul-du-score)
- [Données et vie privée](#données-et-vie-privée)
- [L'équipe](#léquipe)
- [Remerciements](#remerciements)

---

## Le projet

**YOLO cuisto** est un atelier conçu par cinq doctorants de l'**Université des Antilles** pour la **Fête de la Science 2026**.
Il s'adresse à des groupes d'élèves, de l'école primaire au lycée, et à leurs enseignants, qui passent environ 15 minutes sur le stand.
Le jour de l'atelier, des étudiants de licence sont aussi venus le découvrir.

Les élèves deviennent l'équipe cuisine de leur établissement. Le groupe tire une fiche profil, élève ou professionnel
(l'athlète, la végétarienne, le candidat au bac, le prof de sport…) et doit composer,
avec des aliments factices de type dînette, **l'assiette de cantine la plus adaptée à ses besoins**.

L'assiette passe ensuite devant une caméra : un modèle d'intelligence artificielle, **YOLO**,
reconnaît les aliments. L'application calcule un **score de proximité** avec les besoins de la fiche
et propose une **recette inventée** à partir des aliments choisis.

L'atelier met en valeur les domaines de recherche de l'équipe : l'informatique et l'intelligence artificielle,
la bio-informatique et la biostatistique, et les sciences de l'éducation (la cantine comme lieu d'apprentissage).

## Objectifs

- **Faire découvrir l'intelligence artificielle** : montrer comment un modèle reconnaît des objets dans une image,
  et comment un autre modèle peut écrire une recette.
- **Développer l'esprit critique** : l'IA peut se tromper (un aliment caché, mal orienté ou inconnu du modèle).
  Les élèves corrigent eux-mêmes la liste détectée.
- **Sensibiliser à l'équilibre alimentaire** : composer un repas en fonction des besoins d'une personne
  (glucides, fibres, protéines, lipides).
- **Montrer la recherche en action** : relier une activité concrète à plusieurs disciplines scientifiques,
  y compris les sciences humaines et sociales.

## Déroulé de l'atelier

| Étape | Ce qui se passe |
| --- | --- |
| 1. Accueil | Tirage de la fiche profil, explication du stand |
| 2. Composition | Le groupe compose son assiette avec la dînette, avec une explication des macronutriments (glucides, fibres, protéines, lipides) et des autres éléments de la fiche |
| 3. Passage devant YOLO | Choix du nom d'équipe, détection des aliments, correction de la liste, calcul du score |
| 4. Recette et classement | Découverte de la recette inventée et du classement |

## Fonctionnement de l'application

L'application est un site web qui tourne sur l'ordinateur du stand. Elle comporte quatre pages :

| Page | Adresse | Rôle |
| --- | --- | --- |
| **Accueil** | `/` | Nom de l'équipe, choix de la fiche tirée (les élèves en haut, les professionnels en bas), tableau des scores de la journée |
| **Détection** | `/detection` | Caméra en plein écran avec les aliments encadrés par YOLO. Chaque aliment détecté s'ajoute à la liste, que les élèves ajustent avec −, + et ✕ |
| **Résultat** | `/resultat` | Score, comparaison de l'assiette avec les objectifs de la fiche, recette inventée |
| **Fiches** | `/profils` | Les fiches profils et les fiches aliments, en consultation |

```
 Fiche tirée + nom d'équipe
            │
            ▼
 Caméra ──► YOLOE ──► liste des aliments ──► correction par les élèves
                                                    │
                          ┌─────────────────────────┴───────────────┐
                          ▼                                         ▼
               Score de proximité                      Recette inventée
          (apports nutritionnels / fiche)        (Gemini, sinon Ollama en local)
                          └─────────────────────────┬───────────────┘
                                                    ▼
                                         Tableau des scores
```

## Technologies utilisées

| Domaine | Technologie | Utilisation |
| --- | --- | --- |
| Vision par ordinateur | [YOLOE-26](https://docs.ultralytics.com/models/yoloe/) (Ultralytics) | Détection des aliments en temps réel. YOLOE est un modèle « à vocabulaire ouvert » : on lui donne en texte la liste des aliments à chercher, sans réentraînement |
| Apprentissage profond | [PyTorch](https://pytorch.org) + CUDA | Exécution du modèle sur la carte graphique |
| Caméra et images | [OpenCV](https://opencv.org), [Pillow](https://python-pillow.org) | Lecture de la webcam, dessin des cadres et des noms d'aliments |
| Serveur web | [FastAPI](https://fastapi.tiangolo.com), [Uvicorn](https://www.uvicorn.org) | Pages, API et flux vidéo |
| Interface | HTML, CSS et JavaScript, sans framework | Les quatre pages, utilisables sans connexion internet |
| Recettes | [Gemini](https://ai.google.dev) (en ligne) et [Ollama](https://ollama.com) (en local) | Invention d'une recette qui combine les aliments de l'assiette. Si aucun modèle ne répond, une recette de secours est construite sans IA |
| Stockage | Fichiers JSON | Fiches aliments et profils, scores de la journée |

**Matériel utilisé sur le stand** : deux ordinateurs portables avec une carte graphique NVIDIA
(une RTX 4060 et une RTX 3050, 8 Go chacune), une webcam placée au-dessus du plan de travail et des aliments factices.

## Installation

Prérequis : **Python 3.10 ou plus récent**, et idéalement une **carte graphique NVIDIA**.

1. **Installer PyTorch** avec la commande adaptée à votre ordinateur, donnée sur [pytorch.org](https://pytorch.org/get-started/locally/)
   (version CUDA avec une carte graphique NVIDIA, version CPU sinon).
2. **Installer les autres dépendances** :
   ```
   pip install -r requirements.txt
   ```
3. **(Facultatif) Recettes avec Gemini** : créer une clé gratuite sur [Google AI Studio](https://aistudio.google.com/apikey),
   puis la placer dans la variable d'environnement `GEMINI_API_KEY` :
   ```
   setx GEMINI_API_KEY "votre-clé"
   ```
   (sous Windows ; rouvrir ensuite le terminal). La clé ne doit jamais être écrite dans le code.
4. **(Facultatif) Recettes avec Ollama, sans internet** : installer [Ollama](https://ollama.com), puis télécharger le modèle :
   ```
   ollama pull gemma3:4b
   ```

Au premier lancement, YOLOE télécharge ses poids et son encodeur de texte (environ 1 Go) : **internet est nécessaire une fois**.
Ensuite, la détection fonctionne hors ligne.

## Lancement

```
python -m app
```

Ouvrir ensuite **http://localhost:8000** dans un navigateur, de préférence en plein écran (touche F11).

Le modèle YOLOE est chargé au démarrage du serveur. La caméra ne s'allume que lorsque la page de détection est ouverte,
et s'éteint quelques secondes après l'avoir quittée.

## Configuration

Tous les réglages sont regroupés dans [`app/config.py`](app/config.py) :

| Réglage | Rôle |
| --- | --- |
| `CAMERA_INDEX` | Caméra utilisée au démarrage (on peut aussi la changer depuis la page de détection) |
| `MODELE_YOLO` | Modèle de détection : `yoloe-26l-seg.pt` par défaut (tailles n, s, m, l, x) |
| `RESOLUTION_CAMERA` | Résolution demandée à la caméra |
| `TAILLE_IMAGE_YOLO` | Taille de l'image analysée : plus grande, elle aide à voir les petits objets mais ralentit la détection |
| `SEUIL_CONFIANCE` | Confiance minimale pour qu'un aliment soit retenu |
| `EXEMPLES_VISUELS`, `SEUIL_CONFIANCE_VISUEL` | Utilisation des photos d'exemple (voir ci-dessous) et leur confiance minimale |
| `BONUS_BON_PROFIL` | Points ajoutés quand l'assiette correspond le mieux à la fiche tirée (50 par défaut) |
| `MALUS_ALLERGIE`, `MALUS_INTERDIT` | Points retirés quand l'assiette contient l'allergie ou l'interdit de la fiche (50 et 20 par défaut) |
| `FOURNISSEURS_RECETTE` | Ordre des modèles de langage essayés pour la recette |
| `OLLAMA_MODELE`, `GEMINI_MODELE` | Modèles de langage utilisés |

Les fiches sont dans le dossier [`data/`](data/) et peuvent être modifiées sans toucher au code :

- [`profils_yolo_cuistot.json`](data/profils_yolo_cuistot.json) : les 12 fiches profils et leurs objectifs nutritionnels de la journée. Les images sont dans [`logos/fiches_profils_png_haute_definition/`](logos/fiches_profils_png_haute_definition/), et `python outils/generer_pdf_fiches.py` en fait des PDF de cartes A5 à imprimer (un fichier par feuille A4 de deux cartes, logo au dos) ;
- [`aliments.json`](data/aliments.json) : environ 159 aliments, avec leur nom, le texte cherché par YOLOE (`prompt_yolo`),
  leurs apports et l'indication des bases d'entraînement qui les contiennent (`connu_yolo`) ;
- [`contraintes_profils.json`](data/contraintes_profils.json) : pour chaque allergie et chaque interdit des fiches, les aliments qui déclenchent le malus ;
- [`cahier_des_charges.json`](data/cahier_des_charges.json) : règles de la cantine.

### Photos d'exemple (prompts visuels)

Les aliments de dînette ne ressemblent pas toujours à ce que YOLOE a appris avec des mots (« pig », « carrot »).
On peut lui montrer des **photos des vrais jouets** : chaque aliment photographié reçoit une « empreinte visuelle »
qui s'ajoute à son prompt texte. Le modèle n'est pas réentraîné.

1. Mettre 3 à 5 photos par aliment dans `data/exemples_visuels/<classe_yolo>/` (le nom du dossier est le `classe_yolo` de l'aliment) ;
2. Encadrer l'aliment sur chaque photo : `python outils/annoter_exemples.py` (un cadre est proposé, Entrée pour le valider) ;
3. Relancer l'application : les empreintes sont calculées au démarrage, puis gardées en cache.

Photographier aussi les jouets qui se ressemblent (agneau, porc, bœuf…) : sinon l'empreinte de l'un attire les autres.

## Organisation du dépôt

```
FDS_yolocuistot/
├── app/                   Serveur Python
│   ├── main.py            Pages, API et flux vidéo
│   ├── detection.py       Caméra et détection YOLOE (en tâche de fond)
│   ├── exemples_visuels.py   Empreintes visuelles calculées à partir des photos d'exemple
│   ├── scoring.py         Calcul du score
│   ├── recette.py         Recette inventée par un modèle de langage, ou recette de secours
│   ├── stockage.py        Enregistrement des scores
│   ├── donnees.py         Lecture des fiches
│   └── config.py          Réglages
├── static/                Interface web (HTML, CSS, JavaScript)
├── data/                  Fiches profils, fiches aliments, photos d'exemple, scores de la journée
├── outils/                Annotation des photos d'exemple, export et PDF des fiches
├── logos/                 Logos de la Fête de la Science et de l'Université des Antilles
└── requirements.txt       Dépendances Python
```

## Le calcul du score

1. On additionne les apports de tous les aliments de l'assiette (en tenant compte des quantités).
2. Pour chaque catégorie (glucides, fibres, protéines, lipides), on mesure l'écart en grammes avec l'objectif de la fiche :
   `|objectif − total|`.
3. L'écart total est la somme de ces écarts.
4. Le score de base est `(somme des objectifs − écart total) / somme des objectifs × 100` (minimum 0) :
   un pourcentage de réussite, 100 pour une assiette parfaite, comparable quelle que soit la fiche tirée.
5. **Bonus de +50 points** si, parmi toutes les fiches, celle dont l'assiette est la plus proche est bien la fiche tirée par le groupe.
6. **Malus** : −50 points si l'assiette contient un aliment auquel la personne est allergique (de quoi annuler le bonus),
   −20 points si elle contient son aliment interdit. Chaque malus ne compte qu'une fois, et le score ne descend pas sous 0.
   Les aliments concernés sont listés dans [`contraintes_profils.json`](data/contraintes_profils.json).


## Données et vie privée

- Les **images de la caméra ne sont jamais enregistrées** ni envoyées sur internet : elles sont analysées sur l'ordinateur du stand.
- Le tableau des scores ne contient que le **nom d'équipe** choisi par les élèves, la fiche tirée, l'assiette et la recette.
- Pour la recette avec Gemini, seuls la **liste des aliments** et le **nom de la fiche profil** sont envoyés à Google.
  Avec Ollama, rien ne quitte l'ordinateur.
- Pour remettre le tableau des scores à zéro, il suffit de supprimer le fichier `data/scores.json` (ou de le vider).

## L'équipe

L'atelier a été imaginé et animé par cinq doctorants de l'Université des Antilles :

<p align="center">
  <img src="equipe_yolo_cuistot.jpeg" alt="L'équipe YOLO cuisto sur le stand de la Fête de la Science" width="600">
</p>

| Doctorant·e | Domaine | Contribution à l'atelier |
| --- | --- | --- |
| **Ludivine** | Informatique | Détection des aliments avec YOLO, application web |
| **Ruben** | Informatique | Détection des aliments avec YOLO, application web |
| **Émilie** | Biostatistique | Explication des macronutriments et des valeurs nutritionnelles |
| **Anne-Sophie** | Bio-informatique | Explication des macronutriments et des valeurs nutritionnelles |
| **Janice** | Sciences de l'éducation et de la formation | La cantine comme espace éducatif |

## Remerciements

Nous remercions chaleureusement :

- la **[Fête de la Science](https://www.fetedelascience.fr)**, qui offre chaque année un espace de rencontre entre la recherche et le public ;
- le **laboratoire LAMIA** (Laboratoire de Mathématiques Informatique et Applications) de l'Université des Antilles, pour son soutien ;
- l'**Archipel des Sciences**, centre de culture scientifique, technique et industrielle de Guadeloupe, pour son accompagnement ;
- **Monsieur Cholet** et **Madame De La Cruz**, pour leur accompagnement administratif ;
- les **agents de l'Université des Antilles** qui nous ont aidés à mettre en place les stands.
