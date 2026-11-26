# Étape 3 : Navigation

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 semaine · **Partie 1 associée :** chapitres 2 (navigation) et 4 (authentification)

Une application réelle comporte de nombreux écrans reliés entre eux. React Native n'intègre pas de système de navigation : on utilise une bibliothèque. Les deux approches dominantes aujourd'hui sont **React Navigation** (navigation déclarée en code) et **Expo Router** (navigation fondée sur les fichiers, construite au-dessus de React Navigation). Cette étape présente les concepts, puis les deux outils.

## 1. Les concepts de navigation mobile

Rappel des patterns (voir chapitre 2 de la partie 1) et de leur traduction :

| Pattern | Rôle | Comportement attendu |
|---|---|---|
| **Pile (stack)** | Parcours hiérarchique | Pousser un écran, revenir en arrière (bouton, geste, bouton matériel Android) |
| **Onglets (tabs)** | Destinations principales de même niveau | Chaque onglet conserve son état |
| **Tiroir (drawer)** | Menu latéral | Nombreuses destinations secondaires |
| **Modale** | Tâche ponctuelle | Se présente par-dessus, se ferme |

Deux idées fondamentales :

1. **Un navigateur est un composant** qui contient des écrans et gère un historique.
2. **Les navigateurs s'imbriquent** : typiquement des onglets à la racine, une pile dans chaque onglet, et une modale au-dessus de l'ensemble. Il faut raisonner en **arbre de navigation**.

Un écran navigué n'est **pas démonté** quand on en pousse un autre par-dessus (dans une pile, l'écran précédent reste en mémoire) ; de même, les onglets restent montés. Cela a un impact sur les effets (`useEffect`) : un écran peut rester « vivant » sans être visible, d'où le besoin de hooks sensibles au focus.

## 2. React Navigation

### 2.1 Installation et configuration de base

Dans un projet Expo : `npx expo install @react-navigation/native @react-navigation/native-stack react-native-screens react-native-safe-area-context`. Le conteneur racine `NavigationContainer` porte l'état de navigation.

```tsx
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

type RootStackParamList = {
  Accueil: undefined;
  Detail: { id: string; titre?: string };
};

const Stack = createNativeStackNavigator<RootStackParamList>();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Accueil">
        <Stack.Screen name="Accueil" component={EcranAccueil} options={{ title: 'Tâches' }} />
        <Stack.Screen name="Detail" component={EcranDetail} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

### 2.2 Naviguer et passer des paramètres

```tsx
import type { NativeStackScreenProps } from '@react-navigation/native-stack';

type Props = NativeStackScreenProps<RootStackParamList, 'Accueil'>;

function EcranAccueil({ navigation }: Props) {
  return (
    <Button
      title="Voir le détail"
      onPress={() => navigation.navigate('Detail', { id: '42' })}
    />
  );
}

function EcranDetail({ route, navigation }: NativeStackScreenProps<RootStackParamList, 'Detail'>) {
  const { id } = route.params;
  // navigation.goBack(), navigation.push(...), navigation.popToTop(), navigation.replace(...)
}
```

Notions à connaître :

- **`navigate`** (va vers l'écran, ne l'empile pas deux fois s'il est déjà présent), **`push`** (empile toujours), **`goBack`**, **`replace`**, **`reset`**.
- **Typage des paramètres** (`ParamList`) : TypeScript signale une route inexistante ou un paramètre manquant.
- **Paramètres : seulement des données légères et sérialisables** (identifiants), pas des objets volumineux ni des fonctions. Charger la donnée dans l'écran cible à partir de l'identifiant.
- **Hooks** : `useNavigation()`, `useRoute()`, `useFocusEffect()` (exécuter un effet quand l'écran prend le focus), `useIsFocused()`.

### 2.3 Les types de navigateurs

- **Stack natif** (`@react-navigation/native-stack`) : utilise les contrôleurs natifs (`UINavigationController`, `Fragment`), meilleur rendu et performances.
- **Onglets du bas** (`@react-navigation/bottom-tabs`) : barre d'onglets avec icônes, badges.
- **Tiroir** (`@react-navigation/drawer`) : nécessite Gesture Handler et Reanimated.
- **Onglets du haut** (`material-top-tabs`) : défilement horizontal entre sections.

### 2.4 Imbrication

```tsx
function Onglets() {
  return (
    <Tab.Navigator>
      <Tab.Screen name="AccueilTab" component={PileAccueil} options={{ title: 'Accueil' }} />
      <Tab.Screen name="ProfilTab" component={PileProfil} options={{ title: 'Profil' }} />
    </Tab.Navigator>
  );
}
```

Le navigateur racine contient `Onglets` ; chaque onglet contient sa propre pile. Naviguer vers un écran d'un navigateur imbriqué se fait avec `navigation.navigate('ProfilTab', { screen: 'Reglages' })`. Conserver un arbre **peu profond** facilite la compréhension et le débogage.

### 2.5 Personnalisation

- **En-têtes** : titre, boutons gauche/droite, en-tête masqué ou transparent (`options`).
- **Thèmes** : `ThemeProvider`/`theme` pour harmoniser avec le mode sombre.
- **Animations de transition** adaptées à la plateforme.
- **Modales** : `presentation: 'modal'` ou `'transparentModal'`.
- **Gestes** : geste de retour iOS activé par défaut ; possibilité de le désactiver sur un écran (formulaire non enregistré).
- **Prévenir un retour accidentel** : `usePreventRemove`/`beforeRemove` pour confirmer l'abandon d'une saisie.

## 3. Expo Router

### 3.1 Principe

Expo Router déduit la navigation de l'**arborescence du dossier `app/`**, comme les routes d'un framework web (Next.js). Chaque fichier est un écran, chaque dossier un segment d'URL. C'est l'option recommandée par Expo pour les nouveaux projets, et elle tire naturellement parti des **liens profonds** et du web.

```
app/
  _layout.tsx              ← navigateur racine (pile)
  (tabs)/
    _layout.tsx            ← onglets
    index.tsx              ← onglet « Accueil »      → /
    profil.tsx             ← onglet « Profil »       → /profil
  taches/
    [id].tsx               ← route dynamique         → /taches/42
  modal.tsx                ← écran modal
  +not-found.tsx           ← page « introuvable »
