# Étape 6 : Animations et interactions

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 semaine · **Partie 1 associée :** chapitres 2 (interface) et 6 (performance)

Une animation bien conçue n'est pas décorative : elle guide l'attention, explique un changement d'état et donne le sentiment d'une application réactive. Mal faite, elle fait saccader l'interface et vide la batterie. Cette étape présente les outils d'animation de React Native, du plus simple au plus avancé, et les principes qui permettent de rester fluide (voir le chapitre 6 de la partie 1 sur la performance).

## 1. Principes d'animation mobile

### 1.1 Pourquoi animer ?

- **Feedback** : confirmer qu'un appui a été pris en compte (bouton qui s'enfonce, case qui se coche).
- **Continuité** : montrer d'où vient un élément et où il va (transition entre écrans, ouverture d'une carte).
- **Hiérarchie et attention** : faire apparaître un message d'erreur, mettre en évidence un changement.
- **Perception de la vitesse** : un squelette de chargement animé ou une transition douce rend l'attente plus supportable.

### 1.2 Règles de conception

- **Courtes** : généralement entre 150 et 400 ms ; au-delà, l'interface paraît lente.
- **Naturelles** : courbes d'accélération (*easing*) ou ressorts physiques plutôt qu'un mouvement linéaire.
- **Utiles et sobres** : chaque animation doit servir un but. Éviter les effets gratuits qui se répètent à chaque usage.
- **Interruptibles** : l'utilisateur doit pouvoir agir pendant une animation sans attendre sa fin.
- **Accessibles** : respecter le réglage système « réduire les animations » (`AccessibilityInfo.isReduceMotionEnabled`, ou `useReducedMotion` dans Reanimated) et ne jamais faire reposer l'information uniquement sur le mouvement.

### 1.3 Le défi technique : le thread JavaScript

Rappel : l'interface est dessinée par le **fil UI natif**, tandis que votre logique tourne sur le **fil JavaScript**. Une animation pilotée image par image depuis JavaScript dépend d'un fil qui peut être occupé (requête, calcul, rendu React) et produit des saccades. La règle d'or : **faire exécuter l'animation par le fil UI** autant que possible. Chaque outil ci-dessous répond différemment à cette contrainte.

## 2. Les outils intégrés à React Native

### 2.1 `LayoutAnimation`

