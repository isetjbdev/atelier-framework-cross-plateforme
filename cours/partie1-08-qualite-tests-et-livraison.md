# Chapitre 8 : Qualité, tests et livraison

Livrer une application mobile diffère fondamentalement de déployer un site web : on ne contrôle ni la version que les utilisateurs exécutent, ni le délai de validation par les stores, et un défaut publié reste en circulation tant que les utilisateurs n'ont pas mis à jour. La qualité doit donc être **construite en amont**, vérifiée automatiquement et surveillée en production.

## 1. Stratégie de tests

### 1.1 La pyramide des tests

| Niveau | Objet | Vitesse | Quantité recommandée |
|---|---|---|---|
| **Tests unitaires** | Fonctions et classes isolées (logique métier, formatage, réducteurs) | Très rapide | Beaucoup |
| **Tests d'intégration / de composants** | Plusieurs éléments ensemble (écran + état + API simulée) | Rapide | Modérément |
| **Tests de bout en bout (E2E)** | Parcours utilisateur complet sur application réelle | Lent, plus fragile | Peu, ciblés sur les parcours critiques |

Plus on monte, plus les tests sont réalistes, mais lents, coûteux et instables. L'objectif est une base large de tests rapides et un petit nombre de tests E2E sur les parcours vitaux (connexion, achat, création de contenu).

### 1.2 Tests unitaires

- Cibler la **logique pure** : calculs, validations, transformations de données, règles métier.
- Utiliser des **doublures** (*mocks*, *stubs*, *fakes*) pour isoler du réseau, du temps et du stockage.
- Une architecture bien séparée (chapitre 3) rend ces tests simples ; une logique enfouie dans les écrans les rend pénibles.
- Mesurer la **couverture** avec discernement : un pourcentage élevé n'est pas un gage de qualité, mais une couverture très faible sur la logique critique est un signal d'alerte.

### 1.3 Tests de composants et d'interface

- Vérifier qu'un écran affiche les bons éléments selon l'état (chargement, vide, erreur, succès) et réagit aux interactions.
- Privilégier les requêtes **par rôle ou texte accessible** plutôt que par détails d'implémentation : cela rend les tests robustes et encourage l'accessibilité.
- **Tests de captures d'écran** (*snapshot*, comparaison visuelle) : détectent les régressions graphiques, mais génèrent du bruit s'ils sont abusifs.

### 1.4 Tests de bout en bout

- Pilotent l'application comme un utilisateur : appuis, saisies, défilements.
- Outils courants : **XCUITest** (iOS), **Espresso** (Android), **Appium** (multi-plateforme), **Detox** et **Maestro** (très utilisés avec React Native), **Flutter integration tests**.
- Pour la stabilité : jeux de données maîtrisés, serveur simulé ou environnement dédié, attentes explicites plutôt que pauses fixes, identifiants de test sur les éléments.
- **Tests flaky** (instables) : les traiter comme des défauts à corriger, pas à ignorer, sous peine de perdre la confiance dans la suite.

### 1.5 Autres types de tests essentiels

- **Tests manuels exploratoires** : irremplaçables pour l'ergonomie et les cas imprévus.
- **Tests de compatibilité** : versions de système, tailles d'écran, constructeurs ; services de **fermes d'appareils** (Firebase Test Lab, BrowserStack, AWS Device Farm).
- **Tests de performance** (chapitre 6), de **sécurité** (chapitre 7), d'**accessibilité**.
- **Tests de conditions réelles** : réseau instable, mode avion, faible mémoire, interruptions (appel entrant), changement de langue, mode sombre, texte agrandi, orientation.
- **Tests de migration** : mise à jour depuis une ancienne version avec des données existantes (migrations de base).
- **Tests des notifications et liens profonds**, qui dépendent d'éléments extérieurs à l'application.

### 1.6 Émulateurs, simulateurs et appareils réels

