# Étape 2 : Style et mise en page

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 semaine · **Partie 1 associée :** chapitre 2 (interface et expérience utilisateur)

En React Native, il n'y a pas de feuilles CSS : le style est décrit en JavaScript, et la mise en page repose sur un moteur **Flexbox** adapté au mobile. Maîtriser cette étape permet de construire des écrans propres qui s'adaptent aux tailles d'écran, aux plateformes et aux thèmes clair et sombre.

## 1. Le système de style

### 1.1 Objets de style et `StyleSheet`

Le style est un objet JavaScript dont les propriétés ressemblent à du CSS, en **camelCase** (`backgroundColor`, `fontSize`, `marginTop`).

```tsx
import { StyleSheet, View, Text } from 'react-native';

export function Carte({ titre }: { titre: string }) {
  return (
    <View style={styles.carte}>
      <Text style={styles.titre}>{titre}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  carte: {
    backgroundColor: '#fff',
    borderRadius: 12,
    padding: 16,
    shadowColor: '#000',          // iOS
    shadowOpacity: 0.1,
    shadowRadius: 8,
    shadowOffset: { width: 0, height: 2 },
    elevation: 3,                 // Android
  },
  titre: { fontSize: 18, fontWeight: '600' },
});
```

Points essentiels :

- **`StyleSheet.create`** valide les propriétés (avec TypeScript) et regroupe les styles ; il est conseillé, bien qu'un simple objet fonctionne.
- **Combiner des styles** avec un tableau : `style={[styles.bouton, actif && styles.actif, { opacity }]}` (les derniers l'emportent).
- **Pas d'héritage de style** de `View` vers ses enfants, contrairement au CSS. Seul le texte imbriqué dans un autre `Text` hérite de ses styles.
- **Unités** : toutes les dimensions sont des nombres **sans unité**, exprimés en **unités indépendantes de la densité** (équivalents de dp/pt). `width: 100` fait sensiblement la même taille physique sur tous les écrans. Les pourcentages sont acceptés sous forme de chaîne (`'50%'`).
- **Ombres** : propriétés `shadow*` sur iOS, `elevation` sur Android ; la propriété `boxShadow` est désormais prise en charge dans les versions récentes avec la nouvelle architecture, ce qui unifie l'approche (à vérifier selon votre version).

### 1.2 Particularités du style mobile

- Pas de sélecteurs, pas de cascade, pas de pseudo-classes (`:hover`). L'état « pressé » se gère par la fonction de style de `Pressable`.
- Pas de `float`, `grid` (les CSS Grid ne sont pas disponibles ; Flexbox couvre l'essentiel).
- Couleurs : hexadécimal, `rgb()`, `rgba()`, `hsl()`, noms de couleurs, et couleurs adaptatives de la plateforme (`PlatformColor`, `DynamicColorIOS`).
- Les polices personnalisées se chargent via `expo-font` ou `expo-google-fonts`.

## 2. Flexbox à la sauce React Native

### 2.1 Les différences avec le web

Toutes les vues sont des conteneurs flex **par défaut**. Les valeurs par défaut diffèrent du web :

| Propriété | Web | React Native |
|---|---|---|
| `flexDirection` | `row` | **`column`** |
| `alignContent` | `stretch` | `flex-start` |
| `flexShrink` | `1` | `0` |
| `position` | `static` | **`relative`** (pas de `static`) |

### 2.2 Les propriétés clés

- **`flexDirection`** : `column` (vertical, défaut) ou `row` (horizontal). Définit l'**axe principal**.
- **`justifyContent`** : alignement sur l'axe principal (`flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly`).
- **`alignItems`** : alignement sur l'axe secondaire (`stretch` par défaut, `center`, `flex-start`, `flex-end`).
- **`alignSelf`** : alignement d'un enfant particulier.
- **`flex`** : répartition de l'espace restant. `flex: 1` signifie « occupe tout l'espace disponible ». Plusieurs enfants avec `flex: 1` se partagent l'espace également.
- **`flexWrap`** : retour à la ligne des enfants.
- **`gap`**, `rowGap`, `columnGap` : espacement entre enfants (très pratique, supporté dans les versions récentes).
- **`aspectRatio`** : maintient un rapport largeur/hauteur (images, vignettes).
- **`margin`, `padding`** (avec `Horizontal`, `Vertical`, `Top`, etc.), **`borderWidth`**, **`borderRadius`**.
- **`position: 'absolute'`** avec `top`, `left`, `right`, `bottom` pour superposer (badges, boutons flottants).
- **`overflow`**, `zIndex`.

### 2.3 Un exemple de mise en page classique

```tsx
<View style={{ flex: 1 }}>
  {/* En-tête de hauteur fixe */}
  <View style={{ height: 56, flexDirection: 'row', alignItems: 'center', paddingHorizontal: 16 }}>
    <Text style={{ flex: 1, fontSize: 20 }}>Titre</Text>
    <Icone />
  </View>

  {/* Contenu qui occupe l'espace restant */}
  <View style={{ flex: 1 }}>{/* ... */}</View>

  {/* Pied de page de hauteur fixe */}
  <View style={{ padding: 16 }}>
    <Bouton titre="Continuer" />
  </View>
</View>
```

### 2.4 Pièges courants

- Oublier **`flex: 1`** sur le conteneur racine : le contenu est écrasé ou invisible.
- Confondre axe principal et secondaire quand on passe de `column` à `row`.
- `Text` qui déborde : utiliser `flexShrink: 1` ou `numberOfLines`.
- **Images** sans dimensions : invisibles. Utiliser `width`/`height` ou `aspectRatio` avec `resizeMode`/`contentFit`.
- Dans un `ScrollView`, les enfants ne doivent pas dépendre d'un `flex: 1` du parent (la hauteur du contenu est libre) ; utiliser `contentContainerStyle` pour le style du contenu.

## 3. Spécificités des plateformes

### 3.1 `Platform` et `Platform.select`

```tsx
import { Platform } from 'react-native';

const styles = StyleSheet.create({
  entete: {
    paddingTop: Platform.OS === 'ios' ? 44 : 24,
    ...Platform.select({
      ios: { shadowOpacity: 0.1 },
      android: { elevation: 4 },
      default: {},
    }),
  },
});
```

Autres usages : `Platform.Version` (version du système) pour des comportements conditionnels. Évitez de multiplier les conditions : si une partie diverge fortement, isolez-la dans un composant dédié.

### 3.2 Fichiers spécifiques à la plateforme

Un fichier **`Bouton.ios.tsx`** et un fichier **`Bouton.android.tsx`** coexistent ; l'import `import Bouton from './Bouton'` charge automatiquement la bonne version. Même mécanisme avec `.native.tsx` (mobile) / `.web.tsx` (web, si vous ciblez aussi le web via Expo). Utile pour un composant dont l'implémentation diffère vraiment (sélecteur de date, menu contextuel).

### 3.3 Zones sûres (*safe areas*)

Encoches, îlot dynamique, coins arrondis et barres système masquent une partie de l'écran. Recommandation : utiliser **`react-native-safe-area-context`**, inclus dans Expo.

```tsx
import { SafeAreaProvider, SafeAreaView, useSafeAreaInsets } from 'react-native-safe-area-context';

function Ecran() {
  const insets = useSafeAreaInsets();
  return <View style={{ paddingTop: insets.top, paddingBottom: insets.bottom }}>{/* ... */}</View>;
}
```

Le composant `SafeAreaView` fourni directement par `react-native` ne couvre qu'iOS et est déprécié ; préférez la bibliothèque dédiée, qui fonctionne sur les deux plateformes. Les bibliothèques de navigation gèrent déjà une partie des marges automatiquement.

### 3.4 Barre d'état et clavier

- **`StatusBar`** (ou `expo-status-bar`) : couleur et style (clair/sombre) de la barre d'état.
- **`KeyboardAvoidingView`** : comportement `padding` (iOS) ou `height` (Android) pour dégager les champs. Des bibliothèques comme `react-native-keyboard-controller` offrent un comportement plus cohérent entre plateformes.
- **Mode bord à bord Android** (*edge-to-edge*) : l'application s'affiche sous la barre d'état et la barre de gestes. Il est imposé par les versions récentes d'Android et toujours actif dans les projets Expo récents : la gestion des zones sûres (section 3.3) n'est donc pas optionnelle sur Android.

## 4. Design responsive

### 4.1 Connaître les dimensions

```tsx
import { useWindowDimensions } from 'react-native';

function Grille() {
  const { width } = useWindowDimensions();   // se met à jour à la rotation ou au redimensionnement
  const colonnes = width >= 768 ? 3 : 2;
  // ...
}
```

Préférer **`useWindowDimensions`** (réactif) à `Dimensions.get('window')` (valeur ponctuelle, qui ne suit pas les changements d'orientation si on la met en cache).

### 4.2 Stratégies d'adaptation

- **Flexbox et pourcentages** d'abord : la plupart des mises en page se débrouillent seules.
- **Points de rupture** : changer le nombre de colonnes, passer d'une navigation par onglets à un panneau latéral sur tablette, afficher un maître/détail.
- **`aspectRatio`** pour les médias.
- **`PixelRatio`** pour des cas précis (alignement au pixel, taille de police).
- **Mise à l'échelle des polices** : respecter les réglages d'accessibilité du système (les textes s'agrandissent par défaut). Tester jusqu'au plus grand réglage ; `maxFontSizeMultiplier` limite l'agrandissement sur les éléments fragiles, avec parcimonie.
- **Orientation** : verrouillage éventuel dans `app.json` (`orientation`) ou prise en charge des deux.
- **Appareils pliables et multi-fenêtres** : ne jamais supposer une taille d'écran fixe.

### 4.3 Internationalisation et sens de lecture (RTL)

**Détecter la langue.** `expo-localization` fournit les langues préférées de l'utilisateur (`getLocales()`), sa région, son fuseau horaire et le sens de lecture de sa langue.

**Traduire.** Le duo **i18next + react-i18next** est le plus répandu :

```ts
// i18n.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import { getLocales } from 'expo-localization';
import fr from './locales/fr.json';
import ar from './locales/ar.json';

i18n.use(initReactI18next).init({
  resources: { fr: { translation: fr }, ar: { translation: ar } },
  lng: getLocales()[0]?.languageCode ?? 'fr',
  fallbackLng: 'fr',
  interpolation: { escapeValue: false },
});
```

```tsx
const { t } = useTranslation();
<Text>{t('taches.compteur', { count: taches.length })}</Text>
```

- **Pluriels** : clés suffixées selon les règles de chaque langue (`compteur_one`, `compteur_other` en français ; l'arabe utilise en plus `_zero`, `_two`, `_few` et `_many`).
- **Dates, nombres, devises** : `Intl.DateTimeFormat` et `Intl.NumberFormat` (pris en charge par Hermes) plutôt que des formats écrits à la main.
- **Textes hors code** : nom de l'application, textes de permission et fiche du store se traduisent aussi.

**Sens de lecture.** `I18nManager.isRTL` indique le sens courant. Utiliser les propriétés **logiques** (`marginStart`, `marginEnd`, `paddingStart`, `start`/`end`) plutôt que `Left`/`Right`, pour que la mise en page s'inverse automatiquement en arabe, et inverser les icônes directionnelles (flèche retour). Point déroutant : **changer de sens de lecture exige un redémarrage de l'application**. `I18nManager.forceRTL()` ne prend effet qu'au rechargement suivant ; on le combine avec `Updates.reloadAsync()` (`expo-updates`) quand l'utilisateur change de langue dans l'application. La prise en charge du RTL se déclare aussi dans la configuration de l'application (voir la documentation d'`expo-localization`). Tester dès le début avec l'arabe.

## 5. Thèmes clair et sombre

### 5.1 Détecter le thème

```tsx
import { useColorScheme } from 'react-native';
const schema = useColorScheme(); // 'light' | 'dark' | null
```

Pour que le thème suive le système, vérifier `userInterfaceStyle` dans `app.json` (`"automatic"`).

### 5.2 Architecture d'un thème

Éviter les couleurs en dur dans les composants. Définir des **jetons sémantiques** :

```ts
export const themes = {
  clair:  { fond: '#FFFFFF', texte: '#11181C', accent: '#0a7ea4', bordure: '#E5E7EB' },
  sombre: { fond: '#151718', texte: '#ECEDEE', accent: '#4fb3d9', bordure: '#2A2D2F' },
} as const;

export function useTheme() {
  return useColorScheme() === 'dark' ? themes.sombre : themes.clair;
}
```

Les composants consomment `useTheme()` ; changer de thème revient à changer la table. Prévoir aussi un choix manuel (clair/sombre/automatique) stocké dans les préférences.

### 5.3 Bibliothèques de style

| Approche | Principe | Remarque |
|---|---|---|
| **`StyleSheet` pur** | Standard, sans dépendance | Idéal pour apprendre et pour la majorité des projets |
| **NativeWind** | Classes utilitaires de type Tailwind | Productif pour les équipes venant du web ; ajoute une couche de compilation |
| **Styled Components / Emotion Native** | Styles en CSS-in-JS avec thèmes | Familier, léger surcoût d'exécution |
| **Unistyles, Restyle, Tamagui, Gluestack** | Systèmes de design et styles optimisés | À évaluer selon la taille du projet |

Le choix compte moins que la **cohérence** : un système de design avec jetons (couleurs, espacements, rayons, typographie) vaut mieux que cent valeurs dispersées.

### 5.4 Système d'espacement et de typographie

Définissez une échelle (par exemple 4, 8, 12, 16, 24, 32) et des variantes typographiques (titre, sous-titre, corps, légende), exposées par des composants (`<Texte variante="titre">`). Cela réduit les décisions ponctuelles et garantit un rendu homogène.

## 6. Exercice de synthèse

Construire un **écran de profil adaptatif** :

1. En-tête avec photo ronde (`borderRadius` = moitié de la taille), nom et bouton.
2. Liste d'informations en `row` avec icône, libellé et valeur.
3. Mise en page à une colonne sur téléphone, deux colonnes sur largeur ≥ 768.
4. Prise en charge des zones sûres, du mode sombre (jetons de thème) et du RTL (propriétés logiques).
5. Test avec la taille de police système au maximum.

## 7. Critères de réussite

- Je construis des mises en page avec Flexbox sans tâtonner (axe principal/secondaire, `flex`).
- Je gère zones sûres, clavier et barre d'état.
- Mon interface fonctionne en clair/sombre et se réorganise selon la largeur.
- Je n'utilise pas de couleurs ou espacements en dur dispersés dans le code.

## 8. Résumé

| À retenir | |
|---|---|
| Style | Objets JavaScript en camelCase, unités indépendantes de la densité, pas de cascade |
| Flexbox | Axe principal vertical par défaut ; `flex: 1` pour occuper l'espace disponible |
| Plateformes | `Platform.select`, fichiers `.ios`/`.android`, zones sûres avec `react-native-safe-area-context` |
| Responsive | `useWindowDimensions`, points de rupture, respect de la taille de police système |
| i18n et RTL | i18next et `expo-localization`, `Intl` pour les formats, propriétés logiques ; changer de sens exige un redémarrage |
| Thèmes | Jetons sémantiques, modes clair, sombre et automatique |