Anime automatiquement les **changements de mise en page** (ajout, suppression, déplacement d'éléments) entre deux rendus.

```tsx
import { LayoutAnimation } from 'react-native';

function basculer() {
  LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
  setOuvert(o => !o);   // le changement d'état qui modifie la mise en page sera animé
}
```

Très simple, idéal pour déplier une section ou animer l'ajout d'un élément de liste. Les anciens tutoriels appellent `UIManager.setLayoutAnimationEnabledExperimental` sur Android : avec la nouvelle architecture, cet appel est inutile. **Limites** : peu de contrôle fin, comportement variable selon les plateformes, ne convient pas aux animations complexes ou pilotées par un geste.

### 2.2 L'API `Animated`

API historique, déclarative, qui anime des **valeurs** (`Animated.Value`) liées aux propriétés de style.

```tsx
import { Animated, Easing } from 'react-native';
import { useRef, useEffect } from 'react';

function Apparition({ children }: { children: React.ReactNode }) {
  const opacite = useRef(new Animated.Value(0)).current;
  const decalage = useRef(new Animated.Value(20)).current;

  useEffect(() => {
    Animated.parallel([
      Animated.timing(opacite, { toValue: 1, duration: 300, easing: Easing.out(Easing.quad), useNativeDriver: true }),
      Animated.spring(decalage, { toValue: 0, useNativeDriver: true }),
    ]).start();
  }, []);

  return (
    <Animated.View style={{ opacity: opacite, transform: [{ translateY: decalage }] }}>
      {children}
    </Animated.View>
  );
}
```

Concepts clés :

- **`Animated.timing`** (durée et courbe), **`Animated.spring`** (ressort physique), **`Animated.decay`** (inertie).
- **Composition** : `parallel`, `sequence`, `stagger`, `loop`.
- **Interpolation** : `valeur.interpolate({ inputRange, outputRange })` pour convertir une valeur en couleur, rotation, échelle, etc.
- **Composants animés** : `Animated.View`, `Animated.Text`, `Animated.Image`, `Animated.ScrollView`, `Animated.FlatList`.
- **`useNativeDriver: true`** : déporte l'animation sur le **fil natif**. Fortement recommandé, mais limité aux propriétés **non liées à la mise en page** (`opacity`, `transform`) ; il ne gère pas `width`, `height`, `margin`, etc.

`Animated` convient aux animations simples, mais devient vite limité pour les gestes continus et les interactions complexes. C'est là qu'intervient Reanimated.

## 3. React Native Reanimated

### 3.1 Pourquoi Reanimated ?

**Reanimated** est la bibliothèque de référence (incluse dans les projets Expo récents). Son principe : exécuter la **logique d'animation sur le fil UI**, via des fonctions appelées **worklets**, ce qui garantit la fluidité même lorsque le fil JavaScript est chargé. Elle offre aussi des animations de mise en page, d'entrée et de sortie, et un lien étroit avec les gestes.

### 3.2 Valeurs partagées et styles animés

```tsx
import Animated, { useSharedValue, useAnimatedStyle, withSpring, withTiming } from 'react-native-reanimated';
import { Pressable } from 'react-native';

function BoutonRebondissant() {
  const echelle = useSharedValue(1);

  const styleAnime = useAnimatedStyle(() => ({
    transform: [{ scale: echelle.value }],
  }));

  return (
    <Pressable
      onPressIn={() => { echelle.value = withSpring(0.92); }}
      onPressOut={() => { echelle.value = withSpring(1); }}
    >
      <Animated.View style={[styles.bouton, styleAnime]}>
        <Text>Appuyer</Text>
      </Animated.View>
    </Pressable>
  );
}
```

Notions essentielles :

- **`useSharedValue`** : valeur partagée entre les fils JS et UI ; on la lit et l'écrit via `.value`. Sa modification **ne redessine pas** le composant React : elle met à jour directement le style natif.
- **`useAnimatedStyle`** : fonction (worklet) qui calcule le style à partir des valeurs partagées. Elle s'exécute sur le fil UI.
- **Animations** : `withTiming` (durée, courbe), `withSpring` (ressort), `withDecay` (inertie), `withDelay`, `withRepeat`, `withSequence`.
- **`interpolate`** et **`interpolateColor`** : convertir une valeur en une autre plage (position → opacité, progression → couleur).
- **`scheduleOnRN`** (importé depuis `react-native-worklets`) : appeler une fonction JavaScript depuis un worklet, par exemple pour naviguer à la fin d'une animation ; et inversement **`scheduleOnUI`**. Dans Reanimated 4, elles remplacent `runOnJS` et `runOnUI`, dépréciées mais encore très présentes dans les exemples en ligne.
- **Réaction à une valeur** : `useAnimatedReaction`, `useDerivedValue`.

### 3.3 Animations d'entrée, de sortie et de mise en page

L'un des grands atouts de Reanimated : animer l'**apparition, la disparition et le déplacement** d'éléments de façon déclarative.

```tsx
import Animated, { FadeIn, FadeOut, LinearTransition } from 'react-native-reanimated';

<Animated.View entering={FadeIn.duration(250)} exiting={FadeOut} layout={LinearTransition}>
  <LigneTache {...tache} />
</Animated.View>
```

Appliquée aux éléments d'une liste, cette approche anime l'ajout, la suppression et le réordonnancement sans code supplémentaire.

### 3.4 Animations liées au défilement

```tsx
const decalageY = useSharedValue(0);

const gestionnaireDefilement = useAnimatedScrollHandler((e) => {
  decalageY.value = e.contentOffset.y;
});

const styleEntete = useAnimatedStyle(() => ({
  opacity: interpolate(decalageY.value, [0, 100], [1, 0], 'clamp'),
  height: interpolate(decalageY.value, [0, 100], [200, 60], 'clamp'),
}));

<Animated.ScrollView onScroll={gestionnaireDefilement} scrollEventThrottle={16}>…</Animated.ScrollView>
```

Cas d'usage : en-tête qui se réduit au défilement, effet de parallaxe, apparition progressive d'éléments.

### 3.5 Points d'attention

- **Reanimated 4** : il ne fonctionne qu'avec la nouvelle architecture et s'appuie sur la bibliothèque séparée `react-native-worklets`, d'où viennent désormais les fonctions de changement de fil. Il ajoute aussi une API d'animations et de transitions inspirée du CSS, pratique pour les cas simples. Se référer à la documentation de la version installée.
- **Configuration** : le plugin Babel (`react-native-worklets/plugin` depuis Reanimated 4) doit être en place ; `babel-preset-expo` s'en charge dans les projets Expo.
- **Worklets** : une fonction exécutée sur le fil UI ne peut pas appeler librement du code JavaScript ordinaire ; utiliser `scheduleOnRN` pour y revenir.
- **Performance** : éviter les calculs lourds dans un worklet, ne pas animer des propriétés qui provoquent un recalcul de mise en page à chaque image si on peut l'éviter (préférer `transform` et `opacity`).

## 4. Gestes avec Gesture Handler

### 4.1 Pourquoi un système de gestes dédié ?

Le système tactile intégré (`Pressable`, `PanResponder`) passe par JavaScript. **React Native Gesture Handler** reconnaît les gestes **côté natif**, avec une API déclarative, et se combine naturellement avec Reanimated pour que le geste pilote l'animation **sans repasser par le fil JavaScript**.

Il faut envelopper l'application dans `GestureHandlerRootView`.

### 4.2 Exemple : élément déplaçable avec retour en place

```tsx
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';

function Deplacable() {
  const x = useSharedValue(0);
  const y = useSharedValue(0);

  const glisser = Gesture.Pan()
    .onChange((e) => {
      x.value += e.changeX;
      y.value += e.changeY;
    })
    .onFinalize(() => {
      x.value = withSpring(0);
      y.value = withSpring(0);
    });

  const style = useAnimatedStyle(() => ({
    transform: [{ translateX: x.value }, { translateY: y.value }],
  }));

  return (
    <GestureDetector gesture={glisser}>
      <Animated.View style={[styles.carte, style]} />
    </GestureDetector>
  );
}
```

### 4.3 Les gestes disponibles et leur composition

- **`Tap`**, **`LongPress`**, **`Pan`** (glisser), **`Pinch`** (pincer), **`Rotation`**, **`Fling`** (balayage rapide), **`Hover`**.
- **Composition** : `Gesture.Simultaneous(...)` (plusieurs gestes en même temps, comme pincer et déplacer une image), `Gesture.Exclusive(...)` (le premier reconnu l'emporte), `Gesture.Race(...)`.
- **Relations avec le défilement** : un geste dans une liste peut entrer en conflit avec le défilement ; régler avec `activeOffsetX/Y`, `failOffsetX/Y` ou `simultaneousWithExternalGesture`.

### 4.4 Cas d'usage courants

- **Balayer pour supprimer ou archiver** une ligne de liste (composant `Swipeable`).
- **Feuille inférieure** déplaçable (`@gorhom/bottom-sheet`).
- **Zoom et déplacement d'image** (pincer, double appui).
- **Cartes empilées** à la manière de Tinder.
- **Tirer pour rafraîchir personnalisé**.
- **Réorganisation de liste par glisser-déposer**.

## 5. Autres outils d'animation

| Outil | Usage |
|---|---|
| **Lottie** (`lottie-react-native`) | Animations vectorielles créées par des designers (After Effects) : chargement, succès, onboarding |
| **Rive** | Animations interactives pilotées par des états |
| **React Native Skia** | Dessin 2D accéléré, graphismes personnalisés, effets (flou, ombres, shaders), graphiques avancés |
| **Moti** | API déclarative simplifiée au-dessus de Reanimated |
| **`react-native-svg`** | Graphiques vectoriels animables (jauges, icônes dynamiques) |
| **Transitions partagées** (*shared element transitions*) | Faire « voyager » un élément d'un écran à l'autre (support dans Reanimated et dans les navigateurs récents ; maturité à vérifier selon la version) |

## 6. Bonnes pratiques et performance

1. **Privilégier le fil UI** : Reanimated, `useNativeDriver`, Gesture Handler.
2. **Animer `transform` et `opacity`** : peu coûteux ; éviter d'animer `width`, `height`, `top`, `left` en continu lorsque ce n'est pas nécessaire.
3. **Éviter de redessiner les composants React** pendant l'animation : utiliser des valeurs partagées plutôt que l'état React.
4. **Limiter le nombre d'éléments animés simultanément**, surtout sur les appareils d'entrée de gamme.
5. **Mesurer** : activer le moniteur de performance, tester sur un appareil modeste et en version de production.
6. **Respecter la réduction des animations** demandée par l'utilisateur.
7. **Soigner les cas limites** : interruption d'une animation, rotation de l'écran, retour en arrière pendant une transition.
8. **Rester cohérent** : un même vocabulaire de durées et de courbes dans toute l'application, défini dans le système de design.
9. **Ne pas animer ce qui n'a pas besoin de l'être** : la sobriété est une qualité.

## 7. Exercice de synthèse

Enrichir l'application de tâches :

1. **Bouton avec retour tactile** : légère réduction d'échelle à l'appui (Reanimated).
2. **Ajout et suppression de tâches animés** (`entering`, `exiting`, `layout`).
3. **Balayer pour supprimer** une tâche avec révélation d'une action en arrière-plan.
4. **En-tête qui se réduit** au défilement de la liste.
5. **Animation Lottie** de succès à la fin de toutes les tâches.
6. **Respect de « réduire les animations »** : durées nulles ou transitions simples lorsque l'option est active.
7. Vérifier la fluidité sur un appareil réel d'entrée de gamme.

## 8. Critères de réussite

- Je sais choisir entre `LayoutAnimation`, `Animated` et Reanimated selon le besoin.
- Je comprends la différence entre fil JavaScript et fil UI et son impact sur la fluidité.
- Je construis un geste (glisser, balayer) qui pilote directement une animation.
- Mes animations sont sobres, interruptibles et respectent les préférences d'accessibilité.

## 9. Résumé

| À retenir | |
|---|---|
| Principes | Animations courtes, utiles, interruptibles, respectant « réduire les animations » |
| Fil UI | Exécuter l'animation hors du fil JavaScript (Reanimated, `useNativeDriver`) |
| Reanimated 4 | Valeurs partagées, styles animés, `entering`/`exiting`/`layout`, `scheduleOnRN` |
| Gestes | Gesture Handler ; un geste pilote directement l'animation |
| Performance | Animer `transform` et `opacity`, mesurer sur appareil modeste |
