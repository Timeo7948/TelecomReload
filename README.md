# TelecomReload
Version  26.4 
⛔ Si il  des bugs merci de me contacter moi !

Mon support
https://discord.gg/fmKXUsK7yH




Fonctionnalités
Envoyer des messages
Le système fonctionne comme la commande /msg, mais en beaucoup plus avancé.

Mes encore mieux il y a une interface de téléphone avec /phone et plus tard avec un objet ! 


Les joueurs pourront uniquement envoyer des messages s'ils ont du réseau. Même avec du réseau, l'envoi prendra un certain temps en fonction de la puissance du signal et du type d'antenne auquel ils sont connectés.
Passer des appels
Les joueurs peuvent passer des appels entre deux personnes ou même avec plusieurs joueurs.

Lorsqu'un joueur est en appel, tous les messages qu'il écrit dans le chat sont automatiquement envoyés aux participants de l'appel.

Les messages sont transmis instantanément, mais peuvent être déformés selon la qualité du réseau.

Si le plugin Simple Voice Chat est installé, les joueurs pourront également communiquer directement avec leur voix.
Créer des opérateurs téléphoniques
Les joueurs peuvent créer leur propre opérateur téléphonique et gagner de l'argent grâce à celui-ci.

Cette fonctionnalité est particulièrement intéressante pour les serveurs disposant d'une économie, car les joueurs peuvent générer des revenus grâce à leurs opérateurs.
Installer des antennes
Pour faire fonctionner un opérateur téléphonique, les joueurs doivent placer des antennes dans les zones où ils souhaitent fournir du réseau.

Ils devront parfois réfléchir stratégiquement à leur emplacement, car le terrain et les bâtiments peuvent bloquer le signal.

La configuration du plugin permet également de définir quels blocs peuvent être utilisés comme antennes.
# Wiki TelcomReload (anciennement NeoTelecom)

> Plugin : **TelcomReload** · Auteur : **Timeo7912** · Version : `0.5.1-26.4`
>
> Ce wiki couvre uniquement les fonctionnalités ajoutées/intégrées au plugin : l'interface téléphone (GUI), la banque, l'enderchest à distance et la boutique. Les fonctionnalités déjà existantes du plugin de base (forfaits, appels, SMS, tours relais...) sont mentionnées pour le contexte mais ne sont pas détaillées en profondeur ici.

## Sommaire

