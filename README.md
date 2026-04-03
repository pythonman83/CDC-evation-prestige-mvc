# ✈️ ÉVASION PRESTIGE DRAGUIGNAN — Cahier des Charges MVC

> **Application web full-stack · Architecture MVC · PHP 8 / PDO / MySQL (InnoDB)**
> Formation DWWM — Titre Professionnel Niveau 5 · MODE 83 Draguignan

---

## 📋 Présentation du projet

**Évasion Prestige Draguignan** est une agence de voyage de luxe fictive proposant des séjours sur-mesure, des expériences VIP, du bien-être et des formules exclusives. Ce projet pédagogique constitue l'épreuve centrale de la formation **Développeur Web et Web Mobile (DWWM)** dispensée au centre de formation **MODE 83** à Draguignan (Var, 83).

Les stagiaires doivent transformer une application front-end existante (HTML5 / CSS3 / Bootstrap 5.3.0 / JavaScript avec LocalStorage) en une **application web full-stack** reposant sur l'architecture **MVC (Modèle-Vue-Contrôleur)** avec un back-end **PHP 8**, un accès aux données via **PDO / MySQL (InnoDB)** et une communication front ↔ back assurée par une **API RESTful en JSON**.

**Aucune ligne de code n'est fournie au départ.** Le cahier des charges est l'unique guide.

---

## 🎯 Objectif pédagogique

Ce projet couvre les **deux activités types** du référentiel DWWM :

| Activité | Intitulé | Compétences |
|----------|----------|-------------|
| **AT1** | Développer la partie front-end | Maquettage, interface statique et adaptable, interface dynamique, solution e-commerce |
| **AT2** | Développer la partie back-end | Base de données, composants d'accès aux données, back-end applicatif, composants e-commerce |

---

## 🏗️ Architecture technique

```
Navigateur (fetch/JSON)
    → index.php (point d'entrée unique)
        → routes/router.php (routeur MVC)
            → controllers/ApiController.php (34 actions)
                → models/ (6 modèles PHP)
                    → MySQL InnoDB (8 tables)
```

### Arborescence obligatoire

```
evasion-prestige-mvc/
├── config/
│   ├── database.php            ← Connexion PDO MySQL (Singleton)
│   └── evasion_prestige.sql    ← Script SQL (8 tables + 14 offres)
├── controllers/
│   └── ApiController.php       ← Contrôleur API (34 actions)
├── models/
│   ├── Product.php             ← CRUD produits / offres
│   ├── User.php                ← Authentification + gestion membres
│   ├── Cart.php                ← Panier BDD (session + user)
│   ├── Wishlist.php            ← Favoris BDD (session + user)
│   ├── Order.php               ← Commandes + items
│   └── Newsletter.php          ← Abonnés newsletter
├── views/
│   └── layout.php              ← Vue principale (HTML complet)
├── public/
│   ├── css/styles.css          ← Feuille de styles
│   ├── js/script.js            ← JavaScript (fetch API, DOM)
│   └── images/                 ← Images des offres + favicon
├── routes/
│   └── router.php              ← Routeur MVC
├── tests/
│   └── index.php               ← Tests unitaires
├── index.php                   ← Point d'entrée unique
└── test.php                    ← Tests PDO + routing + BDD
```

---

## 🗄️ Base de données

Base : `evasion_prestige` · Encodage : `utf8mb4_unicode_ci` · Moteur : **InnoDB**

| Table | Description | Clés étrangères |
|-------|-------------|-----------------|
| `products` | 14 offres de voyage (séjours, formules, expériences, wellness) | — |
| `users` | Membres inscrits (prénom, nom, email, password_hash, points, commandes) | — |
| `cart` | Panier d'achat (session + user) | `product_id → products`, `user_id → users` |
| `wishlist` | Liste de favoris (session + user) | `product_id → products`, `user_id → users` |
| `orders` | Commandes passées (coordonnées client, total, points) | `user_id → users` |
| `order_items` | Détail de chaque commande (produit, quantité, prix unitaire) | `order_id → orders` |
| `newsletter` | Abonnés newsletter (email unique) | — |
| `settings` | Paramètres par session (devise EUR/USD/CHF) | — |

---

## 🔌 API RESTful — 34 actions

Toutes les interactions passent par `index.php?route=api&action=NOM_ACTION`.

### Produits / Catalogue (8 actions)

| Méthode | Action | Description |
|---------|--------|-------------|
| `GET` | `getProducts` | Liste toutes les offres actives |
| `GET` | `getProduct` | Détails d'une offre par ID |
| `POST` | `createProduct` | Créer une offre (admin) |
| `POST` | `updateProduct` | Modifier une offre (admin) |
| `POST` | `toggleProduct` | Activer / désactiver (admin) |
| `POST` | `updateStock` | Modifier le stock (admin) |
| `POST` | `deleteProduct` | Supprimer une offre (admin) |
| `POST` | `uploadImage` | Upload d'image (admin) |

### Panier (5 actions)

