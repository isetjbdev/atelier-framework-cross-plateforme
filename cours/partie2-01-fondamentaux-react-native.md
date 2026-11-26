# Étape 1 : Les fondamentaux de React Native

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 semaine · **Partie 1 associée :** chapitre 1 (écosystème et approches)

Cette étape pose le socle : comprendre ce qu'est réellement une application React Native, choisir ses outils, maîtriser les composants de base et construire des listes performantes. À la fin, vous devez être capable de lancer un projet, l'exécuter sur émulateur et sur téléphone, et afficher des écrans simples.

## 1. Comment fonctionne React Native

### 1.1 Le principe

Une application React Native n'est **ni une application web emballée, ni une application entièrement native** : c'est du code **JavaScript/TypeScript** qui décrit une interface, laquelle est rendue par de **vrais composants natifs** (`UIView` sur iOS, `android.view.View` sur Android). Un `<Text>` devient un `UILabel` ou un `TextView`. Il n'y a ni DOM, ni HTML, ni CSS : les balises `<div>` ou `<p>` n'existent pas.

Trois couches coopèrent :

1. **Le code applicatif** (JavaScript/TypeScript, React) : logique, état, description de l'interface.
2. **Le moteur JavaScript** : par défaut **Hermes**, un moteur conçu pour le mobile qui précompile le code en bytecode pour accélérer le démarrage et réduire la mémoire.
3. **La couche native** : vues, modules système (caméra, stockage...), écrite en Swift/Objective-C et Kotlin/Java, qui affiche réellement l'interface.

### 1.2 La nouvelle architecture, désormais la seule

**Ancienne architecture (« bridge »)** : JavaScript et le natif communiquaient par un pont asynchrone échangeant des messages sérialisés en JSON. Conséquences : latence, goulot d'étranglement lors d'échanges fréquents (gestes, défilement), impossibilité d'appeler le natif de façon synchrone.

**Nouvelle architecture** : activée par défaut depuis React Native 0.76, elle est désormais **la seule prise en charge**. React Native ne permet plus de s'en passer depuis la version 0.82, et Expo l'impose à partir du SDK 55. Les versions récentes de bibliothèques majeures (Reanimated 4, FlashList) ne fonctionnent d'ailleurs qu'avec elle.

| Composant | Rôle |
|---|---|
| **JSI** (JavaScript Interface) | Permet à JavaScript de tenir directement des références à des objets natifs et d'appeler des fonctions natives, sans sérialisation JSON ni pont asynchrone |
| **Fabric** | Nouveau moteur de rendu : rendu plus cohérent, possibilité de rendu synchrone, meilleure intégration avec React moderne (concurrence) |
| **TurboModules** | Modules natifs chargés **à la demande** et typés (via *Codegen*), au lieu d'être tous initialisés au démarrage |
| **Codegen** | Génère le code de liaison à partir de spécifications typées |

À retenir pour un débutant : la nouvelle architecture est largement transparente pour un code applicatif classique ; elle compte surtout lorsque vous utilisez ou écrivez des **modules natifs**, ou que vous diagnostiquez des problèmes de performance. Une bibliothèque qui exige encore l'ancienne architecture est une bibliothèque qui n'est plus maintenue : à éviter.

### 1.3 Les fils d'exécution

- **Fil JavaScript** : exécute votre logique React. S'il est saturé, l'application « gèle » côté logique.
- **Fil UI (principal)** : dessine l'interface native et capte les gestes.
- **Fils natifs auxiliaires** : calcul de mise en page, modules natifs.

Conséquence pratique : un calcul lourd en JavaScript peut rendre l'application insensible même si l'affichage natif fonctionne (voir étape 7).

## 2. Démarrer : les outils

### 2.1 Expo ou React Native CLI ?

| | **Expo** | **React Native CLI (« nu »)** |
|---|---|---|
| **Philosophie** | Plateforme et framework autour de React Native | Projet natif complet, contrôle total |
| **Démarrage** | Très rapide, aucune installation de Xcode/Android Studio nécessaire pour débuter | Nécessite Xcode et Android Studio configurés |
| **Code natif** | Modules Expo fournis ; code natif personnalisé possible via *development builds* et plugins de configuration | Accès direct aux dossiers `ios/` et `android/` |
| **Build et publication** | EAS Build, EAS Submit, EAS Update | À configurer (Gradle, Xcode, Fastlane...) |
| **Cas d'usage** | La majorité des projets, y compris de production | Intégration dans une application native existante, besoins très spécifiques |

La documentation officielle de React Native recommande aujourd'hui de **démarrer avec un framework comme Expo** pour la plupart des applications. Les limitations historiques d'Expo ont fortement diminué : on peut ajouter du code natif sans « quitter » Expo.

### 2.2 Créer un projet Expo

