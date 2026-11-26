# Chapitre 1 : Écosystème et approches du développement mobile

> *Dernière mise à jour : novembre 2026.*

## 1. Le paysage mobile

Le marché mobile est dominé par deux systèmes d'exploitation : **Android** (Google), majoritaire en volume dans le monde et particulièrement en Afrique, en Asie et en Europe du Sud, et **iOS** (Apple), plus présent sur les segments à fort pouvoir d'achat, notamment en Amérique du Nord. Toute stratégie mobile sérieuse doit tenir compte des deux, ce qui pose immédiatement la question : comment éviter de développer et maintenir deux applications distinctes ?

Les deux plateformes diffèrent sur de nombreux points :

| Aspect | Android | iOS |
|---|---|---|
| Langages natifs | Kotlin (Java historiquement) | Swift (Objective-C historiquement) |
| IDE officiel | Android Studio | Xcode (macOS uniquement) |
| UI déclarative moderne | Jetpack Compose | SwiftUI |
| Distribution | Google Play (et stores alternatifs) | App Store (quasi exclusif) |
| Fragmentation | Très forte (appareils, versions, constructeurs) | Faible (peu d'appareils, mises à jour rapides) |

Cette fragmentation explique une partie des difficultés : sur Android, une même application doit fonctionner sur des milliers de combinaisons matériel/version, avec des surcouches constructeur parfois capricieuses.

## 2. Les grandes approches de développement

### 2.1 Développement natif

On écrit une application par plateforme, avec les outils et langages officiels.

**Avantages**
- Performance maximale et accès immédiat à toutes les API du système, y compris les plus récentes.
- Meilleure intégration visuelle et comportementale avec la plateforme.
- Outils de débogage, de profilage et documentation de première main.

**Inconvénients**
- Deux bases de code, deux équipes (ou des profils polyvalents rares), des coûts quasi doublés.
- Risque de divergences fonctionnelles entre les deux versions.
- Délais de livraison plus longs.

**Quand le choisir ?** Applications très exigeantes en performance (jeux 3D, traitement vidéo temps réel, réalité augmentée), applications fortement liées à des fonctionnalités système spécifiques, ou lorsque l'organisation dispose déjà d'équipes natives.

### 2.2 Développement cross-plateforme

Une seule base de code (majoritairement) produit des applications pour Android et iOS. Il existe plusieurs philosophies :

- **Interface native pilotée par un langage commun** : *React Native* (JavaScript/TypeScript) génère de vrais composants natifs. *.NET MAUI* (C#) suit un principe voisin.
- **Moteur de rendu propre** : *Flutter* (Dart) dessine lui-même chaque pixel via son moteur graphique, garantissant une apparence identique partout.
- **Code partagé, interface native** : *Kotlin Multiplatform* partage la logique métier (réseau, données, règles) tout en gardant des interfaces natives par plateforme.

**Avantages**
- Réduction significative des coûts et des délais (souvent 60 à 80 % de code partagé).
- Cohérence fonctionnelle entre plateformes.
- Équipe unique, compétences web réutilisables (cas de React Native).

**Inconvénients**
- Dépendance à un framework et à son cycle d'évolution.
- Accès aux nouveautés du système parfois différé, nécessitant d'attendre une bibliothèque ou d'écrire un module natif.
- Surcoût de performance dans certains cas, taille d'application plus importante.

### 2.3 Approches hybrides et web

- **Applications hybrides** (Ionic, Capacitor, Cordova) : une application web embarquée dans une coquille native (WebView). Simple, mais performances et sensations d'usage généralement en retrait.
- **PWA (Progressive Web App)** : site web installable, avec cache hors ligne et quelques capacités avancées. Aucune publication sur les stores nécessaire, mais accès limité aux fonctions de l'appareil, notamment sur iOS.

## 3. Comment choisir ?

Aucune approche n'est universellement meilleure. Les critères de décision :

1. **Exigences de performance et d'expérience** : jeu ou application de contenu ?
2. **Compétences disponibles** : une équipe web maîtrisant JavaScript s'orientera naturellement vers React Native.
3. **Budget et délais** : le cross-plateforme est souvent gagnant pour un MVP.
4. **Besoin d'accès au matériel** : capteurs spécifiques, Bluetooth avancé, widgets système.
5. **Durée de vie et maintenance** : prévoir qui maintiendra l'application dans trois à cinq ans.
6. **Écosystème de bibliothèques** : disponibilité de composants pour vos besoins précis.

> **Règle pratique :** pour la majorité des applications métier (formulaires, listes, consultation de données, workflow), le cross-plateforme est un excellent choix. Pour les besoins extrêmes de performance ou d'intégration système, le natif reste préférable.

## 4. Le cycle de vie d'une application

Comprendre le cycle de vie est fondamental, car le système d'exploitation, et non l'utilisateur, décide en grande partie de ce qui arrive à votre application.

### 4.1 Les états principaux

1. **Non lancée / terminée** : l'application n'est pas en mémoire.
2. **Premier plan (active)** : visible et interactive.
3. **Inactive** : visible mais momentanément sans interaction (appel entrant, centre de notifications).
4. **Arrière-plan** : l'utilisateur est parti vers une autre application. Le système limite sévèrement l'exécution pour économiser la batterie.
5. **Suspendue** : l'application reste en mémoire mais ne s'exécute plus.
6. **Terminée par le système** : sans préavis, pour libérer de la mémoire.

### 4.2 Conséquences pratiques

- **Sauvegarder l'état régulièrement** : on ne peut pas compter sur un événement « fermeture » fiable. Un brouillon de formulaire doit être persisté dès que possible.
- **Gérer le retour au premier plan** : rafraîchir les données périmées, revérifier la session, reconnecter les sockets.
- **Limiter le travail en arrière-plan** : iOS et Android restreignent fortement les tâches longues. Il faut utiliser les mécanismes dédiés (tâches planifiées, notifications push silencieuses, services au premier plan avec notification visible).
- **Anticiper les interruptions** : appels, rotations d'écran, changements de langue ou de thème peuvent recréer la vue (surtout sur Android).

### 4.3 Démarrage à froid, tiède et à chaud

- **À froid** : le processus n'existe pas, tout est à charger. C'est le cas le plus lent et le plus scruté par les utilisateurs.
- **Tiède** : le processus existe mais l'interface doit être reconstruite.
- **À chaud** : l'application est simplement ramenée au premier plan.

Optimiser le démarrage à froid (différer les initialisations non critiques, réduire la taille du bundle) a un effet direct sur la perception de qualité.

## 5. Les acteurs de l'écosystème

- **Les stores** : Google Play et App Store, qui imposent règles de contenu, de confidentialité, de paiement (commission sur les achats intégrés) et processus de validation.
- **Les fournisseurs de services** : Firebase (authentification, base de données, notifications, analytics), AWS Amplify, Supabase, Appwrite.
- **Les services tiers de distribution bêta** : TestFlight (iOS), pistes de test de Google Play, Firebase App Distribution.
- **La communauté open source** : bibliothèques, composants et retours d'expérience, qui conditionnent la vitalité d'un framework.

## 6. Points de vigilance pour débuter

- Prévoir tôt un **compte développeur** (Apple : abonnement annuel ; Google : paiement unique) et un **Mac** si une publication iOS est visée (ou recourir à des services de build dans le cloud).
- Tester sur **appareils réels**, pas uniquement sur émulateur.
- Définir la **version minimale supportée** de chaque système : plus elle est ancienne, plus la compatibilité coûte cher.
- Choisir dès le début une **stratégie de mise à jour** (versions forcées, avertissement, mises à jour progressives).

## 7. Résumé du chapitre

| À retenir | |
|---|---|
| Deux plateformes dominantes | Android (Kotlin) et iOS (Swift), avec des cultures et contraintes différentes |
| Trois grandes approches | Natif, cross-plateforme, hybride/web |
| Critère clé | Adéquation entre exigences du produit, compétences d'équipe et budget |
| Cycle de vie | L'OS contrôle l'application : sauvegarder souvent, gérer arrière-plan et reprise |
| Écosystème | Stores, services cloud, distribution bêta et communauté |

## 8. Pour aller plus loin

- Comparer sur un même cas simple (écran de liste + détail) une implémentation native et une implémentation React Native.
- Lire les guides officiels sur le cycle de vie : *Activity lifecycle* (Android) et *App lifecycle* (iOS).
- Explorer les statistiques de parts de marché de votre public cible avant de décider des plateformes prioritaires.

## 9. Dans React Native

L'architecture de React Native (Hermes, JSI, nouvelle architecture) et le choix entre Expo et React Native CLI sont détaillés dans la **partie 2, étape 1** (`partie2-01-fondamentaux-react-native.md`). Les prérequis JavaScript, TypeScript et React sont regroupés dans l'**étape 0** (`partie2-00-prerequis-js-ts-react.md`).