```

Conventions : `_layout.tsx` définit le navigateur d'un dossier ; `(groupe)` regroupe des routes sans ajouter de segment d'URL ; `[param]` crée une route dynamique ; `index` est la route par défaut d'un dossier ; `+not-found` gère les URL inconnues.

### 3.2 Navigation et paramètres

```tsx
import { Link, router, useLocalSearchParams } from 'expo-router';

<Link href="/taches/42">Ouvrir</Link>
<Link href={{ pathname: '/taches/[id]', params: { id: '42' } }}>Ouvrir</Link>

router.push('/taches/42');
router.replace('/connexion');
router.back();

// Dans app/taches/[id].tsx
const { id } = useLocalSearchParams<{ id: string }>();
```

Les **routes typées** (option `typedRoutes`) génèrent des types TypeScript pour les chemins : une faute de frappe dans un lien devient une erreur de compilation.

### 3.3 Layouts

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen name="modal" options={{ presentation: 'modal', title: 'Nouveau' }} />
    </Stack>
  );
}
```

Les layouts permettent d'envelopper les écrans dans des fournisseurs de contexte (thème, session, données) et de définir le navigateur d'une section.

### 3.4 Choisir entre les deux

| Critère | React Navigation seule | Expo Router |
|---|---|---|
| Philosophie | Configuration en code | Convention par fichiers |
| Liens profonds | À configurer (`linking`) | Automatiques |
| Web | Possible, plus manuel | Natif, mêmes routes |
| Courbe d'apprentissage | Concepts explicites, très flexible | Rapide si on connaît le routage web |
| Projet existant | Souvent déjà en place | Migration possible mais à planifier |

Les deux reposent sur les mêmes principes : la maîtrise des concepts de React Navigation sert dans les deux cas.

## 4. Flux d'authentification

Cas d'usage incontournable : montrer la connexion si l'utilisateur n'est pas authentifié, l'application sinon.

### 4.1 Principe : deux groupes d'écrans exclusifs

```tsx
// React Navigation : on rend des écrans différents selon l'état de session
<Stack.Navigator>
  {session ? (
    <Stack.Screen name="Accueil" component={Accueil} />
  ) : (
    <>
      <Stack.Screen name="Connexion" component={Connexion} />
      <Stack.Screen name="Inscription" component={Inscription} />
    </>
  )}
</Stack.Navigator>
```

Lorsque `session` change, React Navigation affiche automatiquement le bon groupe, **sans navigation manuelle** et sans que l'utilisateur puisse « revenir » à l'écran de connexion avec le bouton retour. Avec Expo Router, on utilise `Stack.Protected` (ou une redirection dans le layout) selon l'état de session, avec des groupes `(auth)` et `(app)`.

### 4.2 Points d'attention

- **État de chargement initial** : au démarrage, lire le jeton dans le stockage sécurisé prend un instant ; afficher l'écran de lancement (`expo-splash-screen`) jusqu'à savoir si la session existe, afin d'éviter un clignotement de l'écran de connexion.
- **Source de vérité** : l'état de session vit dans un contexte ou un magasin global (étape 4), consommé par le navigateur racine.
- **Déconnexion** : vider le jeton, les caches et réinitialiser la navigation.
- **Jeton expiré** : interception d'une réponse `401`, tentative de rafraîchissement, sinon retour à la connexion.

### 4.3 Implémenter la connexion

**Identifiant et mot de passe.** L'API renvoie un jeton d'accès (courte durée) et un jeton de rafraîchissement. Le jeton de rafraîchissement se stocke avec `expo-secure-store`, jamais avec AsyncStorage ; le jeton d'accès peut rester en mémoire.