- **Émulateurs/simulateurs** : rapides, gratuits, idéaux pour le développement quotidien et l'automatisation.
- **Appareils réels** : indispensables pour la performance, la caméra, le Bluetooth, la biométrie, les notifications push réelles et les spécificités de constructeurs.
- Constituer un **parc de test** représentatif : un modèle récent, un modèle ancien d'entrée de gamme, un écran compact, une tablette si pertinente.

## 2. Qualité du code

- **Analyse statique** : linters et vérificateurs de types (ESLint, TypeScript en mode strict, SwiftLint, ktlint, Detekt) détectent les erreurs avant l'exécution.
- **Formatage automatique** (Prettier, SwiftFormat) pour éviter les débats de style.
- **Revues de code** systématiques avant fusion.
- **Dette technique** : la traiter régulièrement plutôt que d'attendre qu'elle bloque.
- **Hooks de pré-commit** pour garantir un minimum de qualité avant même la revue.

## 3. Intégration et livraison continues (CI/CD)

### 3.1 Principes

À chaque modification du code, un pipeline automatisé : installe les dépendances, **vérifie la qualité** (lint, types), **exécute les tests**, **construit** l'application et, selon la branche, la **distribue** aux testeurs ou aux stores.

Bénéfices : retours rapides, builds reproductibles (fini le « ça marche sur ma machine »), publication moins stressante, historique traçable.

### 3.2 Outils

