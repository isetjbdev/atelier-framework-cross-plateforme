# Étape 7 : Qualité et performance

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 semaine · **Partie 1 associée :** chapitres 6 (performance), 7 (sécurité) et 8 (qualité)

Une application qui fonctionne sur votre téléphone n'est pas une application de qualité. Cette étape décrit comment la rendre **fiable** (tests, outils de diagnostic, qualité du code) et **rapide** (rendus, démarrage, mémoire, taille). Elle applique à React Native les principes des chapitres 6 et 8 de la partie 1.

## 1. Stratégie de tests

### 1.1 La pyramide appliquée à React Native

| Niveau | Outil principal | Ce qu'on vérifie |
|---|---|---|
| **Unitaire** | Jest | Fonctions pures, logique métier, réducteurs, utilitaires, hooks |
| **Composants / intégration** | Jest + React Native Testing Library | Un écran ou composant selon son état et ses interactions |
| **Bout en bout (E2E)** | Maestro, Detox (ou Appium) | Parcours complets sur application réelle |
| **Manuel exploratoire** | Appareils réels | Ergonomie, cas imprévus |

Base large de tests rapides, quelques tests de bout en bout sur les parcours critiques (connexion, création, paiement).

### 1.2 Tests unitaires avec Jest

Jest est configuré par défaut dans les projets React Native et Expo (`jest-expo` pour Expo).

```ts
// utils/regroupement.test.ts
import { regrouperParStatut } from './regroupement';

describe('regrouperParStatut', () => {
  it('regroupe les tâches selon leur statut', () => {
    const taches = [
      { id: '1', statut: 'a_faire' },
      { id: '2', statut: 'terminee' },
      { id: '3', statut: 'a_faire' },
    ];
    expect(regrouperParStatut(taches).a_faire).toHaveLength(2);
  });

  it('retourne des groupes vides pour une liste vide', () => {
    expect(regrouperParStatut([])).toEqual({ a_faire: [], en_cours: [], terminee: [] });
  });
});
```

Bonnes pratiques : un test vérifie **un comportement**, nom explicite, structure *arranger – agir – vérifier*, tests indépendants, **doublures** (`jest.fn()`, `jest.mock`) pour isoler réseau, horloge (`jest.useFakeTimers`) et modules natifs. Beaucoup de modules natifs doivent être simulés dans l'environnement de test (fichier de configuration `jest.setup`).

### 1.3 Tests de composants avec React Native Testing Library

La bibliothèque encourage à tester **comme un utilisateur** : on cherche les éléments par texte, rôle ou libellé d'accessibilité, pas par détails d'implémentation.

```tsx
import { render, screen, userEvent } from '@testing-library/react-native';
import Ecran from './EcranTaches';

it('ajoute une tâche saisie par l\'utilisateur', async () => {
  const user = userEvent.setup();
  render(<Ecran />);

  await user.type(screen.getByPlaceholderText('Nouvelle tâche'), 'Acheter du pain');
  await user.press(screen.getByRole('button', { name: 'Ajouter' }));

  expect(await screen.findByText('Acheter du pain')).toBeOnTheScreen();
});
```

- Requêtes recommandées : `getByRole`, `getByLabelText`, `getByText`, `getByPlaceholderText` ; `getByTestId` en dernier recours.
- **`findBy…`** attend l'apparition asynchrone d'un élément ; `waitFor` pour des assertions différées.
- Pour les écrans dépendant de requêtes : fournir un fournisseur de test (`QueryClientProvider` configuré sans nouvelles tentatives) et **simuler le réseau** avec **MSW** (Mock Service Worker) plutôt que de mocker `fetch` partout.
- Tester les **quatre états** d'un écran : chargement, vide, erreur, succès.
- Écrire des tests qui exigent des rôles et libellés accessibles **améliore automatiquement l'accessibilité**.
- Les tests par **capture** (*snapshot*) sont à utiliser avec parcimonie : ils produisent du bruit et sont souvent validés sans lecture.

### 1.4 Tests de bout en bout

| Outil | Principe | Atouts | Limites |
|---|---|---|---|
| **Maestro** | Scénarios en YAML, pilote l'application comme un utilisateur | Très simple à écrire et à lire, multi-plateforme, tolérant aux attentes | Moins de contrôle fin sur l'application interne |
| **Detox** | Test « boîte grise » en JavaScript, synchronisé avec l'application | Rapide et fiable une fois configuré, contrôle précis | Configuration plus lourde, spécifique à React Native |
| **Appium** | Standard multi-plateforme et multi-langage | Large écosystème, indépendant du framework | Plus lent, plus de configuration |

