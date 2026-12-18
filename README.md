# La Manubox – Projet Studio

> Offre en ligne d'un loueur de box de stockage : identité, contenus, objets 3D, landing page WordPress et configurateur PHP autonome.

Projet réalisé dans le cadre du **Projet Studio – LA MANU (Grande École Création, Management, Numérique)**.
Durée : 7 jours × 6 h (42 h de production) + 1 h de revue de projet.

---

## Sommaire

1. [Contexte](#contexte)
2. [Objectifs du MVP](#objectifs-du-mvp)
3. [Architecture du projet](#architecture-du-projet)
4. [Prérequis](#prérequis)
5. [Installation – Landing page WordPress](#installation--landing-page-wordpress)
6. [Installation – Configurateur PHP](#installation--configurateur-php)
7. [Règle de calcul du configurateur](#règle-de-calcul-du-configurateur)
8. [Parcours utilisateur](#parcours-utilisateur)
9. [Choix de conception](#choix-de-conception)
10. [Livrables](#livrables)
11. [Équipe](#équipe)
12. [Planning](#planning)

---

## Contexte

**La Manubox** loue des box de stockage individuels, fermés et accessibles 7 j/7, aux portes d'Amiens, en trois tailles : **9 m³, 15 m³ et 20 m³**.

**Problème** : les clients ne savent pas quelle taille choisir. Ils appellent, louent trop grand (et paient pour rien) ou trop petit (et doivent revenir). Le site actuel se résume à une grille de prix et renvoie l'image d'un hangar en tôle au bord de la rocade.

**Cibles**
- Particuliers (déménagement, travaux, succession ou séparation)
- Étudiants (été, semestre à l'étranger)
- Artisans et petits commerçants (matériel, marchandises)

**Ambition** : « Vous savez en 3 minutes quelle box il vous faut, et combien ça coûte. »

## Objectifs du MVP

- Une **identité** de marque et une plateforme de marque cohérentes
- Une **landing page WordPress** à mise en page dynamique, entièrement administrable par les gérants (CPT + ACF)
- Un **configurateur PHP autonome**, séparé de WordPress, qui calcule le volume et recommande la box
- Une **bibliothèque d'objets 3D** modélisés dans Blender à leurs dimensions réelles
- Une **demande de devis** en fin de parcours (sans paiement en ligne)

## Architecture du projet

```
.
├── README.md                 # Ce fichier
├── wordpress-theme/          # Thème WordPress (CPT, ACF, SCSS)
│   └── README.md             # Installation du thème
├── configurateur/            # Application PHP autonome
│   ├── README.md             # Installation du configurateur
│   ├── src/                  # Classes métier (logique)
│   ├── templates/            # Affichage (séparé de la logique)
│   ├── public/               # Point d'entrée, assets
│   └── database/             # Schéma SQL + données (objets, box, devis)
├── scss-shared/              # Variables SCSS communes (charte graphique)
├── 3d/                       # Fichiers .blend, exports, rendus
├── communication/            # Dossier de communication (PDF)
└── docs/                     # Journaux de bord, démo vidéo, liens
```

> ⚠️ Adapter cette arborescence à la structure réelle du dépôt.

**Principe clé** : le configurateur est **distinct** de la vitrine WordPress (son propre dossier, sa propre base de données, son propre code). La landing page y renvoie via ses appels à l'action. Les deux parties partagent la même charte graphique grâce à des variables SCSS communes.

## Prérequis

| Composant | Version |
|-----------|---------|
| PHP | `<à compléter>` |
| MySQL / MariaDB | `<à compléter>` |
| WordPress | `<à compléter>` |
| Node.js + Sass (compilation SCSS) | `<à compléter>` |
| Serveur local (XAMPP, MAMP, Laragon, Docker…) | `<à compléter>` |
| Blender (pour ouvrir les `.blend`) | `<à compléter>` |

## Installation – Landing page WordPress

1. Installer WordPress en local et créer une base de données dédiée.
2. Importer l'export complet du site (`<fichier d'export à indiquer>`).
3. Copier le thème dans `wp-content/themes/` et l'activer.
4. Installer et activer **Advanced Custom Fields** (ACF).
5. Compiler le SCSS :
   ```bash
   npm install
   npm run build   # ou la commande définie dans le projet
   ```
6. Vérifier que les types de contenus personnalisés (CPT) sont bien présents dans l'administration.
7. Renseigner l'URL du configurateur dans `<réglage à indiquer>` pour que les boutons d'appel à l'action y renvoient.

**Accès administration (local)** : `<identifiants à compléter>`

## Installation – Configurateur PHP

1. Placer le dossier `configurateur/` dans le répertoire servi par votre serveur local.
2. Créer la base de données et importer le schéma et les données :
   ```bash
   mysql -u <user> -p <nom_base> < database/schema.sql
   ```
3. Copier le fichier de configuration et le renseigner :
   ```bash
   cp config.example.php config.php
   ```
   - Paramètres de connexion à la base (PDO)
   - **Coefficient de remplissage** (voir ci-dessous)
   - Tarifs mensuels des box 9 / 15 / 20 m³
4. Compiler le SCSS si nécessaire.
5. Ouvrir `http://localhost/<chemin>/configurateur/public/`.

**Bonnes pratiques mises en œuvre**
- Programmation orientée objet (classes)
- Séparation logique / affichage
- Requêtes préparées (PDO)
- Jeton CSRF sur les formulaires

## Règle de calcul du configurateur

```
Volume d'un objet   = longueur × largeur × hauteur
Volume total        = Σ (volume objet × quantité)
Volume à stocker    = Volume total × coefficient de remplissage
```

Le volume à stocker est ensuite comparé aux trois tailles :

| Volume à stocker | Recommandation |
|------------------|----------------|
| ≤ 9 m³ | Box 9 m³ |
| ≤ 15 m³ | Box 15 m³ |
| ≤ 20 m³ | Box 20 m³ |
| > 20 m³ | Deux box, ou contact direct |

**Coefficient de remplissage** : `<valeur à compléter>`, réglable dans la configuration de l'application.
**Justification** : `<à compléter : tient compte des vides entre les objets, de la difficulté d'empilement, etc.>`

## Parcours utilisateur

1. Parcourir la bibliothèque d'objets, classée par pièce (salon, chambre, cuisine, cartons…).
2. Glisser-déposer les objets dans la zone de chargement, en ajouter plusieurs exemplaires ou en retirer.
3. Voir le volume total se mettre à jour à chaque ajout.
4. Obtenir la box recommandée (9, 15 ou 20 m³) avec son prix mensuel.
5. Envoyer la demande de devis : coordonnées, date de début, durée estimée. La liste des objets est jointe automatiquement.

### Fonctionnalités bonus

Cocher celles réellement implémentées :

- [ ] Placement réel dans le plan de la box (rotation, détection des chevauchements)
- [ ] Vue isométrique (rendus Blender) ou vue 3D temps réel (Three.js / glTF)
- [ ] Sauvegarde de la configuration par lien partageable
- [ ] Ajout d'un objet « hors liste » avec ses dimensions
- [ ] Passerelle avec la vitrine (tarifs lus via l'API REST WordPress)

## Choix de conception

> Chaque choix doit pouvoir être expliqué devant le client.

| Sujet | Notre choix | Justification |
|-------|-------------|---------------|
| Positionnement / ton | `<à compléter>` | `<à compléter>` |
| Direction artistique | `<à compléter>` | `<à compléter>` |
| Mode de représentation | `<à compléter>` | `<à compléter>` |
| Architecture de la landing | `<à compléter>` | `<à compléter>` |
| Nom de l'offre / du configurateur | `<à compléter>` | `<à compléter>` |
| Slogan(s) | `<à compléter>` | `<à compléter>` |

## Livrables

- [ ] Code du thème WordPress + README d'installation (Git)
- [ ] Code du configurateur PHP + README d'installation (Git)
- [ ] Export complet du site WordPress
- [ ] Base de données du configurateur
- [ ] Lien vers le fichier Figma : `<lien>`
- [ ] Dossier de communication en PDF (identité, plateforme de marque, posts, affiche, flyer)
- [ ] Dossier 3D (`.blend`, exports, rendus)
- [ ] Vidéo de démonstration du configurateur (1 à 2 min)
- [ ] Journaux de bord individuels

## Équipe

Équipe de 5 à 6 étudiants (au moins 2 designers et 2 développeurs).

| Rôle | Profil | Responsable |
|------|--------|-------------|
| Contenus et communication | Design | `<nom>` |
| Direction artistique et UX/UI | Design | `<nom>` |
| 3D (Blender) | Design (ouvert aux devs) | `<nom>` |
| Intégration front (WordPress, SCSS) | Dév | `<nom>` |
| Back et configurateur (PHP) | Dév | `<nom>` |

**Organisation** : point d'équipe de 5 min chaque matin, Figma + dépôt Git + tableau de tâches partagés, journal de bord individuel complété chaque soir.

## Planning

| Phase | Durée | Jalon de fin de phase |
|-------|-------|-----------------------|
| Cadrage | J1 · 6 h | Note d'intention validée |
| Conception | J2 – J3 · 12 h | Identité et maquettes validées |
| Production | J4 – J6 · 18 h | Gel des fonctions |
| Finition | J7 · 6 h | Livrables déposés |
| Revue | 1 h | Pitch devant le client |

**Revue (20 min par équipe)** : pitch au client (8 min), démonstration en direct de la landing au devis (7 min), questions du jury (5 min).

---

© LA MANU – Projet Studio *La Manubox*
