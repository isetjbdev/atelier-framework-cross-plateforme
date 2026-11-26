# Chapitre 3 : Gestion des données et de l'état

> *Dernière mise à jour : novembre 2026.*

Une application mobile est avant tout une machine à manipuler des données : celles saisies par l'utilisateur, celles reçues d'un serveur, celles conservées entre deux sessions. La qualité de l'architecture de données détermine la fiabilité, la fluidité et la maintenabilité de l'ensemble.

## 1. Comprendre la notion d'état

L'**état** est l'ensemble des données dont dépend ce que l'utilisateur voit à un instant donné : texte saisi, liste affichée, utilisateur connecté, onglet sélectionné, statut d'un chargement.

Principe fondateur des interfaces modernes : **l'interface est une fonction de l'état** (`UI = f(état)`). On ne manipule plus les éléments visuels un par un ; on modifie l'état, et l'interface se met à jour automatiquement. Ce modèle déclaratif est celui de React Native, Flutter, SwiftUI et Jetpack Compose.

### 1.1 Les différents types d'état

| Type | Portée | Exemple | Durée de vie |
|---|---|---|---|
| **État local (composant)** | Un seul écran/composant | Texte d'un champ, case cochée | Tant que le composant existe |
| **État partagé** | Plusieurs composants proches | Filtre appliqué à une liste et à son compteur | Tant que le parent existe |
| **État global** | Toute l'application | Utilisateur connecté, panier, thème | Session de l'application |
| **État serveur** | Données distantes mises en cache | Liste de commandes, profil | Jusqu'à invalidation |
| **État persistant** | Conservé sur disque | Préférences, brouillons, jetons | Entre les lancements |
| **État de navigation** | Position dans l'application | Pile d'écrans, onglet actif | Session |

Une erreur fréquente consiste à tout mettre dans l'état global. Règle utile : **garder l'état aussi local que possible**, et ne le remonter que lorsque plusieurs parties de l'interface en ont réellement besoin.

### 1.2 Le flux de données unidirectionnel