```bash
npx create-expo-app@latest mon-app
cd mon-app
npx expo start
```

Le serveur de développement affiche un QR code et des raccourcis pour ouvrir l'application sur un émulateur Android (`a`), un simulateur iOS (`i`, macOS uniquement) ou un appareil réel.

### 2.3 Les environnements d'exécution

- **Expo Go** : application « bac à sable » installée sur votre téléphone, qui charge votre projet sans compilation. Idéale pour apprendre, **limitée** aux modules inclus dans Expo Go. Attention : la version publiée sur les stores ne prend en charge qu'un seul SDK et peut avoir du retard sur le plus récent. Si votre projet utilise un autre SDK, installez la version adaptée via la ligne de commande Expo ou passez directement à un development build.
- **Development build** : votre propre version de développement, compilée avec les modules natifs dont vous avez besoin. À adopter dès que vous utilisez une bibliothèque native hors Expo Go ou des notifications push, par exemple.
- **Émulateur Android** (Android Studio) et **simulateur iOS** (Xcode) : rapides, mais ne remplacent jamais des tests sur appareils réels.

### 2.4 Metro et le rechargement

**Metro** est le *bundler* de React Native : il assemble votre code JavaScript en un paquet et le sert à l'application. Il fournit le **Fast Refresh** : une modification de code est reflétée instantanément en conservant l'état, ce qui accélère considérablement le cycle d'essai. En cas de comportement étrange, vider le cache (`npx expo start --clear`) résout souvent le problème.

### 2.5 Structure d'un projet

Un projet Expo récent comprend typiquement : un dossier `app/` (routes, si Expo Router est utilisé), `components/`, `assets/` (images, polices), `app.json` ou `app.config.ts` (nom, icône, identifiants, permissions), `package.json`, `tsconfig.json`. Prenez l'habitude d'organiser le code par **fonctionnalité** (écrans, composants, hooks, services) dès le début.

## 3. Les composants de base

React Native fournit un jeu limité de composants, qui servent de briques pour tout le reste.

| Composant | Équivalent web | Rôle |
|---|---|---|
| `View` | `div` | Conteneur de mise en page |
| `Text` | `p`, `span` | **Tout texte doit être dans un `Text`** |
| `Image` | `img` | Image locale ou distante (dimensions à préciser pour les images distantes) |
| `ScrollView` | `div` avec défilement | Défilement de contenu court |
| `TextInput` | `input` | Saisie de texte |
| `Pressable` | `button` | Zone cliquable avec états (pressé, désactivé) |
| `Modal` | boîte de dialogue | Contenu superposé |
| `ActivityIndicator` | spinner | Indicateur de chargement |
| `Switch` | case à cocher | Interrupteur |

### 3.1 Exemple : un écran simple

```tsx
import { useState } from 'react';
import { View, Text, TextInput, Pressable, StyleSheet } from 'react-native';

export default function Accueil() {
  const [nom, setNom] = useState('');

  return (
    <View style={styles.conteneur}>
      <Text style={styles.titre}>Bienvenue {nom || 'invité'}</Text>
      <TextInput
        style={styles.champ}
        placeholder="Votre nom"
        value={nom}
        onChangeText={setNom}
        autoCapitalize="words"
      />
      <Pressable
        style={({ pressed }) => [styles.bouton, pressed && styles.boutonAppuye]}
        onPress={() => console.log('Valider', nom)}
        accessibilityRole="button"
      >
        <Text style={styles.boutonTexte}>Valider</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  conteneur: { flex: 1, padding: 24, justifyContent: 'center', gap: 16 },
  titre: { fontSize: 24, fontWeight: '600' },
  champ: { borderWidth: 1, borderColor: '#ccc', borderRadius: 8, padding: 12 },
  bouton: { backgroundColor: '#0a7ea4', padding: 14, borderRadius: 8, alignItems: 'center' },
  boutonAppuye: { opacity: 0.7 },
  boutonTexte: { color: 'white', fontWeight: '600' },
});
```

### 3.2 Différences notables avec le web

- **Pas de HTML ni de CSS** : le style est un objet JavaScript (étape 2).
- **Texte** : uniquement dans `<Text>` ; les styles de texte ne sont pas hérités comme en CSS (sauf entre `Text` imbriqués).
- **Événements** : `onPress` plutôt que `onClick` ; `onChangeText` plutôt que `onChange` sur `TextInput`.
- **Pas de survol** : concevoir pour le toucher.
- **Images distantes** : fournir `width` et `height`, sinon rien ne s'affiche.
- **Défilement** : rien ne défile par défaut ; il faut un `ScrollView` ou une liste.

### 3.3 Composants interactifs et accessibilité