1. [Le téléphone (`/phone`)](#1-le-téléphone-phone)
2. [Système réseau / signal](#2-système-réseau--signal)
3. [Banque](#3-banque)
4. [Enderchest à distance](#4-enderchest-à-distance)
5. [Boutique (`/shop`)](#5-boutique-shop)
6. [Articles ZMenu dans la boutique](#6-articles-zmenu-dans-la-boutique)
7. [Commandes](#7-commandes)
8. [Permissions](#8-permissions)
9. [Dépendances](#9-dépendances)

---

## 1. Le téléphone (`/phone`)

Commande `/phone` : ouvre une interface en inventaire (GUI) simulant un téléphone.

### Écran d'accueil

Si le joueur **n'a pas de forfait** (aucun opérateur/carrier associé à son compte), l'écran d'accueil n'affiche **qu'un seul bouton** :

- **Acheter un forfait** (Émeraude) → ouvre la liste des opérateurs disponibles. Tant qu'aucun forfait n'est pris, aucune autre fonctionnalité du téléphone n'est accessible.

Une fois un forfait actif, l'écran d'accueil affiche :

| Bouton | Icône | Action |
|---|---|---|
| Signal | Longue-vue / Barrière | Affiche l'opérateur, l'itinérance éventuelle et la qualité du signal |
| État d'appel | Bloc de notes / Cloche | Affiche l'appel en cours ou entrant, permet de raccrocher/répondre |
| Appels | Perle d'ender | Liste des joueurs en ligne, pour appeler |
| Messages | Papier | Liste des conversations SMS |
| Banque | Lingot d'or | Solde et virements |
| Enderchest | Coffre de l'ender | Accès à distance à l'enderchest du joueur |
| Boutique | Émeraude | Articles en vente, par catégories |
| Réglages | Boussole | Forfait, sonnerie, bandes de fréquence |

### Blocage sans réseau

Si le joueur a un forfait mais **aucun signal réseau** (0 barre), les boutons **Appels, Messages, Banque et Boutique** sont grisés (icône Barrière, "Indisponible sans réseau") et ne répondent plus au clic.

Seuls restent accessibles dans ce cas :
- **Enderchest**
- **Réglages**

---

## 2. Système réseau / signal

Chaque action sensible au réseau (banque, enderchest, boutique) affiche un **écran de connexion** avant d'arriver à destination : une barre de progression en 9 étapes qui se remplit plus ou moins vite selon la qualité du signal du joueur (`Signal#getSpeed()`).

- Meilleur signal (ex: 5G) → connexion quasi instantanée.
- Mauvais signal → connexion plus longue.
- Aucun signal → la connexion se fait quand même, mais avec le délai le plus long (cas de secours), **sauf pour la Boutique et la Banque qui restent totalement bloquées sans signal** (voir section 1).

---

## 3. Banque

Accessible depuis **Téléphone → Banque**.

- Consultation du solde (économie Vault).
- Virement vers un autre joueur, via une liste de contacts ou un **pavé numérique** (`BankNumpadGUI`) pour saisir un montant précis.
- Chaque virement passe par un écran de chargement réseau (`BankLoadingGUI`) avant confirmation :
  - Vérifie le solde du joueur au moment de la validation (pas seulement à l'ouverture de l'écran).
  - En cas d'échec du dépôt chez le destinataire, le joueur est automatiquement remboursé.
  - Un message est envoyé aux deux joueurs (expéditeur et destinataire, si en ligne) une fois le virement effectué.

---

## 4. Enderchest à distance

Accessible depuis **Téléphone → Enderchest**, **même sans forfait actif n'affecte pas cet accès** (c'est volontairement l'un des deux boutons toujours disponibles, voir section 1).

- Écran de chargement (`EnderChestLoadingGUI`) avec la même logique de vitesse liée au signal que la banque.
- Une fois la connexion "établie", l'enderchest réel du joueur s'ouvre (`player.getEnderChest()`) — c'est le vrai coffre de l'ender du joueur, pas une copie : tout ce qui y est déposé/retiré est synchronisé avec le coffre physique.

---

## 5. Boutique (`/shop`)

Système de boutique en jeu avec catégories et articles, gérable entièrement par les administrateurs sans redémarrage du serveur. Accessible soit via le téléphone (**Téléphone → Boutique**), soit directement via la commande `/shop`.

### Accès joueur

- `/shop` ou bouton **Boutique** dans le téléphone.
- Liste paginée des **catégories**, puis des **articles** de la catégorie choisie.
- Clic sur un article → écran de **confirmation d'achat** (prix affiché, boutons Confirmer/Annuler).
- À la confirmation :
  - Vérifie le solde du joueur (économie Vault).
  - Vérifie la place disponible dans l'inventaire avant de débiter (annule si l'inventaire est plein).
  - Débite le joueur et donne l'article.

### Accès administrateur

Nécessite la permission `neotelecom.shop.admin` (OP par défaut).

| Commande | Description |
|---|---|
| `/shop admin` | Interface d'administration en jeu : parcourir les catégories/articles, suppression en un clic, bouton dédié pour supprimer une catégorie entière. |
| `/shop addcategory <nom> <materiau>` | Crée une catégorie, avec `<materiau>` comme icône. |
| `/shop removecategory <nom>` | Supprime une catégorie et tous ses articles. |
| `/shop additem <categorie> <prix> [nom affiché...]` | Ajoute en vente l'objet tenu en main (matériau et quantité repris de l'objet tenu). Sans nom, le nom du matériau est utilisé. |
| `/shop additemzmenu <categorie> <prix> <id-zmenu> <materiau-affichage> [nom affiché...]` | Voir [section 6](#6-articles-zmenu-dans-la-boutique). |
| `/shop removeitem <categorie> <nom>` | Supprime un article d'une catégorie par son nom affiché. |

### Stockage

Les catégories et articles sont enregistrés dans un fichier `shop.json` (format JSON, dans le dossier de données du plugin) : **persistant entre les redémarrages du serveur**, pas besoin de recréer la boutique à chaque reload/restart.

---

## 6. Articles ZMenu dans la boutique

**Problème résolu** : certains objets (notamment les "téléphones" donnés via `/zm giveitem <id>`) sont entièrement gérés en interne par le plugin tiers **ZMenu** (identité de l'objet, comportement au clic, etc.). La boutique classique (`/shop additem`) ne peut reconstruire qu'un item basique (matériau + nom + lore) et ne peut donc pas reproduire ces objets : acheté via `/shop additem`, un tel objet perdrait son fonctionnement.

**Solution** : la commande dédiée `/shop additemzmenu` crée un article qui, au lieu de donner un objet construit par NeoTelecom, exécute directement la commande ZMenu d'origine **en tant que le joueur** au moment de l'achat :

```
/shop additemzmenu <categorie> <prix> <id-zmenu> <materiau-affichage> [nom affiché...]
```

- `<id-zmenu>` : l'identifiant utilisé par ZMenu (ce qui suit `/zm giveitem` normalement).
- `<materiau-affichage>` : un matériau choisi librement, utilisé **uniquement** pour l'icône affichée dans le menu de la boutique (il n'y a pas d'objet physique à tenir en main pour ce type d'article, donc le matériau doit être précisé explicitement).

### Exemple : vendre les téléphones existants

```
/shop addcategory DarkMobile SPYGLASS
/shop additemzmenu DarkMobile 500 resine-phone PLAYER_HEAD Téléphone Résine
/shop additemzmenu DarkMobile 500 nether-brick-phone NETHER_BRICK Téléphone Brique du Nether
/shop additemzmenu DarkMobile 500 brique-phone BRICK Téléphone Brique
/shop additemzmenu DarkMobile 800 longue-vue-phone SPYGLASS Samsung S25 Ultra
```

> ⚠️ Si un article de ce type a été créé par erreur avec `/shop additem` (au lieu de `/shop additemzmenu`), il faut le supprimer (`/shop removeitem`) et le recréer avec `/shop additemzmenu` — l'ancien restera "mort" (objet non fonctionnel) sinon.

---

## 7. Commandes

| Commande | Description | Permission |
|---|---|---|
| `/phone` | Ouvre le téléphone (menu principal). | `neotelecom.phone` |
| `/carrier` | Commandes liées aux opérateurs (créer, supprimer, définir...). | `neotelecom.carrier` |
| `/tower` | Commandes liées aux antennes-relais. | `neotelecom.tower` |
| `/shop` | Ouvre/gère la boutique (voir [section 5](#5-boutique-shop)). | `neotelecom.shop`, `neotelecom.shop.admin` pour la gestion |
| `/neotelecom` | Commande d'info et d'administration générale du plugin. | `neotelecom.admin` |

---

## 8. Permissions

```yaml
neotelecom.admin (op)
 ├─ neotelecom.use (true)
 │   ├─ neotelecom.phone (false)
 │   │   ├─ neotelecom.phone.manage_carrier
 │   │   ├─ neotelecom.phone.message
 │   │   ├─ neotelecom.phone.call
 │   │   ├─ neotelecom.phone.info
 │   │   └─ neotelecom.phone.set
 │   ├─ neotelecom.carrier (false)
 │   │   ├─ neotelecom.carrier.create
 │   │   ├─ neotelecom.carrier.remove
 │   │   ├─ neotelecom.carrier.set
 │   │   ├─ neotelecom.carrier.peer
 │   │   ├─ neotelecom.carrier.info
 │   │   └─ neotelecom.carrier.list
 │   ├─ neotelecom.tower (false)
 │   │   ├─ neotelecom.tower.create
 │   │   ├─ neotelecom.tower.info
 │   │   └─ neotelecom.tower.list
 │   └─ neotelecom.shop (true)
 │       └─ neotelecom.shop.admin (op)
 ├─ neotelecom.reload (false)
 └─ neotelecom.bypassprotection (false)
```

**Résumé pratique** :
- Un joueur normal (`neotelecom.use` = true par défaut) peut utiliser le téléphone, la banque, l'enderchest et **acheter** dans la boutique.
- Seul un OP (ou un joueur avec `neotelecom.shop.admin`) peut gérer la boutique (`/shop admin`, `addcategory`, `additem`, `additemzmenu`, `removeitem`, etc.).

---

## 9. Dépendances

| Plugin | Type | Usage |
|---|---|---|
| **Vault** | Obligatoire (`depend`) | Économie (solde, virements, achats boutique). |
| **WorldGuard** | Optionnel | Protection de zones. |
| **PlaceholderAPI** | Optionnel | Placeholders. |
| **voicechat** | Optionnel | Indicateur de voix en appel dans le GUI. |
| **squaremap** / **BlueMap** | Optionnel | Intégration carte. |
| **ZMenu** | Non déclaré dans `plugin.yml` (couplage applicatif, pas de dépendance technique) | Objets "téléphone" donnés via `/zm giveitem <id>`, intégrés à la boutique via `/shop additemzmenu` (voir [section 6](#6-articles-zmenu-dans-la-boutique)). |