**Connexion déléguée (OAuth 2.0 / OpenID Connect).** Pour un fournisseur d'identité d'entreprise (Microsoft Entra ID, Keycloak…) ou social (Google), on utilise sur mobile le flux **Authorization Code avec PKCE** dans le **navigateur système**, jamais dans une WebView. Avec Expo, `expo-auth-session` et `expo-web-browser` s'en chargent :

```tsx
import * as AuthSession from 'expo-auth-session';
import * as WebBrowser from 'expo-web-browser';

WebBrowser.maybeCompleteAuthSession();

function useConnexion() {
  const decouverte = AuthSession.useAutoDiscovery('https://login.exemple.com/realms/neo');
  const [requete, reponse, lancer] = AuthSession.useAuthRequest(
    {
      clientId: 'app-mobile',
      redirectUri: AuthSession.makeRedirectUri({ scheme: 'monapp' }),
      scopes: ['openid', 'profile', 'offline_access'],
      usePKCE: true, // valeur par défaut
    },
    decouverte,
  );
  // lancer() ouvre le navigateur ; si reponse?.type === 'success', le code obtenu
  // s'échange contre des jetons (AuthSession.exchangeCodeAsync), idéalement via votre backend.
  return { prete: !!requete, lancer, reponse };
}
```

Les fournisseurs sociaux proposent souvent un SDK natif plus fluide (`expo-apple-authentication`, bibliothèque Google Sign-In). Sur iOS, proposer une connexion sociale implique d'offrir aussi une option conforme aux exigences de confidentialité d'Apple (partie 1, chapitre 4).

**Rafraîchissement.** Un intercepteur de la couche réseau (étape 4) détecte la réponse `401`, appelle le point de rafraîchissement **une seule fois** même si plusieurs requêtes échouent en même temps (une promesse partagée), rejoue les requêtes en attente, et déconnecte proprement si le rafraîchissement échoue.

## 5. Liens profonds (*deep linking*)

Un lien profond ouvre l'application directement sur un écran précis (notification, e-mail, QR code, page web).

- **Schéma personnalisé** : `monapp://taches/42`, déclaré dans `app.json` (`scheme`).
- **Liens universels (iOS) / App Links (Android)** : `https://exemple.com/taches/42` ouvre l'application si elle est installée. Nécessitent un fichier de vérification hébergé sur le domaine (`apple-app-site-association`, `assetlinks.json`) et une configuration dans l'application.
- **React Navigation** : option `linking` avec `prefixes` et une table `config` associant chemins et écrans. **Expo Router** : automatique grâce à l'arborescence.
- **Cas à gérer** : utilisateur non connecté (mémoriser la destination, authentifier, rediriger), paramètres invalides, écran d'une version plus ancienne qui n'existe plus.
- **Sécurité** : valider les paramètres reçus ; ne jamais exécuter une action sensible sur la seule foi d'un lien.
- **Tester** : `npx uri-scheme open "monapp://taches/42" --ios` (ou `--android`), ou `adb shell am start`/`xcrun simctl openurl`.

## 6. Bonnes pratiques

1. **Typer les routes et paramètres** dès le départ.
2. **Passer des identifiants**, pas des objets entiers ; recharger les données dans l'écran.
3. **Un navigateur par responsabilité**, arbre peu profond, noms de routes explicites.
4. **Gérer le focus** : démarrer/arrêter les abonnements avec `useFocusEffect`.
5. **Préserver l'état** des onglets, et prévoir la perte de contexte (application tuée en arrière-plan : reconstruire l'écran à partir des paramètres).
6. **Respecter les conventions de plateforme** : bouton retour Android, geste de retour iOS.
7. **Accessibilité** : titres d'écran significatifs, focus déplacé correctement à la transition.
8. **Performance** : stack natif, écrans légers, `lazy` pour les onglets coûteux.

## 7. Exercice de synthèse

Étendre l'application de tâches :

1. Onglets « Tâches » et « Profil », chaque onglet avec sa pile.
2. Écran de détail d'une tâche avec route dynamique (`/taches/[id]`) et modale de création.
3. Flux d'authentification simulé : écrans de connexion/inscription affichés tant qu'aucune session n'existe.
4. Lien profond `monapp://taches/42` qui ouvre le détail (et passe par la connexion si besoin).
5. Confirmation avant de quitter un formulaire modifié.

## 8. Critères de réussite

- Je distingue pile, onglets, tiroir et modale, et je sais les imbriquer.
- Je navigue avec des paramètres typés et légers.
- J'implémente un flux d'authentification sans écran « fantôme » ni clignotement.
- Je configure et teste un lien profond de bout en bout.

## 9. Résumé

| À retenir | |
|---|---|
| Concepts | Pile, onglets, tiroir, modale ; navigateurs imbriqués en arbre peu profond |
| Outils | React Navigation (configuration en code) ou Expo Router (routes par fichiers) |
| Paramètres | Typés et légers (identifiants) ; les données se rechargent dans l'écran |
| Authentification | Groupes d'écrans exclusifs selon la session ; OAuth avec PKCE dans le navigateur système ; rafraîchissement unique du jeton |
| Liens profonds | Liens universels et App Links, cas de l'utilisateur non connecté, validation des paramètres |