| Méthode | Action | Description |
|---------|--------|-------------|
| `GET` | `getCart` | Récupérer le panier (session ou user) |
| `POST` | `addToCart` | Ajouter un produit |
| `POST` | `removeFromCart` | Retirer un produit |
| `POST` | `updateCartQty` | Modifier la quantité |
| `POST` | `clearCart` | Vider le panier |

### Favoris (2 actions)

| Méthode | Action | Description |
|---------|--------|-------------|
| `GET` | `getWishlist` | Liste des favoris avec détails produits (JOIN) |
| `POST` | `toggleWishlist` | Ajouter / retirer un favori (bascule) |

### Authentification (4 actions)

| Méthode | Action | Description |
|---------|--------|-------------|
| `POST` | `register` | Inscription (password_hash) |
| `POST` | `login` | Connexion (password_verify + migration panier/favoris) |
| `POST` | `logout` | Déconnexion |
| `GET` | `checkSession` | Vérifier session utilisateur |

### Administration (8 actions)

| Méthode | Action | Description |
|---------|--------|-------------|
| `POST` | `adminLogin` | Connexion administrateur |
| `POST` | `adminLogout` | Déconnexion administrateur |
| `GET` | `checkAdmin` | Vérifier statut admin |
| `GET` | `getMembers` | Liste des membres |
| `POST` | `toggleMember` | Activer / désactiver un membre |
| `POST` | `updateMember` | Modifier un membre |
| `POST` | `deleteMember` | Supprimer un membre |
| `GET` | `getAdminStats` | KPI du tableau de bord |

### Commandes & Divers (7 actions)

| Méthode | Action | Description |
|---------|--------|-------------|
| `POST` | `checkout` | Finaliser commande (order + order_items + points fidélité) |
| `GET` | `getOrders` | Commandes récentes (admin) |
| `POST` | `subscribe` | S'abonner à la newsletter |
| `POST` | `unsubscribe` | Se désabonner |
| `GET` | `getSubscribers` | Liste des abonnés (admin) |
| `POST` | `setCurrency` | Changer la devise (EUR / USD / CHF) |
| `GET` | `getCurrency` | Récupérer la devise actuelle |

---

## 🖥️ Fonctionnalités Front-Office

- **Hero immersif** — titre animé, statistiques, logo avec anneaux rotatifs et particules CSS, CTA
- **Navigation fixe** — logo, liens, sélecteur devises (€/$/ CHF), menu utilisateur, recherche, badge favoris, badge panier, horloge temps réel
- **Ruban défilant** — bandeau marquee CSS infini
- **Recherche & filtres** — recherche temps réel, filtres catégorie, tri, slider de prix
- **Catalogue** — grille responsive (4/3/2/1 colonnes), cartes avec badge, favori, spécifications, prix converti, ajout panier
- **Favoris** — section toggle, cartes identiques au catalogue, données en BDD
- **Modale produit** — détails complets, sélecteur quantité, stock, ajout panier/favoris
- **Section « À la une »** — offres marquées `featured = true`
- **Club fidélité** — 4 niveaux (Bronze/Silver/Gold/Platinum), barre de progression, avantages
- **Newsletter** — formulaire, inscription BDD, compteur, désabonnement
- **Panier Offcanvas** — panneau latéral, gestion quantités, sous-total, checkout
- **Checkout** — modale formulaire, récapitulatif, création commande BDD, attribution points
- **Toasts** — notifications éphémères animées
- **Animations** — fade-in au scroll via IntersectionObserver
- **Pied de page** — 5 colonnes, réseaux sociaux, icônes de paiement

---

## 🛡️ Fonctionnalités Back-Office (Administrateur)

- **Accès sécurisé** — modale connexion admin, session séparée
- **KPI en temps réel** — membres, commandes, CA, points, abonnés
- **Niveaux de fidélité** — répartition des membres par niveau
- **Gestion des membres** — tableau CRUD, recherche, modification, activation/désactivation, suppression avec confirmation
- **Gestion du catalogue** — tableau CRUD, création avec upload image, modification, activation, gestion stock, suppression
- **Commandes récentes** — historique toutes sessions

---

## 🏆 Programme de fidélité

| Niveau | Points | Remise | Avantages clés |
|--------|--------|--------|----------------|
| **Bronze** | 0 – 499 | 0% | Conciergerie, 1 surclassement, early check-in |
| **Silver** | 500 – 1 999 | 5% | Transfert aéroport offert, 1 nuit supplémentaire/an |
| **Gold** | 2 000 – 4 999 | 10% | Ventes privées, surclassement suite/an |
| **Platinum** | 5 000+ | 15% | Spa/excursion offerte, lounges VIP illimité |

