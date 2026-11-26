# Cours : développement d'applications mobiles cross-plateforme

Ce cours prépare au développement d'applications mobiles pour Android et iOS à partir d'une base de code unique, avec **React Native** comme exemple. Il se compose de deux parties :

- **Partie 1 – Notions générales du développement mobile** : les concepts valables quelle que soit la technologie (cycle de vie, interface, données, réseau, sécurité, performance, publication).
- **Partie 2 – React Native en pratique** : la mise en œuvre de ces concepts avec React Native, Expo et leur écosystème, à travers un projet fil rouge (une application de gestion de tâches).

> *Dernière mise à jour : novembre 2026.* Versions de référence pour la partie 2 : Expo SDK 58, React Native 0.88.

## Sommaire

### Partie 1 – Notions générales du développement mobile

| Chapitre | Contenu | Mis en pratique dans |
|---|---|---|
| [Chapitre 1 : Écosystème et approches du développement mobile](cours/partie1-01-ecosysteme-et-approches.md) | Natif, cross-plateforme, hybride ; cycle de vie d'une application | [Étape 1](cours/partie2-01-fondamentaux-react-native.md) |
| [Chapitre 2 : Interface utilisateur et expérience](cours/partie1-02-interface-et-experience-utilisateur.md) | Guidelines, mise en page adaptative, navigation, accessibilité, internationalisation | [Étapes 2](cours/partie2-02-style-et-mise-en-page.md), [3](cours/partie2-03-navigation.md) et [6](cours/partie2-06-animations-et-interactions.md) |
| [Chapitre 3 : Gestion des données et de l'état](cours/partie1-03-gestion-des-donnees-et-de-l-etat.md) | État, architectures, stockage local, hors ligne et synchronisation | [Étapes 0](cours/partie2-00-prerequis-js-ts-react.md) et [4](cours/partie2-04-etat-et-donnees.md) |
| [Chapitre 4 : Réseau et backend](cours/partie1-04-reseau-et-backend.md) | API, fiabilité réseau, authentification, notifications push, temps réel | [Étapes 3](cours/partie2-03-navigation.md) et [4](cours/partie2-04-etat-et-donnees.md) |
| [Chapitre 5 : Capacités de l'appareil](cours/partie1-05-capacites-de-l-appareil.md) | Permissions, localisation, médias, capteurs, biométrie, connectivité | [Étape 5](cours/partie2-05-fonctionnalites-natives.md) |
| [Chapitre 6 : Performance et ressources](cours/partie1-06-performance-et-ressources.md) | Fluidité, démarrage, mémoire, batterie, taille, profilage | [Étapes 6](cours/partie2-06-animations-et-interactions.md) et [7](cours/partie2-07-qualite-et-performance.md) |
| [Chapitre 7 : Sécurité et confidentialité](cours/partie1-07-securite-et-confidentialite.md) | Menaces, stockage et communications sûrs, RGPD et exigences des stores | [Étape 7](cours/partie2-07-qualite-et-performance.md) |
| [Chapitre 8 : Qualité, tests et livraison](cours/partie1-08-qualite-tests-et-livraison.md) | Tests, CI/CD, signature, publication, suivi en production | [Étapes 7](cours/partie2-07-qualite-et-performance.md) et [8](cours/partie2-08-build-deploiement-maintenance.md) |

### Partie 2 – React Native en pratique

| Étape | Contenu | Durée indicative | Notions de la partie 1 |
|---|---|---|---|
| [Étape 0 : Prérequis (JavaScript moderne, TypeScript et React)](cours/partie2-00-prerequis-js-ts-react.md) | JavaScript moderne, TypeScript, fondamentaux de React | 1 à 2 semaines | [Chapitre 3](cours/partie1-03-gestion-des-donnees-et-de-l-etat.md) |
| [Étape 1 : Les fondamentaux de React Native](cours/partie2-01-fondamentaux-react-native.md) | Architecture, Expo, composants de base, listes | 1 semaine | [Chapitre 1](cours/partie1-01-ecosysteme-et-approches.md) |
| [Étape 2 : Style et mise en page](cours/partie2-02-style-et-mise-en-page.md) | Flexbox, plateformes, responsive, i18n et RTL, thèmes | 1 semaine | [Chapitre 2](cours/partie1-02-interface-et-experience-utilisateur.md) |
| [Étape 3 : Navigation](cours/partie2-03-navigation.md) | React Navigation, Expo Router, authentification, liens profonds | 1 semaine | [Chapitres 2](cours/partie1-02-interface-et-experience-utilisateur.md) et [4](cours/partie1-04-reseau-et-backend.md) |
| [Étape 4 : État et données](cours/partie2-04-etat-et-donnees.md) | Hooks, état global, TanStack Query, persistance, formulaires | 1 à 2 semaines | [Chapitres 3](cours/partie1-03-gestion-des-donnees-et-de-l-etat.md) et [4](cours/partie1-04-reseau-et-backend.md) |
| [Étape 5 : Accès aux fonctionnalités natives](cours/partie2-05-fonctionnalites-natives.md) | Modules Expo, permissions, development builds, modules natifs | 1 semaine | [Chapitre 5](cours/partie1-05-capacites-de-l-appareil.md) |
| [Étape 6 : Animations et interactions](cours/partie2-06-animations-et-interactions.md) | Animated, Reanimated 4, Gesture Handler | 1 semaine | [Chapitres 2](cours/partie1-02-interface-et-experience-utilisateur.md) et [6](cours/partie1-06-performance-et-ressources.md) |
| [Étape 7 : Qualité et performance](cours/partie2-07-qualite-et-performance.md) | Tests, débogage, qualité du code, performance, sécurité | 1 semaine | [Chapitres 6](cours/partie1-06-performance-et-ressources.md), [7](cours/partie1-07-securite-et-confidentialite.md) et [8](cours/partie1-08-qualite-tests-et-livraison.md) |
| [Étape 8 : Build, déploiement et maintenance](cours/partie2-08-build-deploiement-maintenance.md) | EAS Build, Submit et Update, CI/CD, publication, maintenance | 1 semaine | [Chapitre 8](cours/partie1-08-qualite-tests-et-livraison.md) |

## Parcours conseillé

1. **Lire la partie 1** en entier (environ une semaine) pour acquérir le vocabulaire et les enjeux du mobile.
2. **Suivre la partie 2 dans l'ordre**, en réalisant l'exercice de synthèse de chaque étape : chaque exercice enrichit la même application de tâches.
3. **Revenir au chapitre de la partie 1 associé** (indiqué en tête de chaque étape) quand un concept mérite d'être approfondi.

Durée totale indicative : **10 à 12 semaines** à temps partiel. À la fin du parcours, l'application de tâches est publiée en bêta sur TestFlight et sur une piste de test Google Play.

## Glossaire

| Terme | Définition |
|---|---|
| **AAB / APK** | Formats d'application Android : l'AAB (*Android App Bundle*) est exigé par Google Play ; l'APK s'installe directement |
| **ANR** | *Application Not Responding* : blocage du fil principal signalé par Android |
| **Bundle** | Fichier regroupant le code JavaScript de l'application, produit par Metro |
| **Codegen** | Générateur de code de liaison entre JavaScript et natif à partir de spécifications typées |
| **Config plugin** | Extension Expo qui modifie la configuration native (permissions, SDK) sans éditer les dossiers `ios/` et `android/` |
| **Deep link (lien profond)** | Lien qui ouvre directement un écran précis de l'application |
| **Development build** | Version de développement de votre application, compilée avec ses modules natifs |
| **EAS** | *Expo Application Services* : services de build, de soumission et de mise à jour d'Expo |
| **Expo Go** | Application de démonstration qui exécute un projet Expo sans compilation, limitée aux modules qu'elle embarque |
| **Fabric** | Moteur de rendu de la nouvelle architecture de React Native |
| **Feature flag** | Interrupteur permettant d'activer ou de désactiver une fonctionnalité à distance |
| **Hermes** | Moteur JavaScript optimisé pour le mobile, utilisé par défaut par React Native |
| **JSI** | *JavaScript Interface* : liaison directe entre JavaScript et le code natif, sans sérialisation |
| **JWT** | *JSON Web Token* : jeton signé (et non chiffré) contenant des informations d'identité |
| **Metro** | *Bundler* de React Native, qui sert le code à l'application en développement |
| **OTA** | *Over-The-Air* : mise à jour du code JavaScript sans nouvelle publication sur les stores |
| **PKCE** | Extension du flux OAuth 2.0 qui protège l'échange du code d'autorisation sur mobile |
| **RTL** | *Right-To-Left* : sens de lecture de droite à gauche (arabe, hébreu) |
| **Safe area (zone sûre)** | Partie de l'écran non masquée par l'encoche, les coins arrondis ou les barres système |
| **TurboModules** | Modules natifs de la nouvelle architecture, chargés à la demande |
| **Virtualisation** | Technique de liste qui ne crée que les éléments visibles à l'écran |
| **Worklet** | Fonction JavaScript exécutée sur le fil UI (Reanimated, react-native-worklets) |

## Organisation des fichiers

```
README.md
cours/
  partie1-01-ecosysteme-et-approches.md
  partie1-02-interface-et-experience-utilisateur.md
  partie1-03-gestion-des-donnees-et-de-l-etat.md
  partie1-04-reseau-et-backend.md
  partie1-05-capacites-de-l-appareil.md
  partie1-06-performance-et-ressources.md
  partie1-07-securite-et-confidentialite.md
  partie1-08-qualite-tests-et-livraison.md
  partie2-00-prerequis-js-ts-react.md
  partie2-01-fondamentaux-react-native.md
  partie2-02-style-et-mise-en-page.md
  partie2-03-navigation.md
  partie2-04-etat-et-donnees.md
  partie2-05-fonctionnalites-natives.md
  partie2-06-animations-et-interactions.md
  partie2-07-qualite-et-performance.md
  partie2-08-build-deploiement-maintenance.md
```
