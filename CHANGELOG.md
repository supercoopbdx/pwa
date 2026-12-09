# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.0.0/),
et ce projet adhère au [Versioning Sémantique](https://semver.org/lang/fr/).

---

## [0.7.10] - 2026-12-09

### Modifications
- Réception : ordre des produits d'une commande : à valider en haut, puis anomalies, puis produits valides (alphabétique dans chaque groupe)

## [0.7.9] - 2026-12-09

### Modifications
- Réception : sur une commande, les produits sont triés : anomalies en haut, puis produits à scanner, puis produits valides ; ordre alphabétique dans chaque groupe

## [0.7.8] - 2026-11-17

### Ajouts
- Connexion : le bouton affiche « Connexion… » pendant l'accès au portail, et un message « Connexion impossible : vérifiez le réseau et réessayez » s'il est injoignable (avant : aucun retour, on croyait le bouton cassé)
- Ouverture d'une page protégée sans session avec le portail injoignable : retour à l'accueil avec ce message au lieu d'une page blanche

## [0.7.7] - 2026-11-17

### Corrections
- Connexion : un retour de connexion invalide (app installée rouverte sur `/login_callback` avec un code déjà utilisé) renvoie sur l'accueil au lieu d'afficher une page blanche à chaque ouverture

## [0.7.6] - 2026-11-17

### Corrections
- Bandeau d'installation : l'événement d'installation de Chrome est capté dès le démarrage de l'app ; avant, il était perdu s'il arrivait avant l'affichage du bandeau (ex. pendant le retour de connexion), et ni le bandeau ni la proposition de Chrome ne s'affichaient

---

## [0.7.5] - 2026-11-17

### Modifications
- Scan iPhone : hors iPhone Pro (caméra triple), choix par défaut de la « Caméra arrière » simple au lieu de la « Double caméra grand angle », moins bonne à l'essai sur iPhone 14

---

## [0.7.4] - 2026-11-17

### Corrections
- Scan sur iPhone (ZXing) : la caméra était ouverte deux fois et ZXing décodait son propre flux en basse résolution, sans les réglages de mise au point ni la torche. Il décode désormais le flux configuré, en 1920×1080, avec une tentative toutes les 150 ms

### Ajouts
- Scan : choix automatique de l'objectif (caméra virtuelle triple / double grand-angle sur iPhone, qui bascule sur la macro de près ; `camera2 0` sur Android), menu pour changer d'objectif et réglage du zoom, mémorisés sur l'appareil
- Debug : test comparatif ancienne / nouvelle méthode de scan (caméra utilisée, résolution, nombre de flux, délai de lecture)

---

## [0.7.3] - 2026-05-28

### Corrections
- Réception : les boutons d'action de chaque ligne de produit n'étaient plus visibles sur mobile (coupés à droite)

---

## [0.7.2] - 2026-05-27

### Ajouts
- Réception : affichage des quantités commandées et reçues par ligne de produit, avec fond coloré selon l'état (vert = OK, orange = anomalie)
- Réception : format quantité commandée "X colis (Y u) soit Z unités" — abréviations d'unités (unité → u)

### Corrections
- Réception : les quantités envoyées au backend sont désormais en UOM (et non en colis) — cohérence avec le traitement backend et l'email CSV
- Réception : formulaire pré-rempli avec la quantité totale attendue en UOM, label explicite avec l'unité

---

## [0.7.1] - 2026-05-20

### Modifications
- Réception : les commandes finalisées (stock-in Odoo effectué) disparaissent de la liste — cohérence avec l'interface admin
- Réception : les commandes soumises mais non encore finalisées affichent une icône horloge jaune (au lieu de la coche verte qui ne distinguait pas les deux états)

---

## [0.5.9] - 2026-05-07

### Corrections
- Réception : la liste des produits sans code-barres utilisait la Map (indexée par barcode) au lieu de `allProducts` — les produits sans barcode étaient invisibles

---

## [0.5.8] - 2026-05-07

### Ajouts
- Réception : support des barcodes alternatifs (`product.multi.barcode`) — scanner un barcode secondaire identifie correctement le produit dans le bon de commande
- Réception : liste complète des produits sans code-barres affichée d'un coup (plus de troncature due à la collision de clés)
- Bannière d'installation PWA : invite à ajouter l'app à l'écran d'accueil (Chrome Android avec prompt natif, iOS avec instructions partage, Firefox avec message d'ouverture dans Chrome)

### Corrections
- Réception : `parcels` et `packSize` désormais issus des champs de la ligne de commande Odoo (`product_qty_package` / `package_qty`) et non plus du champ produit — les quantités affichées sont maintenant correctes

---

## [0.5.7] - 2026-05-01

### Ajouts
- Page scan produit : affichage du prix et de la quantité en stock

### Corrections
- Prise de zone : la zone n'est plus sauvegardée localement avant confirmation serveur — toute erreur réseau ou serveur affiche un message et annule la sélection

---

## [0.5.6] - 2026-04-16

### Ajouts
- Scanner Android : normalisation EAN-13 — codes à 12 chiffres (UPC-A) préfixés automatiquement d'un zéro
- Page debug : section "Zones comptées" avec liste triée et bouton de réinitialisation
- Prévention double soumission : overlay spinner bloquant pendant l'envoi de la zone

### Modifications
- Quantité : placeholder `0`, message d'erreur distinct si champ vide, dismiss clavier mobile via focus sur le bouton de validation
- UOM : labels et mode décimal injectés par le backend — suppression des constantes locales `UOM_KG` / `UOM_LITRE`
- Zones comptées : marquage uniquement après soumission serveur réussie (et non au démarrage du comptage)

---

## [0.5.3] - 2026-04-15

### Corrections
- Inventaire : gestion des codes-barres secondaires dans le formulaire
- `can_compare` : correction de l'affichage du statut de zone
- Mise en page du footer des pages inventaire

---

## [0.5.2] - 2026-04-14

### Ajouts
- Inventaire : réinitialisation de la liste au démarrage (reprise possible si l'app a été quittée)
- Unités de mesure : affichage kg/L/unité selon l'UOM Odoo

---

## [0.5.0] - 2026-04-12

### Ajouts
- Inventaire : sélection de zone via liste déroulante depuis l'API backend
- Inventaire : gestion des sessions de comptage par zone (premier/deuxième passage)
- Documentation utilisateur : guides inventaire et réception avec captures d'écran
- Cible `make doc` pour générer les PDFs de documentation

---

## [0.4.4] - 2026-04-10

### Ajouts
- Page d'accueil authentifiée (`/accueil`) affichée après connexion, avec message de bienvenue personnalisé
- Page Debug (`/debug`) accessible depuis le menu : version de l'appli, support `BarcodeDetector` natif et formats disponibles, user-agent
- Scanner : bouton torch (flash) dans l'overlay caméra, affiché uniquement si le device le supporte
- Scanner : activation automatique de l'autofocus continu et de l'ajustement automatique de l'exposition
- Scanner : résolution caméra portée à 1280×720

### Documentation
- `doc_barcode_detection.md` : tableau de support `BarcodeDetector` par OS/navigateur, procédure d'activation sur Safari iOS, cas particulier Chrome iOS
- Script `md_to_pdf.py` et cible `make doc-pdf` pour générer un PDF depuis le markdown

---

## [0.4.3] - 2026-04-09

### Ajouts
- Page d'accueil repensée : bouton de connexion centré, sans menu hamburger (affiché uniquement après connexion)
- Déconnexion déplacée exclusivement dans le menu hamburger (avec nom d'utilisateur)
- Page de scan produit (`/scan`) accessible depuis le menu (dernière entrée)
- Scanner : détection native `BarcodeDetector` (Chrome/Chromium) avec fallback automatique sur ZXing JS
- Scanner : overlay de debug affichant le décodeur actif (natif vs JS), le nombre de scans et le dernier code-barres détecté
- HTTPS en développement local via `@vitejs/plugin-basic-ssl` pour permettre l'accès caméra sur le réseau local
- Proxy Vite complet pour les endpoints OIDC et backend (tests sur téléphone sans mixed-content)
- Inventaire : affichage du numéro de soumission et message quand deux inventaires sont disponibles pour comparaison

### Modifications
- `vite.config.js` : activation HTTPS, `host: true` pour l'exposition réseau, proxy avec clés de chemin simples

---

## [0.4.2] - 2026-03-25

### Corrigé
- Réception : suppression du prefetch d'images sur la page liste des commandes (gel de l'application au chargement)
- Réception : correction des champs `parcels` et `packSize` envoyés au backend (quantités toujours à 1 dans le CSV)

---

## [0.4.1] - 2026-03-22

### Corrigé
- Remplacement des textes lorem ipsum par des descriptions fonctionnelles
- Remplacement de "joker" par "coordo" dans le message d'alerte réception
- Externalisation des textes hardcodés de la page produits réception vers `fr.json`
- Mise à jour axios 1.12 → 1.13.6 (CVE prototype pollution)
- Mise à jour vite-plugin-pwa 0.21 → 1.2.0 et @vite-pwa/assets-generator 0.2 → 1.0.2
- Override serialize-javascript → 7.0.4 (CVE RCE via workbox-build)

---

## [0.4.0] - 2026-03-20

### Ajouté
- Réception : affichage de l'unité réelle des produits (unités/kg/litre)
- Scan : mutualisation de l'écran de scan en composant partagé

### Corrigé
- Réception : affichage du colisage dans le formulaire d'erreur

### Refactorisé
- Renommage complet : `inbound` → `reception` dans tout le code
- Renommage complet : `order/orders` → `commande/commandes`
- Renommage complet : `stock` → `inventaire`

---

## [0.3.8] - 2026-03-14

### Corrigé
- Prefetch des images utilise désormais axios avec le cache partagé
- Récupération des images via axios pour inclure le Bearer token (correction erreur 401)
- Affichage du placeholder quand une image ne charge pas (gestionnaire `@error`)

---

## [0.3.7] - 2026-03-14

### Corrigé
- Stock : utilise `image_url` fournie par le backend pour les images produit
- Inbound : utilise `image_url` directement (alignement avec le backend)
- Inbound : mapping `image_url` → `image` dans la réponse backend
- Scanner : import de `NotFoundException` depuis `@zxing/library`
- Inbound : préfixe les URLs d'images avec le `baseURL` du backend
- Scanner : remplacement de `BarcodeDetector` + polyfill par **ZXing** (meilleure compatibilité)
- Stock : correction de l'état de chargement dans `StockFormPage`
- Router : ajout de `requiresAuth` sur la route `stock-scan`
- Types : ajout du champ `is_already_processed` dans `MappedInboundOrder`
- Remplacement des `alert()` bloquants par des toasts non-bloquants ; suppression des fichiers JS legacy
- Correction du doublon `tailwindcss()` dans `vite.config.js`
- Correction du nom de la variable `VITE_BACKEND_BASEURL` dans `.env.example`

---

## [0.3.6] - 2026-03-14

### Ajouté
- Affichage du numéro de version en bas de chaque page
- Inbound : prefetch des images pour les commandes visibles + alerte produits sans code barre
- Inbound : lazy loading avec placeholder sur les images produit

---

## [0.3.5] - 2026-03-14

### Ajouté
- Bouton de chargement lors de l'envoi d'une commande
- Visualisation des commandes déjà traitées (affichées en gris avec une icône "check") avec possibilité de les retraiter
- Renommage de l'application en **Supercoop App** / **SuperApp** sur les raccourcis

### Sécurité
- Suppression du `.npmrc` exposé dans le dépôt
- Remplacement de `npm install` par `npm ci` dans la CI (installation propre)
- Désactivation de l'exécution automatique des scripts npm lors de l'installation de paquets

### CI/CD
- Correction des variables d'environnement de déploiement (vars vs secrets)
- Correction du déclencheur : passage de `push` à `release` pour le déploiement

---

## [0.3.x] - Historique antérieur

### Ajouté
- Authentification avec axios et intercepteur pour l'ajout du `access_token`
- Scanner de code barre personnalisé (BarcodeDetection API + polyfills, puis migré vers ZXing)
- Module réception : liste des commandes, détail produit, page de scan, formulaire d'erreur produit
- Module stock : liste en vue mobile, formulaire de correction, page par zone
- Menu de navigation, page 404
- Internationalisation (i18n) et routing
- Mise en place du projet PWA avec Vite + Vue + Tailwind CSS
- Déploiement via GitHub Actions