- **Services de CI** : GitHub Actions, GitLab CI, Bitrise, CircleCI, Azure DevOps, Codemagic.
- **Automatisation des builds et publications** : **Fastlane** (signature, captures d'écran, envoi aux stores), **EAS** (écosystème Expo).
- **Runners macOS** indispensables pour compiler iOS : à prévoir dans le budget et l'infrastructure.

### 3.3 Pipeline type

1. **À chaque requête de fusion** : lint + typage + tests unitaires + build de vérification.
2. **À chaque fusion sur la branche principale** : tests d'intégration + build signé + distribution interne.
3. **Sur une étiquette de version** : build de production, tests E2E, envoi vers TestFlight / piste interne Google Play.
4. **Après validation** : promotion vers la production avec déploiement progressif.

## 4. Signature, certificats et gestion des versions

### 4.1 Signature du code

- **Android** : l'application est signée par une clé. Avec **Play App Signing**, Google conserve la clé de distribution et vous gardez une clé d'envoi. **Perdre la clé de signature empêche de mettre à jour l'application**, d'où l'importance d'une sauvegarde sécurisée.
- **iOS** : la chaîne de confiance repose sur des **certificats de développement/distribution** et des **profils de provisionnement** (*provisioning profiles*) liant identifiant d'application, certificat et appareils autorisés. C'est une source fréquente de frustrations ; des outils comme Fastlane Match centralisent leur gestion.
- Stocker clés et certificats dans un **coffre de secrets**, jamais dans le dépôt de code.

### 4.2 Numérotation des versions

Deux notions distinctes :

- **Version affichée** (*versionName*, `CFBundleShortVersionString`) : celle que voit l'utilisateur, par exemple `2.4.1` (versionnage sémantique : majeur.mineur.correctif).
- **Numéro de build** (*versionCode*, `CFBundleVersion`) : entier **strictement croissant**, requis par les stores pour chaque envoi.

Automatiser l'incrémentation du numéro de build dans le pipeline évite les rejets pour doublon.

### 4.3 Environnements et configuration

- Environnements séparés : **développement**, **recette** (*staging*), **production**, avec leurs propres URL d'API, clés et identifiants d'application.
- **Variantes de build** (*flavors*, *schemes*) permettant d'installer plusieurs environnements côte à côte sur un appareil.
- **Drapeaux de fonctionnalité** (*feature flags*) : activer ou désactiver une fonctionnalité à distance, sans republier. Très utiles pour déployer progressivement et désamorcer rapidement un problème.
- Configuration distante et **mise à jour forcée** : mécanisme pour exiger une version minimale quand une ancienne version devient incompatible avec le backend.

## 5. Publication sur les stores

### 5.1 Prérequis

| | Apple App Store | Google Play |
|---|---|---|
| **Compte développeur** | Abonnement annuel | Paiement unique |
| **Outil de publication** | App Store Connect | Play Console |
| **Distribution de test** | TestFlight | Pistes de test interne, fermé, ouvert |
| **Format** | IPA / archive | AAB (Android App Bundle) |
| **Délai de revue** | Souvent de quelques heures à quelques jours | Variable, souvent plus rapide, plus long pour les nouveaux comptes |

Pour les comptes d'organisation, prévoir la vérification de l'entreprise (numéro D-U-N-S pour Apple, vérification d'identité pour Google), qui peut prendre du temps. Les nouveaux comptes personnels Google Play sont soumis à des exigences de test préalable avant la publication en production : à vérifier dans la documentation en vigueur.

### 5.2 La fiche du store

- **Titre, sous-titre, description, mots-clés** : optimisation de la visibilité (ASO, *App Store Optimization*).
- **Captures d'écran et vidéos** par taille d'appareil, **icône**, **catégorie**.
- **Localisation** de la fiche dans chaque langue visée.
- **Classification d'âge**, **politique de confidentialité**, **étiquettes de données**, **coordonnées de support**.
- **Comptes de démonstration** et instructions pour les relecteurs si l'application exige une connexion.

### 5.3 Le processus de revue

Les stores examinent chaque version. Motifs de rejet fréquents :

- **Plantages et bugs** évidents.
- **Fonctionnalités incomplètes** ou lien mort.
- **Non-conformité à la confidentialité** : politique absente, étiquettes inexactes, permissions injustifiées.
- **Paiements** : contournement du système d'achat intégré lorsque celui-ci est obligatoire.
- **Contenu** inapproprié ou propriété intellectuelle.
- **Absence de suppression de compte**, texte d'explication de permission manquant.
- Applications **trop proches d'un simple site web** (cas d'Apple).

Conseils : lire les guidelines **avant** de développer, prévoir un **délai de marge** avant les dates butoirs, garder un canal de réponse rapide avec l'équipe de revue.

### 5.4 Déploiement progressif

Plutôt qu'une publication à 100 % d'un coup :

- **Déploiement par pourcentage** (Google Play) ou **publication par phases** (iOS) : on observe les indicateurs de plantage sur 1 %, 5 %, 20 % des utilisateurs avant d'élargir.
- **Possibilité de suspendre** le déploiement si un problème apparaît.
- **Pas de retour arrière instantané** : revenir à une version antérieure exige en pratique de publier une nouvelle version corrigée, d'où l'intérêt des drapeaux de fonctionnalité et des mises à jour à distance.

### 5.5 Mises à jour hors store (frameworks JavaScript)

Certains frameworks, comme React Native, permettent de mettre à jour la **partie JavaScript** à distance, sans nouvelle revue de store (mises à jour OTA : *Over-The-Air*), dans les limites des règles des stores (pas de changement fondamental de la nature de l'application, pas de code natif nouveau). Utile pour corriger vite, mais à encadrer : **versionner, tester, déployer progressivement, garder la compatibilité avec le code natif installé**.

## 6. Suivi en production

La livraison n'est pas la fin : c'est le début de l'observation.

### 6.1 Rapports de plantage

- Outils : **Firebase Crashlytics**, **Sentry**, **Bugsnag**, **Datadog**, ainsi que les rapports natifs des consoles des stores.
- Fonctionnalités clés : regroupement des plantages par cause, **symbolication** (conversion des adresses en noms lisibles : fichiers de symboles dSYM sur iOS, fichiers de mapping sur Android, *source maps* en JavaScript, à envoyer à chaque build), contexte (version, appareil, système, actions précédentes).
- Suivre le **taux de sessions sans plantage** (*crash-free sessions*), avec un objectif habituel supérieur à 99,5 %.
- Distinguer **plantages** et **erreurs gérées** ; remonter aussi les erreurs non fatales et les **ANR** sur Android.

### 6.2 Analytique et mesure d'usage

- Suivre les **événements** significatifs : entonnoirs d'inscription, usage des fonctionnalités, abandons.
- Mesurer **rétention**, **activation** et **engagement** plutôt que de simples téléchargements.
- **Respecter le consentement** et la minimisation des données (chapitre 7) : mesurer sans collecter de données personnelles inutiles.
- Éviter de tout mesurer : définir d'abord les questions auxquelles on veut répondre.

### 6.3 Retours des utilisateurs

- **Avis et notes des stores** : les lire, y répondre, en extraire les tendances.
- **Demande d'avis in-app** au bon moment (après une réussite, jamais après une erreur), via les API système qui limitent la fréquence.
- **Canal de support** facile à joindre depuis l'application, avec informations de diagnostic joignables en un geste (version, appareil).
- **Programmes bêta** pour recueillir des retours avant la publication.

### 6.4 Surveillance de la performance et de la santé

Indicateurs à suivre : temps de démarrage, fréquence d'images, taille et durée des requêtes réseau, consommation énergétique, taux d'erreur d'API. Définir des **alertes** sur les seuils critiques et un **processus d'astreinte** si l'application est stratégique.

## 7. Cycle de vie et maintenance

- **Évolution des systèmes** : Apple et Google publient chaque année une nouvelle version majeure et relèvent régulièrement le **niveau minimal d'API cible** exigé pour les mises à jour sur les stores. Prévoir chaque année du temps pour s'adapter.
- **Dépréciations** : API et bibliothèques évoluent, certaines disparaissent.
- **Compatibilité ascendante du backend** : puisque d'anciennes versions restent actives, supporter plusieurs versions d'API et planifier leur retrait.
- **Fin de vie** : prévoir la communication aux utilisateurs et le retrait propre du store.
- **Documentation** et **transmission** : procédures de publication, gestion des clés et certificats, accès aux comptes de stores, pour éviter qu'un départ ne bloque l'équipe.

## 8. Checklist de mise en production

- [ ] Tests unitaires, d'intégration et E2E critiques au vert dans la CI.
- [ ] Test manuel sur appareils réels (récent, ancien, petit écran), en réseau dégradé.
- [ ] Parcours critiques validés : installation, connexion, paiement, suppression de compte.
- [ ] Mise à jour depuis la version précédente testée (migrations de données).
- [ ] Permissions justifiées, textes d'explication présents.
- [ ] Politique de confidentialité et étiquettes de données à jour.
- [ ] Journaux de débogage et clés de test retirés ; configuration de production vérifiée.
- [ ] Numéro de build incrémenté, notes de version rédigées dans chaque langue.
- [ ] Fichiers de symboles envoyés à l'outil de rapports de plantage.
- [ ] Compte de démonstration et instructions fournis aux relecteurs.
- [ ] Déploiement progressif configuré, tableau de bord de suivi prêt, plan de repli défini.

## 9. Résumé du chapitre

| À retenir | |
|---|---|
| Tests | Pyramide : beaucoup d'unitaires, quelques E2E sur les parcours critiques ; appareils réels indispensables |
| CI/CD | Automatiser vérifications, builds, signatures et distribution |
| Signature | Clés et certificats sauvegardés et protégés ; numéro de build croissant |
| Stores | Lire les guidelines tôt ; anticiper les délais de revue ; déploiement progressif |
| Production | Rapports de plantage symbolisés, analytique respectueuse, écoute des utilisateurs |
| Maintenance | Prévoir chaque année l'adaptation aux nouvelles versions des systèmes |

## 10. Pour aller plus loin

- Mettre en place un pipeline minimal (lint, tests, build) sur un projet d'essai.
- Publier une première version en distribution interne (TestFlight ou piste de test interne) et simuler un plantage pour vérifier que le rapport remonte correctement symbolisé.
- Lire les guidelines de revue d'Apple et les politiques de Google Play, et dresser la liste des points qui concernent votre projet.
