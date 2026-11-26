# Chapitre 8 : Qualité, tests et livraison

> *Dernière mise à jour : novembre 2026.*

Livrer une application mobile diffère fondamentalement de déployer un site web : on ne contrôle ni la version que les utilisateurs exécutent, ni le délai de validation par les stores, et un défaut publié reste en circulation tant que les utilisateurs n'ont pas mis à jour. La qualité doit donc être **construite en amont**, vérifiée automatiquement et surveillée en production. Ce chapitre présente les principes ; l'outillage concret (EAS, Fastlane, GitHub Actions) est traité en partie 2, étapes 7 et 8.

## 1. Stratégie de tests

### 1.1 La pyramide des tests

| Niveau | Objet | Vitesse | Quantité recommandée |
|---|---|---|---|
| **Tests unitaires** | Fonctions et classes isolées (logique métier, formatage, règles) | Très rapide | Beaucoup |
| **Tests d'intégration / de composants** | Plusieurs éléments ensemble (écran + état + API simulée) | Rapide | Modérément |
| **Tests de bout en bout (E2E)** | Parcours utilisateur complet sur application réelle | Lent, plus fragile | Peu, ciblés sur les parcours critiques |

Plus on monte, plus les tests sont réalistes, mais lents, coûteux et instables. L'objectif est une base large de tests rapides et un petit nombre de tests de bout en bout sur les parcours vitaux (connexion, achat, création de contenu).

### 1.2 Que tester à chaque niveau ?

- **Unitaire** : la logique pure (calculs, validations, transformations, règles métier), isolée du réseau, du temps et du stockage par des **doublures** (*mocks*, *stubs*, *fakes*). Une architecture bien séparée (chapitre 3) rend ces tests simples ; une logique enfouie dans les écrans les rend pénibles.
- **Composants** : un écran affiche les bons éléments selon son état (chargement, vide, erreur, succès) et réagit aux interactions. Rechercher les éléments **par rôle ou libellé accessible** plutôt que par détails d'implémentation : les tests sont plus robustes et l'accessibilité s'améliore d'elle-même. Les tests par captures d'écran détectent les régressions visuelles, mais génèrent du bruit s'ils sont abusifs.
- **Bout en bout** : l'application est pilotée comme par un utilisateur (appuis, saisies, défilements). Pour la stabilité : jeux de données maîtrisés, environnement dédié ou serveur simulé, attentes explicites plutôt que pauses fixes. Un test **instable** (*flaky*) est un défaut à corriger, pas à ignorer, sous peine de perdre la confiance dans toute la suite.

La **couverture de code** se mesure avec discernement : un pourcentage élevé n'est pas un gage de qualité, mais une couverture très faible de la logique critique est un signal d'alerte.

### 1.3 Les tests que l'on oublie

- **Tests manuels exploratoires** : irremplaçables pour l'ergonomie et les cas imprévus.
- **Compatibilité** : versions de système, tailles d'écran, constructeurs ; les **fermes d'appareils** (Firebase Test Lab, BrowserStack, AWS Device Farm) élargissent le parc.
- **Conditions réelles** : réseau instable, mode avion, faible mémoire, interruptions (appel entrant), changement de langue, mode sombre, texte agrandi, orientation.
- **Migration** : mise à jour depuis une ancienne version avec des données existantes.
- **Notifications et liens profonds**, qui dépendent d'éléments extérieurs à l'application.
- **Performance, sécurité, accessibilité** (chapitres 6, 7 et 2).

### 1.4 Émulateurs et appareils réels

Les émulateurs et simulateurs sont rapides et gratuits : idéaux pour le développement quotidien et l'automatisation. Les **appareils réels** restent indispensables pour la performance, la caméra, le Bluetooth, la biométrie et les notifications push. Un parc de test représentatif comprend au minimum un modèle récent, un modèle ancien d'entrée de gamme et un petit écran.

## 2. Qualité du code

