# Étape 5 : Accès aux fonctionnalités natives

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 semaine · **Partie 1 associée :** chapitre 5 (capacités de l'appareil)

C'est ce qui fait la valeur d'une application mobile : caméra, localisation, notifications, fichiers, biométrie. React Native donne accès à ces capacités via des **modules natifs**, fournis par Expo, par la communauté, ou écrits sur mesure. Cette étape met en pratique le chapitre 5 de la partie 1 (capacités de l'appareil et permissions) dans l'écosystème React Native.

## 1. D'où viennent les fonctionnalités natives ?

### 1.1 Les trois sources

| Source | Exemples | Quand l'utiliser |
|---|---|---|
| **React Native lui-même** | `Alert`, `Linking`, `Share`, `Vibration`, `AppState`, `Keyboard`, `PermissionsAndroid`, `Appearance` | Besoins de base |
| **SDK Expo** (modules `expo-*`) | `expo-camera`, `expo-location`, `expo-notifications`, `expo-image-picker`, `expo-file-system`, `expo-secure-store`, `expo-local-authentication`, `expo-haptics`, `expo-sensors` | Premier choix : bien intégrés, documentés, maintenus ensemble |
| **Bibliothèques communautaires** | `react-native-ble-plx` (Bluetooth), `react-native-maps`, `react-native-vision-camera`, `react-native-nfc-manager` | Besoins non couverts par Expo, ou plus avancés |
| **Modules natifs sur mesure** | Code Swift/Kotlin propre à votre projet | SDK d'un fournisseur, fonctionnalité très spécifique |

### 1.2 Choisir une bibliothèque : critères

- **Compatibilité** avec votre version de React Native / Expo et avec la **nouvelle architecture**.
- **Maintenance** : dernière publication, issues ouvertes, nombre de mainteneurs, adoption.
- **Plateformes prises en charge** (iOS, Android, web).
- **Qualité de la documentation et des types TypeScript**.
- **Impact** : taille, permissions ajoutées, dépendance à des SDK tiers qui collectent des données (impact sur les étiquettes de confidentialité des stores).
- **Plan B** : si la bibliothèque est abandonnée, pouvez-vous la remplacer ou la bifurquer ?

Utilisez `npx expo install <paquet>` pour obtenir une version compatible avec votre SDK Expo, et `npx expo-doctor` pour détecter les incohérences.

## 2. Expo, Expo Go et development builds

### 2.1 Ce qui fonctionne dans Expo Go

**Expo Go** embarque un ensemble figé de modules : excellent pour apprendre et prototyper. Dès qu'une bibliothèque contient du **code natif absent d'Expo Go** (Bluetooth, vision-camera, SDK propriétaire, notifications push distantes sur certaines versions), il faut un **development build**.

### 2.2 Development build

Un development build est **votre application**, compilée avec les modules natifs dont vous avez besoin, et qui inclut les outils de développement (menu, rechargement rapide).

```bash
npx expo install expo-dev-client
eas build --profile development --platform android   # ou ios
npx expo start --dev-client
```

Il se construit dans le cloud (EAS Build) ou en local (`npx expo run:android`, `npx expo run:ios`, ce dernier nécessitant macOS). À recompiler à chaque **ajout ou modification d'un module natif** ; les modifications de code JavaScript, elles, se rechargent à chaud.

### 2.3 Config plugins et prébuild

Expo génère les dossiers natifs (`ios/`, `android/`) à partir de votre configuration grâce au **prébuild** (*Continuous Native Generation*). Les **config plugins** modifient la configuration native (permissions, entrées `Info.plist`, `AndroidManifest.xml`, SDK) **sans éditer les fichiers à la main**, ce qui rend les mises à jour de SDK bien plus simples.

```json
{
  "expo": {
    "plugins": [
      ["expo-camera", { "cameraPermission": "Autoriser $(PRODUCT_NAME) à utiliser la caméra pour scanner." }],
      ["expo-location", { "locationWhenInUsePermission": "Nous utilisons votre position pour trouver les agences proches." }]
    ]
  }
}
```

Ces textes sont les **justifications de permission** affichées à l'utilisateur et vérifiées par les stores : rédigez-les de façon claire et honnête.

## 3. Permissions

### 3.1 Le parcours

Chaque module sensible expose des fonctions de type `requestXPermissionsAsync` / `getXPermissionsAsync`, ou un hook `useXPermissions`.

```tsx
import { useCameraPermissions, CameraView } from 'expo-camera';

function Scanner() {
  const [permission, demander] = useCameraPermissions();

  if (!permission) return <ActivityIndicator />;           // chargement de l'état

  if (!permission.granted) {
    return (
      <View style={styles.centre}>
        <Text>Nous avons besoin de la caméra pour scanner les codes.</Text>
        {permission.canAskAgain
          ? <Button title="Autoriser la caméra" onPress={demander} />
          : <Button title="Ouvrir les réglages" onPress={() => Linking.openSettings()} />}
      </View>
    );
  }

  return <CameraView style={{ flex: 1 }} onBarcodeScanned={({ data }) => gererCode(data)} />;
}
```

### 3.2 Les états à gérer

- **Non demandée** (`undetermined`) : expliquer, puis demander.
- **Accordée** : utiliser la fonctionnalité.
- **Refusée, redemandable** : réexpliquer et proposer de redemander.
- **Refusée définitivement** (`canAskAgain: false`) : orienter vers les réglages avec `Linking.openSettings()`.
- **Limitée ou approximative** (iOS : accès à une sélection de photos, position approximative) : accepter ce niveau ou expliquer ce qui manque.

### 3.3 Bonnes pratiques

- **Demander en contexte**, au moment où le besoin apparaît, avec un écran préalable qui explique la valeur.
- **Demander le minimum** (position « pendant l'utilisation » plutôt que « toujours »).
- **Prévoir une alternative** en cas de refus (saisie manuelle d'une adresse).
- **Revérifier** à chaque usage : l'utilisateur peut révoquer l'autorisation dans les réglages ; vérifier aussi au retour au premier plan (`AppState`).
- **Déclarer précisément** les permissions dans la configuration, et supprimer celles que des bibliothèques ajoutent sans nécessité (Android : `blockedPermissions`).

## 4. Tour d'horizon des fonctionnalités courantes

### 4.1 Médias

- **`expo-image-picker`** : choisir une photo ou une vidéo dans la galerie, ou en prendre une. Le sélecteur système évite de demander l'accès global à la photothèque.
- **`expo-camera`** : aperçu en direct, prise de photo/vidéo, **scan de codes QR et codes-barres**.
- **`react-native-vision-camera`** : usages avancés (traitement d'images en temps réel, détection de visages ou de texte).
- **`expo-image-manipulator`** : redimensionner, recadrer, compresser avant envoi (une photo brute pèse plusieurs mégaoctets).
- **`expo-audio`** et **`expo-video`** : lecture et enregistrement audio, lecture vidéo ; gérer les sessions audio et l'arrière-plan. L'ancien paquet `expo-av`, encore cité dans de nombreux tutoriels, a été supprimé à partir d'Expo SDK 55.
- **`expo-image`** : affichage d'images performant avec cache et placeholders.

### 4.2 Localisation

```tsx
import * as Location from 'expo-location';

const { status } = await Location.requestForegroundPermissionsAsync();
if (status === 'granted') {
  const position = await Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.Balanced });
  // position.coords.latitude, position.coords.longitude
}
```

Choisir la **précision minimale suffisante**, arrêter les abonnements (`watchPositionAsync`) quand ils ne servent plus. La localisation en **arrière-plan** (`expo-task-manager`) est lourde en justification et en consommation : à éviter si possible. Cartes : `react-native-maps` ou `expo-maps`.

### 4.3 Notifications

- **Locales** (`expo-notifications`) : rappels planifiés sans serveur.
- **Push** : APNs (iOS) et FCM (Android) via le service de notifications d'Expo ou directement via Firebase. Le flux : demander l'autorisation → obtenir le jeton d'appareil → l'envoyer au backend → le backend envoie la notification.
- À prévoir : **canaux de notification** Android, gestion de la **notification touchée** pour naviguer vers l'écran concerné (lien profond), comportement **au premier plan** (afficher ou non), gestion du **renouvellement des jetons** et de leur suppression à la déconnexion.
- Les notifications push distantes demandent un **development build** et la configuration des identifiants (clé APNs, `google-services.json`).

### 4.4 Fichiers et partage

`expo-file-system` (lecture, écriture, téléchargement), `expo-document-picker` (choisir un fichier), `expo-sharing` ou `Share` (feuille de partage système), `expo-media-library` (enregistrer dans la galerie). Distinguer le dossier **de documents** (persistant) du dossier **de cache** (purgeable).

### 4.5 Biométrie et sécurité

`expo-local-authentication` : Face ID, empreinte, code de l'appareil. La biométrie **déverrouille** un secret local ; elle ne remplace pas l'authentification serveur. Prévoir une solution de repli. Associez-la à `expo-secure-store` (option `requireAuthentication`) pour protéger des données sensibles.

### 4.6 Capteurs et retour physique

`expo-sensors` (accéléromètre, gyroscope, magnétomètre, baromètre, podomètre), `expo-haptics` (retours vibratoires à utiliser avec parcimonie), `expo-battery`, `expo-device`, `@react-native-community/netinfo` (état du réseau).

### 4.7 Connectivité et intégrations système

- **Bluetooth Low Energy** : `react-native-ble-plx` ; complexe (appairage, reconnexion, restrictions d'arrière-plan, comportements propres à chaque constructeur Android). Prévoir beaucoup de tests sur appareils réels.
- **NFC** : `react-native-nfc-manager`.
- **Liens et applications externes** : `Linking.openURL('tel:...')`, `mailto:`, ouverture d'une application de cartographie ; `expo-web-browser` pour ouvrir une page ou réaliser une authentification OAuth dans le navigateur système.
- **Contacts, calendrier** : `expo-contacts`, `expo-calendar` (permissions sensibles : à justifier solidement).
- **Widgets, extensions, Live Activities, Siri/Shortcuts** : nécessitent du code natif spécifique (voir section 5).

## 5. Écrire ou intégrer un module natif

### 5.1 Quand sortir du périmètre JavaScript ?

- Un **SDK propriétaire** (paiement, terminal, lecteur de badges) n'existe qu'en Swift/Kotlin.
- Une fonction système récente n'a **pas encore de bibliothèque**.
- Une exigence de **performance** impose du calcul natif (traitement d'image ou de signal intensif).
- Une intégration spécifique : widget, extension de partage, service en arrière-plan.

Avant d'écrire du code natif, vérifier qu'aucune bibliothèque maintenue ne répond au besoin.

### 5.2 Les approches

1. **Modules Expo** (Expo Modules API) : écrire un module en Swift et Kotlin avec une API moderne et agréable, intégrée au système de configuration d'Expo. **Recommandé dans un projet Expo.**
2. **TurboModules et composants Fabric** : mécanisme officiel de React Native pour la nouvelle architecture, avec spécification typée et génération de code (*Codegen*).
3. **Anciens modules natifs** (`NativeModules`, `RCT_EXPORT_METHOD`) : encore rencontrés dans des bibliothèques existantes ; couche de compatibilité disponible, mais à éviter pour du neuf.
4. **Intégration d'une application native existante** (approche « brownfield ») : React Native comme un écran ou un module dans une application déjà native.

### 5.3 Compétences nécessaires

Notions de base en Swift/Objective-C (iOS) et Kotlin/Java (Android), de gestionnaires de dépendances natifs (CocoaPods/Swift Package Manager, Gradle), et du **cycle de vie** des composants natifs. Une équipe a souvent intérêt à disposer d'au moins une personne à l'aise avec chaque plateforme, même si l'essentiel du code reste en JavaScript.

### 5.4 Bonnes pratiques

- **Isoler** le code natif derrière une **interface TypeScript** simple : le reste de l'application n'a pas à connaître le détail natif.
- **Tester** sur appareils réels, en versions de production.
- **Gérer les erreurs** (promesses rejetées, codes d'erreur explicites).
- **Documenter** la procédure de mise à jour (versions de SDK natifs, dépendances).
- **Prévoir la maintenance** : chaque montée de version de React Native ou d'Expo peut nécessiter des adaptations.

## 6. Gestes et événements

- **Événements tactiles** : `Pressable` (appui, appui long, états) couvre la plupart des cas.
- **`react-native-gesture-handler`** : gestes avancés (glisser, pincer, balayer, pression longue combinée) exécutés côté natif, indispensables avec le tiroir de navigation et les animations.
- **Clavier** : `Keyboard.addListener` (affichage/masquage), `KeyboardAvoidingView`, descente du clavier au toucher ailleurs.
- **Cycle de vie de l'application** : `AppState` (actif, arrière-plan) pour rafraîchir les données au retour, suspendre une lecture ou verrouiller l'application.
- **Bouton retour matériel Android** : `BackHandler` pour intercepter et personnaliser.
- **Liens entrants** : `Linking.addEventListener('url', ...)`.
- **Orientation** : `expo-screen-orientation`.

## 7. Exercice de synthèse

Ajouter à l'application de tâches :

1. **Photo jointe** à une tâche via `expo-image-picker`, redimensionnée avant enregistrement.
2. **Scan de QR code** (`expo-camera`) pour créer une tâche pré-remplie.
3. **Rappel** par notification locale à l'échéance, avec ouverture directe du détail de la tâche à l'appui.
4. **Verrouillage biométrique** facultatif de l'application, avec repli sur le code de l'appareil.
5. **Gestion complète des permissions** : écran explicatif, refus temporaire, refus définitif avec accès aux réglages.
6. Test sur **appareil réel** avec un development build.

## 8. Critères de réussite

- Je sais choisir entre module Expo, bibliothèque communautaire et code natif sur mesure.
- Je gère tous les états de permission, y compris la révocation après coup.
- Je distingue Expo Go et development build, et je sais en construire un.
- Je peux expliquer quand et comment écrire un module natif, et l'isoler derrière une interface TypeScript.

## 9. Résumé

| À retenir | |
|---|---|
| Sources | React Native, SDK Expo, bibliothèques communautaires, modules sur mesure |
| Development build | Nécessaire dès qu'un module natif est absent d'Expo Go |
| Config plugins | Permissions et configuration native sans éditer `ios/` et `android/` |
| Permissions | Demander en contexte, gérer refus et révocation, renvoyer vers les réglages |
| Module natif | Expo Modules API recommandée ; isoler le code natif derrière une interface TypeScript |