Préférer **`Pressable`** aux anciens `TouchableOpacity` et assimilés. Renseigner `accessibilityLabel`, `accessibilityRole` et `accessibilityState` pour les lecteurs d'écran (VoiceOver, TalkBack), en cohérence avec le chapitre 2 de la partie 1. Les zones tactiles doivent rester suffisamment grandes (`hitSlop` permet de les agrandir sans modifier l'aspect).

### 3.4 Clavier et formulaires

Un `TextInput` s'accompagne presque toujours de `KeyboardAvoidingView` (ou de bibliothèques dédiées) pour éviter que le clavier ne masque le champ, de `keyboardType`, `returnKeyType`, `secureTextEntry` et `autoComplete`/`textContentType` pour les mots de passe et codes. Les formulaires complexes gagnent à utiliser une bibliothèque (React Hook Form) plutôt que de gérer chaque champ à la main.

## 4. Listes performantes

### 4.1 Pourquoi pas `ScrollView` + `map` ?

`ScrollView` crée **tous** ses enfants d'un coup. Pour une liste de plusieurs centaines d'éléments, la mémoire et le temps de démarrage explosent. Les listes de React Native sont **virtualisées** : seuls les éléments proches de la zone visible sont montés.

### 4.2 `FlatList`

```tsx
<FlatList
  data={taches}
  keyExtractor={(t) => t.id}
  renderItem={({ item }) => <LigneTache tache={item} />}
  ItemSeparatorComponent={() => <View style={{ height: 1, backgroundColor: '#eee' }} />}
  ListEmptyComponent={<Text>Aucune tâche</Text>}
  onEndReached={chargerPlus}
  onEndReachedThreshold={0.5}
  refreshing={enRafraichissement}
  onRefresh={rafraichir}
/>
```

Fonctions clés : `keyExtractor` (clé stable), `ListHeaderComponent` / `ListFooterComponent`, `ListEmptyComponent` (état vide), pagination infinie (`onEndReached`), tirer pour rafraîchir (`refreshing` + `onRefresh`).

### 4.3 `SectionList` et alternatives

- **`SectionList`** : liste regroupée par sections (contacts par lettre, commandes par date).
- **FlashList** (Shopify) : alternative qui **recycle les vues** et offre généralement de meilleures performances sur de grandes listes ; elle demande une estimation de taille des éléments.
- **LegendList** et autres : alternatives récentes, à évaluer selon vos besoins.

### 4.4 Optimiser une liste

- Éléments légers et **mémoïsés** (`React.memo`) avec `renderItem` stable (`useCallback`).
- `getItemLayout` si les lignes ont une hauteur fixe (évite des mesures coûteuses).
- Images dimensionnées et mises en cache (expo-image).
- Éviter les fonctions anonymes et objets recréés à chaque rendu dans les props de ligne.
- Régler `initialNumToRender`, `windowSize`, `maxToRenderPerBatch` seulement **après mesure**.

## 5. Débogage

- **Menu développeur** (secouer l'appareil, ou `d` dans le terminal Expo) : rechargement, inspecteur.
- **React Native DevTools** : outil de débogage intégré aux versions récentes (points d'arrêt, console, profileur React).
- **Erreurs et alertes** : écran rouge (erreur) et bandeau jaune (avertissement) en développement ; ils ne s'affichent pas en production, d'où l'importance d'un outil de suivi des erreurs (étape 8).
- `console.log` reste utile, mais retirez-les avant la production (impact sur la performance et fuite d'informations).

## 6. Exercice de synthèse

Réaliser une **application « Liste de tâches »** locale :

1. Un champ pour saisir une tâche et un bouton « Ajouter ».
2. Une `FlatList` affichant les tâches, avec état vide.
3. Appui sur une tâche pour la cocher/décocher ; appui long (ou bouton) pour la supprimer.
4. Test sur émulateur **et** sur un appareil réel via Expo Go.
5. Ajout d'étiquettes d'accessibilité sur les contrôles.

## 7. Critères de réussite

- Je sais expliquer l'architecture de React Native en quelques phrases (JS → Hermes → JSI → vues natives).
- Je sais créer un projet, le lancer sur émulateur et sur téléphone.
- Je connais la différence entre Expo Go et un development build.
- Je choisis correctement entre `ScrollView` et `FlatList`.

## 8. Résumé

| À retenir | |
|---|---|
| Architecture | JS/TS → Hermes → JSI → vues natives ; la nouvelle architecture est la seule prise en charge |
| Outils | Expo recommandé ; Expo Go pour découvrir, development build dès qu'un module natif l'exige |
| Composants | `View`, `Text` (tout texte), `Image` (avec dimensions), `Pressable`, `TextInput` |
| Listes | `FlatList` ou FlashList virtualisées, jamais `ScrollView` + `map` pour une longue liste |
| Débogage | React Native DevTools et menu développeur ; l'écran rouge n'existe qu'en développement |