- **Analyse statique** : linters et vérificateurs de types détectent les erreurs avant l'exécution.
- **Formatage automatique** pour éviter les débats de style.
- **Revues de code** systématiques avant fusion, avec une liste de points d'attention.
- **Hooks de pré-commit** pour garantir un minimum de qualité avant même la revue.
- **Dette technique** traitée régulièrement plutôt que lorsqu'elle bloque.

## 3. Intégration et livraison continues (CI/CD)

À chaque modification, un pipeline automatisé installe les dépendances, **vérifie la qualité** (lint, types), **exécute les tests**, **construit** l'application et, selon la branche, la **distribue** aux testeurs ou aux stores. Bénéfices : retours rapides, builds reproductibles (fini le « ça marche sur ma machine »), publications moins stressantes, historique traçable.

Un pipeline type :

1. **À chaque demande de fusion** : lint, typage, tests unitaires, build de vérification.
2. **À chaque fusion sur la branche principale** : tests d'intégration, build signé, distribution interne.
3. **Sur une étiquette de version** : build de production, tests de bout en bout, envoi vers les canaux de test des stores.
4. **Après validation** : promotion vers la production avec déploiement progressif.

La compilation iOS exige l'écosystème Apple (macOS et Xcode), soit sur des machines dédiées, soit via un service de build dans le cloud.

## 4. Signature, versions et environnements

- **Signature** : chaque binaire est signé. Sur Android, une clé de signature (avec *Play App Signing*, Google conserve la clé de distribution) ; **perdre sa clé empêche toute mise à jour**. Sur iOS, des **certificats** et des **profils de provisionnement** lient l'application, le développeur et, pour certains modes de distribution, les appareils autorisés. Clés et certificats se conservent dans un **coffre de secrets**, jamais dans le dépôt de code.
- **Deux numéros de version** : la **version affichée** (`2.4.1`, versionnage sémantique) et le **numéro de build**, entier strictement croissant exigé par les stores à chaque envoi. Automatiser son incrémentation évite les rejets pour doublon.
- **Environnements séparés** (développement, recette, production) avec leurs propres URL, clés et identifiants d'application, installables côte à côte.
- **Drapeaux de fonctionnalité** (*feature flags*) : activer ou désactiver une fonctionnalité à distance, sans republier.
- **Mise à jour forcée** : mécanisme pour exiger une version minimale lorsqu'une ancienne version devient incompatible avec le backend.

## 5. Publication sur les stores

### 5.1 Prérequis

| | Apple App Store | Google Play |
|---|---|---|
| **Compte développeur** | Abonnement annuel | Paiement unique |
| **Outil de publication** | App Store Connect | Play Console |
| **Distribution de test** | TestFlight | Pistes de test interne, fermé, ouvert |
| **Format** | Archive IPA | AAB (Android App Bundle) |
| **Particularité d'un premier lancement** | Vérification de l'organisation (numéro D-U-N-S) pour un compte d'entreprise | Comptes **personnels** créés après le 13 novembre 2023 : **test fermé d'au moins 12 testeurs inscrits sans interruption pendant 14 jours** avant de pouvoir demander l'accès à la production ; un compte d'organisation (D-U-N-S) n'y est pas soumis |