Exemple Maestro :

```yaml
appId: com.exemple.taches
---
- launchApp
- tapOn: "Nouvelle tâche"
- inputText: "Acheter du pain"
- tapOn: "Ajouter"
- assertVisible: "Acheter du pain"
```

Conseils : limiter les tests E2E aux **parcours critiques**, utiliser des **jeux de données maîtrisés** (compte de test, serveur de recette ou simulé), ajouter des identifiants de test (`testID`), exécuter sur émulateur dans la CI et périodiquement sur appareils réels (fermes d'appareils). **Traiter un test instable (*flaky*) comme un défaut** à corriger, sinon la confiance dans la suite s'érode.

### 1.5 Mesurer la couverture, sans la fétichiser

`jest --coverage` produit un rapport. Un pourcentage élevé n'est pas un gage de qualité, mais une couverture quasi nulle de la logique critique est un signal d'alerte. Viser en priorité la **logique métier**, les cas limites et les régressions déjà rencontrées.

### 1.6 Ce qu'il ne faut pas oublier de tester

Réseau dégradé et mode avion, refus de permission, retour de l'arrière-plan, mise à jour depuis une version précédente (migrations de données), mode sombre, texte agrandi, langue RTL, rotation, notifications et liens profonds.

## 2. Outils de débogage et de diagnostic

### 2.1 Outils de base

- **Menu développeur** : rechargement, inspecteur d'éléments, moniteur de performance.
- **React Native DevTools** : outil de débogage officiel des versions récentes (console, points d'arrêt, inspection des composants, profileur React).
- **React DevTools** : arbre des composants, props et état, profileur de rendu (« pourquoi ce composant s'est-il redessiné ? »).
- **Journaux** : `console.log` utile en développement ; supprimer ou désactiver en production (plugin Babel `transform-remove-console`).
- **Outils réseau** : inspecteur de requêtes de React Native DevTools, ou outils de proxy (Charles, Proxyman, mitmproxy) pour examiner le trafic.
- **Reactotron** : inspection d'état, de requêtes et d'événements, avec plugins pour différents gestionnaires d'état.
- **Flipper** n'est plus l'outil par défaut et son intégration a été retirée de la configuration standard des versions récentes ; privilégier les outils ci-dessus.
- **Android Studio** (Logcat, Profiler) et **Xcode** (Instruments, console) pour les problèmes natifs.

### 2.2 Lire les erreurs

- **Erreurs JavaScript** : écran rouge en développement, avec la trace d'appels ; *source maps* pour retrouver la ligne d'origine en production.
- **Erreurs natives** (plantage au lancement, module introuvable) : lire Logcat/Xcode ; souvent un problème de versions, de reconstruction oubliée ou de configuration.
- **Avertissements** : ne pas les ignorer (clés manquantes dans une liste, mise à jour d'un composant démonté, dépendances d'effet).
- **Outils de santé de projet** : `npx expo-doctor`, `npx expo install --check`, `npx react-native doctor`.

### 2.3 Gérer les erreurs dans l'application

- **Error Boundary** (composant de classe ou bibliothèque `react-error-boundary`) : capte les erreurs de rendu et affiche un écran de repli plutôt qu'un plantage complet. Expo Router propose un `ErrorBoundary` par route.
- **Gestionnaire global d'erreurs** et suivi des rejets de promesses non gérées.
- **Remontée en production** avec Sentry, Firebase Crashlytics ou équivalent (voir étape 8).

## 3. Qualité du code

### 3.1 Outils automatiques

- **TypeScript en mode strict** : le premier filet de sécurité.
- **ESLint** avec les règles React et surtout **`react-hooks`** (`rules-of-hooks`, `exhaustive-deps`) et, si possible, des règles d'accessibilité et de performance.
- **Prettier** : formatage automatique, plus de débats de style.
- **Hooks de pré-commit** (Husky + lint-staged) : formater et vérifier avant chaque commit.
- **Intégration continue** : lint, vérification des types et tests à chaque demande de fusion.

### 3.2 Conventions d'organisation

- **Structure par fonctionnalité** (`features/taches/{composants, hooks, services, types}`) plutôt que par type de fichier seul.
- **Séparer** affichage (composants), logique (hooks) et accès aux données (services).
- **Composants petits et ciblés**, props typées, pas de logique métier enfouie dans l'interface.
- **Alias d'import** (`@/components/...`) pour éviter les chemins relatifs interminables.
- **Revues de code** systématiques, avec une liste de points d'attention.

### 3.3 Dépendances

Auditer régulièrement (`npm audit`, Dependabot/Renovate), éviter les bibliothèques abandonnées, limiter leur nombre (chacune alourdit l'application et la maintenance), épingler les versions via un fichier de verrouillage. Les montées de version majeures de React Native ou d'Expo se planifient : lire les notes de version et utiliser l'outil de comparaison de mise à jour officiel.

## 4. Performance

### 4.1 Mesurer d'abord

La méthode générale (objectifs chiffrés, mesure sur appareil d'entrée de gamme et en version de production, profilage, surveillance en production) est détaillée au chapitre 6 de la partie 1. Côté React Native, les outils sont le **moniteur de performance** intégré (images par seconde des fils JS et UI) et le **profileur de React Native DevTools** (rendus et leurs causes), complétés par Android Studio Profiler, Xcode Instruments et Perfetto pour la couche native, et par Sentry ou Firebase Performance en production.

### 4.2 Éviter les rendus inutiles

Chaque rendu coûte. Un redessin inutile en cascade est la première cause de lenteur.

- **Localiser l'état** au plus près de son usage.
- **Sélecteurs** précis avec Zustand/Redux (`useStore(s => s.compteur)`), plutôt que de s'abonner à tout le magasin.
- **`React.memo`** sur les composants lourds ou de liste, avec des props stables.
- **`useCallback` / `useMemo`** pour stabiliser fonctions et calculs transmis à des enfants mémoïsés, **uniquement quand la mesure le justifie**.
- **React Compiler** : mémoïsation automatique, activable dans les projets récents ; vérifier la compatibilité de votre version et de vos bibliothèques.
- **Éviter les objets et fonctions créés dans le rendu** quand ils sont passés à des composants mémoïsés (style en ligne, fonction fléchée dans la props d'une ligne de liste).
- **Fractionner** un gros composant pour que seule une petite partie se redessine.

### 4.3 Listes et images

- **Virtualisation** : `FlatList`, ou **FlashList** pour de grandes listes ; éléments légers, `keyExtractor` stable, `getItemLayout` si hauteur fixe.
- **Pagination** et chargement progressif plutôt que milliers d'éléments d'un coup.
- **Images** : dimensionnées au plus près de l'affichage, formats efficaces (WebP, AVIF), **`expo-image`** (cache, placeholders flous, transitions), miniatures côté serveur. Une image de 12 mégapixels occupe des dizaines de mégaoctets une fois décodée.

### 4.4 Garder le fil JavaScript libre

Le fil JavaScript gère votre logique ; s'il est saturé, l'application ne répond plus.

- Éviter les calculs lourds synchrones (tris massifs, parsing de gros JSON, boucles) : les découper, les différer, ou les déporter (côté serveur, module natif).
- **`InteractionManager.runAfterInteractions`** pour différer un travail non urgent après une transition.
- **Animations** : fil UI via Reanimated (étape 6).
- **Éviter les `console.log` massifs** et les opérations coûteuses dans le rendu.

### 4.5 Démarrage, mémoire et taille

- **Démarrage à froid** : Hermes précompile déjà le code en bytecode ; il reste à différer les initialisations non essentielles (analytics, SDK tiers), à charger les écrans à la demande (Expo Router le fait par route), à garder l'écran de lancement (`expo-splash-screen`) le temps strictement nécessaire et à afficher d'abord les données en cache.
- **Mémoire** : nettoyer abonnements et minuteurs dans les fonctions de nettoyage des effets, borner les caches (y compris celui de TanStack Query, via `gcTime`), surveiller une session longue avec allers-retours entre écrans.
- **Taille du bundle** : analyser avec **Expo Atlas** ou `source-map-explorer` pour repérer les dépendances lourdes, importer précisément (`lodash/debounce` plutôt que `lodash`), suivre la taille à chaque build dans la CI.

## 5. Sécurité de l'application

Le chapitre 7 de la partie 1 pose les principes ; voici leur traduction en React Native.

- **Rien de secret dans le bundle.** Le code JavaScript, même compilé en bytecode Hermes, se décompile. Les variables `EXPO_PUBLIC_*` sont intégrées en clair : n'y placer que des valeurs publiques (URL d'API, clé de cartographie restreinte). Les secrets restent côté serveur.
- **Stockage.** Jetons et clés dans `expo-secure-store` (Keychain / Keystore) ; MMKV propose un chiffrement optionnel pour des données locales sensibles ; SQLCipher pour une base chiffrée.
- **Réseau.** HTTPS uniquement : vérifier qu'aucune exception de trafic en clair ne subsiste dans la configuration de production. L'**épinglage de certificat** s'obtient avec des bibliothèques dédiées (par exemple `react-native-ssl-public-key-pinning`) ; prévoir des clés de secours et une stratégie de rotation, sinon un changement de certificat coupe toutes les connexions.
- **Environnement compromis.** Les bibliothèques de détection de root ou de jailbreak (comme `jail-monkey`) donnent un signal contournable. Pour une garantie vérifiable côté serveur, utiliser l'**attestation d'intégrité** (Play Integrity sur Android, App Attest sur iOS) via des modules dédiés.
- **Journaux et erreurs.** Retirer les `console.log` en production et filtrer les données personnelles envoyées aux outils de suivi d'erreurs (option `beforeSend` de Sentry, par exemple).
- **Liens profonds et WebViews.** Valider les paramètres reçus ; dans `react-native-webview`, limiter les domaines autorisés (`originWhitelist`), désactiver JavaScript s'il est inutile et ne pas exposer de pont `postMessage` à du contenu non maîtrisé.
- **Dépendances.** `npm audit`, Dependabot ou Renovate, et méfiance envers les paquets peu maintenus ou aux noms trompeurs.
- **Revue.** La liste de contrôle OWASP MASVS sert de grille avant une mise en production sensible.

## 6. Checklist qualité avant une version

- [ ] TypeScript, ESLint et tests unitaires/composants au vert dans la CI.
- [ ] Parcours critiques couverts par des tests E2E.
- [ ] Test manuel sur appareil récent et ancien, réseau dégradé, mode avion.
- [ ] Quatre états (chargement, vide, erreur, succès) vérifiés sur chaque écran de données.
- [ ] Mode sombre, texte agrandi, RTL, lecteur d'écran vérifiés.
- [ ] Mesures de performance relevées en version de production sur appareil modeste.
- [ ] `console.log` retirés, Error Boundaries en place, suivi d'erreurs actif.
- [ ] Aucun secret dans le bundle ; variables `EXPO_PUBLIC_*` limitées à des valeurs publiques.
- [ ] `npx expo-doctor` sans alerte, dépendances auditées.

## 7. Exercice de synthèse

Fiabiliser l'application de tâches :

1. **Tests unitaires** de la logique de regroupement et de la validation.
2. **Tests de composants** de l'écran de liste avec ses quatre états, réseau simulé avec MSW.
3. **Test Maestro** du parcours « ajouter puis terminer une tâche ».
4. **Profilage** d'une liste de 1 000 éléments avant/après virtualisation et mémoïsation, relevé des images par seconde.
5. **Error Boundary** et remontée des erreurs vers un outil de suivi.
6. **Pipeline CI** (lint, typage, tests) à chaque demande de fusion.

## 8. Critères de réussite

- Je sais choisir le bon niveau de test et écrire des tests orientés comportement utilisateur.
- Je sais diagnostiquer un problème avec les bons outils (DevTools, profileur, logs natifs).
- J'identifie et corrige les causes courantes de lenteur (rendus inutiles, liste, images, fil JS saturé).
- Mes mesures de performance sont faites en version de production sur appareil réel.
- Je sais ce qui est lisible dans un bundle et où stocker chaque type de donnée sensible.

## 9. Résumé

| À retenir | |
|---|---|
| Tests | Jest, Testing Library orientée utilisateur, Maestro ou Detox sur les parcours critiques |
| Diagnostic | React Native DevTools, journaux natifs, Error Boundaries, `expo-doctor` |
| Qualité du code | TypeScript strict, ESLint (règles des hooks), Prettier, CI |
| Performance | Éviter les rendus inutiles, listes virtualisées, images dimensionnées, fil JS libre |
| Sécurité | Aucun secret dans le bundle, stockage sécurisé, épinglage et attestation selon le risque |