**Calcul :** 1 point par tranche de 10 € dépensés (arrondi à l'inférieur).

---

## 🎨 Charte graphique

| Élément | Valeur |
|---------|--------|
| **Fond principal** | `#0a0c10` (deep black) |
| **Accent principal** | `#c8a55a` (gold) |
| **Texte principal** | `#f0ebe0` (ivory) |
| **Texte secondaire** | `#9ca3af` (silver) |
| **Titres** | Playfair Display (serif) |
| **Sous-titres** | Cormorant Garamond (serif italic) |
| **Corps / UI** | DM Sans (sans-serif) |
| **Icônes** | Bootstrap Icons (CDN) |
| **Framework CSS** | Bootstrap 5.3.0 (CDN) |
| **Identité** | Luxe, sobriété, raffinement, sur-mesure |

---

## 🔒 Exigences de sécurité

- ✅ PDO avec **requêtes préparées** exclusivement — zéro concaténation SQL
- ✅ Mots de passe hachés avec `password_hash(PASSWORD_DEFAULT)` et vérifiés avec `password_verify()`
- ✅ Nettoyage des sorties avec `htmlspecialchars()`
- ✅ Régénération de session à la connexion (`session_regenerate_id()`)
- ✅ Validation et cast des entrées côté serveur (`intval`, `floatval`, `trim`)
- ✅ Validation des uploads (type MIME, taille, extension)
- ✅ Session admin séparée
- ✅ Clés étrangères avec `ON DELETE CASCADE / SET NULL`

---

## ♿ Accessibilité & SEO

- HTML5 sémantique : `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Attributs ARIA : `role`, `aria-label`, `aria-labelledby`, `aria-live`, `aria-modal`, `aria-pressed`
- Attribut `alt` descriptif sur toutes les images
- Navigation clavier fonctionnelle
- Attribut `lang="fr"` sur `<html>`
- Meta viewport responsive
- **Objectif : score Lighthouse ≥ 90** en Accessibilité, Performance et SEO

---

## 🚫 Contraintes & interdictions

### ✅ Obligatoire

- Architecture MVC stricte (séparation Model / View / Controller)
- PHP 8 avec PDO et requêtes préparées sécurisées
- MySQL InnoDB avec clés étrangères et contraintes d'intégrité
- Communication front/back exclusivement en JSON via `fetch()`
- Bootstrap 5.3.0 (CDN) pour le responsive
- Code commenté en français, adapté aux débutants
- Compatible XAMPP (port configurable)
- Chemins dynamiques (fonctionne quel que soit le dossier racine)
- Fichier `test.php` vérifiant la connexion et les tables

### ❌ Interdit

- localStorage, sessionStorage ou IndexedDB
- Framework PHP (Laravel, Symfony…)
- Framework JS (React, Vue, Angular…)
- Copier/coller depuis une source externe
- Simplifier ou supprimer des fonctionnalités
- Modifier le design (couleurs, polices, mise en page)
- Stocker des mots de passe en clair
- Requêtes SQL non préparées

---

## ⚙️ Installation (XAMPP)

1. **Extraire** le dossier dans `C:\xampp\htdocs\evasion-prestige-mvc\`
2. **Importer** le fichier `config/evasion_prestige.sql` dans phpMyAdmin
3. **Configurer** la connexion dans `config/database.php` (hôte, port, base, utilisateur, mot de passe)
4. **Tester** : `http://localhost:90/evasion-prestige-mvc/test.php`
5. **Lancer** : `http://localhost:90/evasion-prestige-mvc/`

### Identifiants de test

| Rôle | E-mail | Mot de passe |
|------|--------|--------------|
| **Administrateur** | `admin@evasion-prestige.fr` | `EvasionAdmin2025!` |
| Client 1 | `ljc832016@gmail.com` | `Pythonman83@+` |
| Client 2 | `raphael2026@gmail.com` | `RaphaelRichelieu2026!` |
| Client 3 | `marie2126@gmail.com` | `MarieTrinti2026!` |

---

## 📦 Livrables attendus

1. **Dossier projet complet** — fichiers sources organisés selon l'arborescence MVC
2. **Script SQL** — `evasion_prestige.sql` (création base, 8 tables, 14 offres)
3. **Fichier test.php** — vérification PDO, tables, données, création utilisateurs de test
4. **Documentation technique** — commentaires dans chaque fichier (rôle, fonctions, requêtes SQL)
5. **Identifiants de test** — 3 comptes clients + 1 compte admin fonctionnels
6. **Application fonctionnelle** — opérationnelle dès extraction du ZIP et import SQL

---

## 📊 Récapitulatif technique

| Métrique | Valeur |
|----------|--------|
| Tables MySQL | **8** |
| Actions API | **34** |
| Modèles PHP | **6** |
| Offres de voyage | **14** |
| Niveaux fidélité | **4** |
| Devises supportées | **3** (EUR, USD, CHF) |
| Modales Bootstrap | **7** |
| Sections de page | **10+** |

---

## 📄 Documentation associée

Le cahier des charges complet est disponible en version **page web interactive premium** :

👉 **`cahier-des-charges.html`** — document HTML autonome avec navigation latérale, 17 sections détaillées, schémas d'architecture, tables de base de données, liste complète des endpoints API et charte graphique.

---

<p align="center">
  <strong>MODE 83</strong> — Centre de formation digitale · Draguignan<br>
  Formation DWWM — Titre Professionnel Niveau 5<br>
  Année 2025 – 2026<br><br>
  <em>Formateur : Jean-Claude Lugo</em>
</p>