Pour un premier lancement Android depuis un compte personnel, prévoir environ **trois semaines** (test fermé, demande d'accès, revue). Ces règles évoluent : les vérifier dans la documentation des stores au moment de publier.

### 5.2 Fiche et revue

La **fiche** comprend titre, description, mots-clés (optimisation de la visibilité, ou *ASO*), captures d'écran par taille d'appareil, icône, catégorie, classification d'âge, **politique de confidentialité**, **étiquettes de données**, coordonnées de support, et un **compte de démonstration** pour les relecteurs si l'application exige une connexion. Elle se traduit dans chaque langue visée.

Les stores examinent chaque version. Motifs de rejet fréquents : plantages, fonctionnalités incomplètes, confidentialité non conforme (politique absente, étiquettes inexactes, permission non justifiée), paiements contournant l'achat intégré obligatoire, absence de suppression de compte, contenu inapproprié, application assimilable à un simple site web. **Lire les guidelines avant de développer** et prévoir une marge de délai avant toute date butoir.

### 5.3 Déploiement progressif et mises à jour à distance

Plutôt qu'une publication à 100 % d'un coup, on observe les indicateurs de plantage sur 1 %, 5 %, 20 % des utilisateurs avant d'élargir (déploiement par pourcentage sur Google Play, publication par phases sur iOS), avec la possibilité de suspendre. Il n'existe **pas de retour arrière instantané** : revenir en arrière revient à publier une version corrigée.

Les frameworks qui embarquent du code interprété (comme React Native) permettent en outre de **mettre à jour cette partie à distance**, sans nouvelle revue, dans les limites fixées par les stores (ne pas changer la nature de l'application, ne pas ajouter de code natif). C'est un levier de correction rapide, à encadrer : test préalable, déploiement progressif, compatibilité avec le code natif installé.

## 6. Suivi en production

- **Rapports de plantage** : regroupement par cause, contexte (version, appareil, système) et **symbolication** (fichiers de symboles envoyés à chaque build, sans lesquels les traces sont illisibles). Suivre le **taux de sessions sans plantage**, avec un objectif courant supérieur à 99,5 %, ainsi que les erreurs non fatales et les blocages (ANR sur Android).
- **Analytique** : entonnoirs, rétention, usage des fonctionnalités, plutôt que de simples téléchargements. Définir d'abord les questions auxquelles on veut répondre, et respecter le consentement (chapitre 7).
- **Retours utilisateurs** : avis des stores (les lire et y répondre), demande d'avis dans l'application au bon moment (jamais après une erreur), support facile à joindre avec informations de diagnostic.
- **Surveillance** : temps de démarrage, erreurs d'API, performance, adoption des versions, avec des **alertes** sur les seuils critiques.

## 7. Cycle de vie et maintenance

- **Évolution des systèmes** : Apple et Google publient chaque année une version majeure et relèvent régulièrement le **niveau minimal exigé** pour publier une mise à jour (niveau d'API cible sur Android, SDK de compilation sur iOS). Prévoir chaque année du temps pour s'adapter.
- **Dépendances** : bibliothèques et API évoluent, certaines disparaissent ; les montées de version se planifient.
- **Compatibilité du backend** : d'anciennes versions restent actives longtemps ; versionner l'API et planifier le retrait des anciennes versions.
- **Documentation et transmission** : procédure de publication, gestion des clés et certificats, accès aux comptes des stores (plusieurs administrateurs), pour qu'un départ ne bloque pas l'équipe.
- **Fin de vie** : communication aux utilisateurs, retrait propre du store, gestion des données.

## 8. Résumé du chapitre

| À retenir | |
|---|---|
| Tests | Pyramide : beaucoup d'unitaires, quelques E2E sur les parcours critiques ; appareils réels indispensables |
| CI/CD | Automatiser vérifications, builds, signatures et distribution |
| Signature et versions | Clés sauvegardées et protégées ; numéro de build croissant ; environnements séparés |
| Stores | Lire les guidelines tôt ; anticiper la revue et, sur Google Play, le test fermé des comptes personnels |
| Livraison | Déploiement progressif ; mises à jour à distance encadrées |
| Production | Rapports de plantage symbolisés, analytique respectueuse, écoute des utilisateurs |
| Maintenance | Adaptation annuelle aux nouvelles versions des systèmes et des stores |

## 9. Pour aller plus loin

- Mettre en place un pipeline minimal (lint, tests, build) sur un projet d'essai.
- Publier une première version en distribution interne et simuler un plantage pour vérifier qu'il remonte correctement symbolisé.
- Lire les guidelines de revue d'Apple et les politiques de Google Play, et dresser la liste des points qui concernent votre projet.

## 10. Dans React Native

Les tests (Jest, React Native Testing Library, Maestro, Detox) et la qualité du code sont mis en pratique dans la **partie 2, étape 7** (`partie2-07-qualite-et-performance.md`). Les builds EAS, la signature, la soumission aux stores, les mises à jour à distance avec EAS Update et un exemple de pipeline GitHub Actions sont détaillés dans l'**étape 8** (`partie2-08-build-deploiement-maintenance.md`), qui contient aussi la checklist de publication.