Dans une architecture saine, les données descendent (du parent vers les enfants) et les événements remontent (de l'enfant vers le parent). Cela rend le comportement **prévisible** et le débogage plus simple : pour comprendre pourquoi un écran affiche une valeur, on remonte la chaîne jusqu'à la source unique.

Schéma typique de gestion d'état global (inspiré de Redux) :

1. L'interface émet une **action** (« ajouter au panier »).
2. Un **réducteur** calcule le nouvel état à partir de l'ancien et de l'action, sans effet de bord.
3. Le **magasin** (*store*) notifie les composants abonnés.
4. L'interface se redessine.

### 1.3 Immuabilité

On ne modifie jamais l'état en place : on en produit une **nouvelle copie**. Cela permet aux frameworks de détecter les changements efficacement (comparaison de références) et évite des bugs subtils où deux parties du code modifient le même objet sans le savoir.

## 2. Architectures courantes

Séparer les responsabilités évite les écrans de 2 000 lignes mêlant affichage, réseau et règles métier.

- **MVC** (Modèle-Vue-Contrôleur) : historique, mais le contrôleur tend à grossir.
- **MVVM** (Modèle-Vue-VueModèle) : très répandu sur mobile ; le *ViewModel* expose l'état à la vue et orchestre la logique.
- **Architectures par couches** (« Clean Architecture ») : présentation, domaine (règles métier), données (sources locales et distantes). Chaque couche ne dépend que de celle du dessous, ce qui facilite les tests.
- **Pattern Repository** : une interface unique pour accéder à une donnée, qui cache l'origine réelle (cache, base locale, API). L'interface ne sait pas d'où vient la donnée.

> **Conseil :** inutile d'appliquer toute la théorie sur une petite application. L'important est de séparer **affichage**, **logique** et **accès aux données**, même de manière simple.

## 3. Stockage local

### 3.1 Les options disponibles

**Stockage clé/valeur**
- *UserDefaults* (iOS), *SharedPreferences* / *DataStore* (Android), *AsyncStorage* ou *MMKV* (React Native).
- Pour : préférences, indicateurs (« tutoriel vu »), petits jetons non sensibles.
- Limite : pas adapté aux volumes importants ni aux requêtes complexes.

**Base de données embarquée**
- *SQLite* (omniprésent), *Room* (Android), *Core Data* / *SwiftData* (iOS), *Realm*, *WatermelonDB*.
- Pour : données structurées, relations, requêtes, grands volumes, recherche locale.
- Penser aux **migrations de schéma** : lorsque la structure change dans une nouvelle version, les bases existantes sur les appareils doivent être migrées sans perte.

**Système de fichiers**
- Documents, images, caches, fichiers téléchargés.
- Distinguer les dossiers **persistants** (sauvegardés) des dossiers de **cache** (que le système peut purger).

**Stockage sécurisé**
- *Keychain* (iOS) et *Keystore* (Android) : chiffrés, protégés par le matériel, accessibles selon des conditions (déverrouillage, biométrie).
- Réservé aux **secrets** : jetons d'authentification, clés, identifiants.

### 3.2 Que stocker où ?

| Donnée | Emplacement recommandé |
|---|---|
| Jeton d'authentification, mot de passe | Stockage sécurisé (Keychain/Keystore) |
| Préférences utilisateur (thème, langue) | Clé/valeur |
| Entités métier (commandes, notes, messages) | Base de données locale |
| Photos, PDF, pièces jointes | Système de fichiers |
| Réponses API temporaires | Cache (mémoire ou disque, avec expiration) |

> **Règle d'or :** ne jamais stocker un secret dans le stockage clé/valeur ordinaire ni dans le code source. Un appareil peut être perdu, rooté ou jailbreaké, et un binaire se décompile.

### 3.3 Cycle de vie des données locales

- **Désinstallation** : la plupart des données locales disparaissent (sauf sauvegardes cloud). Sur iOS, le Keychain peut survivre à la désinstallation, un point à gérer.
- **Mise à jour** : les données persistent, d'où l'importance des migrations.
- **Déconnexion** : prévoir un nettoyage complet des données personnelles et des jetons.
- **Purge du cache par le système** : ne jamais supposer qu'un cache existe.

## 4. Mode hors ligne et synchronisation

Les réseaux mobiles sont instables : tunnels, zones blanches, wifi saturé, itinérance coûteuse. Une application robuste suppose que **le réseau est un luxe**, pas un acquis.

### 4.1 Niveaux de prise en charge

1. **Tolérance minimale** : afficher un message clair en cas d'échec, permettre de réessayer.
2. **Lecture hors ligne** : afficher les dernières données connues (cache), signaler qu'elles peuvent être périmées.
3. **Écriture hors ligne** : l'utilisateur crée ou modifie des données ; elles sont placées dans une **file d'attente** et envoyées au retour du réseau.
4. **Hors ligne d'abord (*offline-first*)** : la base locale est la source de vérité de l'interface ; la synchronisation avec le serveur se fait en tâche de fond.

### 4.2 Stratégies de cache

| Stratégie | Principe | Cas d'usage |
|---|---|---|
| **Cache d'abord** | Afficher le cache, ne contacter le réseau que si absent ou périmé | Données stables (catalogue, référentiels) |
| **Réseau d'abord** | Essayer le réseau, se rabattre sur le cache en cas d'échec | Données fraîches importantes |
| **Stale-while-revalidate** | Afficher immédiatement le cache, puis mettre à jour en tâche de fond | Listes, fils d'actualité : excellente expérience perçue |

Il faut aussi définir une **politique d'invalidation** : expiration par durée, invalidation après une modification, rafraîchissement manuel (tirer pour rafraîchir).

### 4.3 Synchronisation et conflits

Quand deux appareils (ou un appareil et le serveur) modifient la même donnée, un **conflit** survient. Stratégies :

- **Dernier écrit gagne** (*last-write-wins*) : simple, mais peut perdre des modifications.
- **Fusion par champ** : chaque champ est comparé séparément.
- **Versionnage / horodatage** et détection de conflit côté serveur, avec résolution par l'utilisateur dans les cas sensibles.
- **Structures de données conçues pour la fusion** (CRDT), pour les scénarios collaboratifs avancés.

Éléments pratiques à prévoir :

- **Identifiants générés côté client** (UUID) pour créer des objets hors ligne sans attendre le serveur.
- **Opérations idempotentes** : renvoyer deux fois la même requête ne doit pas créer de doublon.
- **Synchronisation incrémentale** (uniquement les changements depuis la dernière fois) plutôt que complète.
- **Indicateurs visibles** : « en attente d'envoi », « synchronisé », « erreur ».

## 5. Mises à jour de l'interface et performance

- **Ne recalculer que ce qui a changé** : une mauvaise structure d'état provoque des redessins inutiles de l'écran entier.
- **Données dérivées** : calculer à la volée (ou mémoïser) plutôt que dupliquer dans l'état, car dupliquer crée des incohérences.
- **Normalisation** : stocker les entités par identifiant plutôt qu'en listes imbriquées, pour qu'une modification ne nécessite qu'un seul endroit.
- **Pagination et chargement paresseux** : ne jamais charger 10 000 éléments en mémoire.
- **Travaux lourds** (parsing, tris massifs) hors du fil d'interface.

## 6. Résumé du chapitre

| À retenir | |
|---|---|
| Principe | L'interface est une fonction de l'état ; flux unidirectionnel et immuabilité |
| Portée | Garder l'état le plus local possible, global seulement si nécessaire |
| Architecture | Séparer affichage, logique et données (MVVM, Repository) |
| Stockage | Clé/valeur, base locale, fichiers, et stockage sécurisé pour les secrets |
| Hors ligne | Prévoir cache, file d'attente d'écritures, stratégie de synchronisation |
| Conflits | Choisir explicitement une stratégie, ne pas la subir |

## 7. Pour aller plus loin

- Implémenter une petite application de notes avec persistance locale et mode hors ligne.
- Comparer les stratégies de cache sur une liste distante : mesurer le ressenti utilisateur.
- Étudier les concepts d'*offline-first* et de *local-first* dans la littérature d'architecture mobile.

## 8. Dans React Native

Les hooks, l'état global (Context, Zustand, Redux Toolkit), TanStack Query, la persistance locale et le mode hors ligne sont mis en pratique dans la **partie 2, étape 4** (`partie2-04-etat-et-donnees.md`).
