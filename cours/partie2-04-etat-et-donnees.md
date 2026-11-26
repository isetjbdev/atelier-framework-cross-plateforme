# Étape 4 : État et données

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 à 2 semaines · **Partie 1 associée :** chapitres 3 (données et état) et 4 (réseau)

C'est l'étape la plus structurante : elle détermine la fiabilité et la maintenabilité de l'application. Elle couvre les hooks React, la gestion de l'état global, la récupération de données distantes avec mise en cache, la persistance locale et les formulaires. Elle met en pratique les principes du chapitre 3 de la partie 1.

## 1. Les hooks React en profondeur

### 1.1 `useState`

```tsx
const [taches, setTaches] = useState<Tache[]>([]);

setTaches(prev => [...prev, nouvelle]);                       // ajout
setTaches(prev => prev.map(t => t.id === id ? { ...t, faite: !t.faite } : t)); // modification
setTaches(prev => prev.filter(t => t.id !== id));             // suppression
```

- **Toujours produire une nouvelle valeur** (immuabilité) : modifier le tableau en place (`push`) n'est pas détecté.
- **Forme fonctionnelle** (`prev => ...`) quand le nouvel état dépend de l'ancien, car les mises à jour sont **groupées** et asynchrones ; `setCompteur(compteur + 1)` appelé deux fois de suite n'ajoute qu'un.
- **Initialisation paresseuse** pour une valeur coûteuse : `useState(() => calculerLourd())`.

### 1.2 `useEffect`

Un effet synchronise le composant avec un **système extérieur** (réseau, abonnement, minuteur, capteur).

```tsx
useEffect(() => {
  const abonnement = AppState.addEventListener('change', gererEtat);
  return () => abonnement.remove();         // nettoyage
}, []);                                      // tableau de dépendances
```

Règles essentielles :

- **Tableau de dépendances** : l'effet se réexécute quand une dépendance change ; `[]` = une fois au montage ; absence de tableau = à chaque rendu (rarement souhaité).
- **Fonction de nettoyage** : indispensable pour désinscrire écouteurs et minuteurs (sinon fuites mémoire, chapitre 6 de la partie 1).
- **Déclarer toutes les dépendances** ; la règle ESLint `react-hooks/exhaustive-deps` aide, ne pas la désactiver à la légère. Une dépendance oubliée produit une **valeur périmée** (fermeture sur d'anciennes données).
- **En développement, React peut exécuter un effet deux fois** (mode strict) pour révéler les nettoyages manquants : c'est voulu.
- **Ne pas utiliser un effet quand ce n'est pas nécessaire** : une valeur dérivée se calcule directement dans le rendu, une réaction à un clic se met dans le gestionnaire d'événement.

Pour un écran qui doit réagir à la prise de focus (navigation), utiliser `useFocusEffect` plutôt que `useEffect`.

### 1.3 `useRef`

Référence **mutable qui ne déclenche pas de rendu** : accéder à un composant (`inputRef.current?.focus()`), mémoriser une valeur entre rendus (identifiant de minuteur, valeur précédente). Ne pas s'en servir pour des données affichées à l'écran : utiliser l'état.

### 1.4 `useContext`

Partage une valeur à tout un sous-arbre sans la passer de parent en enfant (thème, session, langue).

```tsx
const SessionContext = createContext<Session | null>(null);

export function SessionProvider({ children }: { children: ReactNode }) {
  const [session, setSession] = useState<Session | null>(null);
  const valeur = useMemo(() => ({ session, setSession }), [session]);
  return <SessionContext.Provider value={valeur}>{children}</SessionContext.Provider>;
}

export const useSession = () => {
  const ctx = useContext(SessionContext);
  if (!ctx) throw new Error('useSession doit être utilisé dans SessionProvider');
  return ctx;
};
```

Limite : **tout consommateur se redessine quand la valeur du contexte change**. Idéal pour des données qui changent peu (thème, session) ; pas adapté à un état global qui bouge souvent.

### 1.5 `useMemo`, `useCallback`, `React.memo`

- **`useMemo`** : mémorise un **calcul** coûteux.
- **`useCallback`** : mémorise une **fonction** (référence stable) pour la passer à un enfant mémoïsé.
- **`React.memo`** : évite de redessiner un composant si ses props n'ont pas changé.

Ne pas en abuser : ces outils ont un coût et n'ont de sens qu'**après mesure**, sur les listes ou les composants lourds. Notez que le **React Compiler** (disponible dans les versions récentes et activable dans les projets Expo) automatise une grande partie de cette mémoïsation ; vérifiez son statut dans la documentation de votre version.

### 1.6 Hooks personnalisés

Un hook personnalisé est une fonction commençant par `use` qui **encapsule de la logique réutilisable** (état + effets).

```tsx
function useEtatReseau() {
  const [connecte, setConnecte] = useState(true);
  useEffect(() => {
    const desabonner = NetInfo.addEventListener(e => setConnecte(!!e.isConnected));
    return desabonner;
  }, []);
  return connecte;
}
```

C'est le mécanisme principal de réutilisation en React moderne : extraire la logique des écrans pour garder ceux-ci lisibles et testables.

## 2. Gestion d'état global

### 2.1 Quand en a-t-on besoin ?

Garder l'état **le plus local possible**. Un état global se justifie quand plusieurs écrans éloignés doivent le partager et le modifier (panier, utilisateur connecté, préférences, brouillon en cours). Si les données viennent d'un serveur, le bon outil est souvent une bibliothèque de **requêtes** (section 3) plutôt qu'un magasin global.

### 2.2 Context seul

Suffisant pour la session, le thème et la langue. Découper en plusieurs contextes, mémoriser la valeur (`useMemo`), et éviter d'y mettre un état fréquemment modifié.

### 2.3 Zustand (légèreté)

```ts
import { create } from 'zustand';

type PanierState = {
  lignes: Ligne[];
  ajouter: (l: Ligne) => void;
  vider: () => void;
};

export const usePanier = create<PanierState>((set) => ({
  lignes: [],
  ajouter: (l) => set((s) => ({ lignes: [...s.lignes, l] })),
  vider: () => set({ lignes: [] }),
}));

// Dans un composant : s'abonner uniquement à ce dont on a besoin
const nombre = usePanier((s) => s.lignes.length);
```

Avantages : API minimale, peu de code répétitif, **sélecteurs** qui limitent les redessins, middleware de persistance simple. Excellent choix par défaut pour une application de taille petite à moyenne.

### 2.4 Redux Toolkit (structure)

Redux Toolkit (RTK) apporte une architecture explicite : *store*, *slices* (état + réducteurs), actions, outils de débogage, et **RTK Query** pour les données distantes.

```ts
const panierSlice = createSlice({
  name: 'panier',
  initialState: { lignes: [] as Ligne[] },
  reducers: {
    ajouter: (state, action: PayloadAction<Ligne>) => { state.lignes.push(action.payload); }, // Immer gère l'immuabilité
    vider: (state) => { state.lignes = []; },
  },
});
```

Convient aux grandes équipes et applications complexes : prévisibilité, traçabilité des actions, écosystème mature. Plus de cérémonie que Zustand.

### 2.5 Guide de choix

D'autres bibliothèques existent (Jotai, MobX, XState pour les machines à états) : l'important est de choisir une approche et de s'y tenir.

| Besoin | Solution suggérée |
|---|---|
| État de formulaire, d'interface local | `useState` / `useReducer` |
| Thème, session, langue | Context |
| État global simple à moyen | Zustand |
| Grande application, équipe nombreuse, traçabilité | Redux Toolkit |
| Données venant d'une API | TanStack Query (ou RTK Query) |
| Flux complexe avec états et transitions | XState |

## 3. Données distantes

### 3.1 `fetch` et Axios

`fetch` est disponible nativement ; **Axios** ajoute intercepteurs, annulation, délais d'expiration. Quoi qu'il en soit, centraliser les appels dans une **couche de service** (un client configuré avec l'URL de base, les en-têtes, la gestion du jeton), et non dans les écrans.

```ts
export async function api<T>(chemin: string, init?: RequestInit): Promise<T> {
  const jeton = await lireJeton();
  const res = await fetch(`${BASE_URL}${chemin}`, {
    ...init,
    headers: { 'Content-Type': 'application/json', ...(jeton && { Authorization: `Bearer ${jeton}` }), ...init?.headers },
  });
  if (!res.ok) throw new ErreurApi(res.status, await res.text());
  return res.json() as Promise<T>;
}
```

Gérer ensemble : délais d'expiration, nouvelles tentatives, rafraîchissement de jeton sérialisé, annulation (chapitre 4 de la partie 1).

### 3.2 Le problème de l'état serveur

Écrire à la main `chargement / erreur / données` avec `useEffect` pose rapidement problème : doublons de requêtes, absence de cache, conditions de concurrence (une réponse ancienne écrase une plus récente), pas de rafraîchissement. Les données distantes ont des particularités propres : propriété partagée avec un serveur, possiblement périmées, asynchrones.

### 3.3 TanStack Query

```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function useTaches() {
  return useQuery({
    queryKey: ['taches'],
    queryFn: () => api<Tache[]>('/taches'),
    staleTime: 60_000,
  });
}

function useAjouterTache() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (t: NouvelleTache) => api<Tache>('/taches', { method: 'POST', body: JSON.stringify(t) }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['taches'] }),
  });
}

// Dans l'écran
const { data, isPending, isError, refetch, isRefetching } = useTaches();
```

Ce qu'apporte la bibliothèque :

- **Cache** par clé de requête, partagé entre écrans, déduplication des appels simultanés.
- **Revalidation** (stale-while-revalidate) : affichage immédiat du cache puis mise à jour ; rafraîchissement au retour au premier plan et à la reconnexion (à configurer avec `focusManager` et `onlineManager` sur mobile).
- **États** : `isPending`, `isError`, `isFetching`, `isRefetching`.
- **Mutations** avec invalidation du cache, **mises à jour optimistes** (afficher le résultat avant la confirmation, annuler en cas d'échec).
- **Pagination et défilement infini** (`useInfiniteQuery`).
- **Nouvelles tentatives** automatiques avec attente.
- **Mode hors ligne** : persistance du cache (`persistQueryClient` avec MMKV ou AsyncStorage) et file de mutations en pause tant que le réseau manque.

### 3.4 Organisation du code

Une structure éprouvée : `services/` (appels API typés), `hooks/` (hooks de requêtes comme `useTaches`), `types/` (modèles), écrans qui ne manipulent que des hooks. Valider les réponses avec **Zod** pour ne pas se fier à la forme des données.

## 4. Persistance locale

### 4.1 Les options

| Besoin | Outil | Remarques |
|---|---|---|
| Préférences, petits drapeaux | **AsyncStorage** | Asynchrone, simple, non chiffré, volumes modestes |
| Idem, plus rapide | **MMKV** (`react-native-mmkv`) | Synchrone, très performant ; nécessite un development build |
| Données structurées, requêtes | **SQLite** (`expo-sqlite`), **WatermelonDB**, **Realm** | Relations, grands volumes, hors ligne avancé |
| Secrets (jetons, clés) | **`expo-secure-store`** (Keychain / Keystore) | Chiffré par le système ; petites valeurs |
| Fichiers, images, documents | `expo-file-system` | Dossiers persistants vs cache |

### 4.2 Exemples

```ts
// Secrets : jamais dans AsyncStorage
import * as SecureStore from 'expo-secure-store';
await SecureStore.setItemAsync('jeton', valeur);
const jeton = await SecureStore.getItemAsync('jeton');

// Préférences
import AsyncStorage from '@react-native-async-storage/async-storage';
await AsyncStorage.setItem('theme', JSON.stringify('sombre'));
```

### 4.3 Persister un état global

Zustand propose un middleware `persist` qui sauvegarde et restaure automatiquement le magasin (avec un adaptateur AsyncStorage ou MMKV). Points d'attention : **hydratation asynchrone** (l'état initial n'est pas encore restauré au premier rendu : attendre l'hydratation avant d'afficher), **migrations de version** du format stocké, exclure les données sensibles.

### 4.4 Règles d'or

- **Secrets uniquement dans le stockage sécurisé**.
- **Versionner** le schéma des données persistées et prévoir des migrations.
- **Nettoyer** à la déconnexion.
- Ne pas supposer qu'un cache existe ou qu'il est à jour.

## 5. Formulaires

Les formulaires sont au cœur des applications métier. Les gérer champ par champ avec `useState` devient vite ingérable. La combinaison la plus répandue associe **React Hook Form** (état du formulaire, peu de rendus) et **Zod** (schéma de validation qui sert aussi de type).

```tsx
import { useForm, Controller } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({
  titre: z.string().min(3, 'Au moins 3 caractères'),
  description: z.string().max(500, '500 caractères maximum').optional(),
});
type Formulaire = z.infer<typeof schema>;

function FormTache({ onValider }: { onValider: (v: Formulaire) => Promise<void> }) {
  const { control, handleSubmit, formState: { errors, isSubmitting } } =
    useForm<Formulaire>({ resolver: zodResolver(schema), defaultValues: { titre: '' } });

  return (
    <View style={{ gap: 12 }}>
      <Controller
        control={control}
        name="titre"
        render={({ field: { value, onChange, onBlur } }) => (
          <TextInput value={value} onChangeText={onChange} onBlur={onBlur}
                     placeholder="Titre" accessibilityLabel="Titre" />
        )}
      />
      {errors.titre && <Text style={{ color: 'crimson' }}>{errors.titre.message}</Text>}
      <Button title="Enregistrer" disabled={isSubmitting} onPress={handleSubmit(onValider)} />
    </View>
  );
}
```

Bonnes pratiques :

- Un **même schéma Zod** pour valider le formulaire et typer les données (et, si possible, pour valider côté serveur).
- Afficher les erreurs **près du champ**, au bon moment : à la perte de focus ou à la soumission, pas à chaque frappe.
- Reporter les **erreurs du serveur** sur les champs concernés (`setError`), par exemple un identifiant déjà utilisé.
- Soigner le **clavier** : type adapté, `returnKeyType="next"` et passage au champ suivant (`ref.focus()`), autocomplétion (`autoComplete`, `textContentType`).
- Empêcher la **double soumission** (`isSubmitting`) et protéger les saisies longues (brouillon persisté, confirmation avant de quitter : étape 3).

## 6. Architecture d'ensemble et hors ligne

Une organisation cohérente pour une application de taille moyenne :

1. **État d'interface local** : `useState` / `useReducer`.
2. **État serveur** : TanStack Query (cache, revalidation, mutations).
3. **État global applicatif** (session, préférences, brouillons) : Zustand ou Context, persisté si besoin.
4. **Persistance** : stockage sécurisé pour les secrets, MMKV/AsyncStorage pour les préférences, SQLite pour les données structurées.

Pour le **hors ligne**, trois niveaux selon le besoin : afficher le dernier cache connu (lecture), placer les modifications en file d'attente (écriture différée), ou adopter une approche *offline-first* avec base locale et synchronisation. Détecter la connectivité avec `@react-native-community/netinfo`, informer l'utilisateur (« en attente d'envoi ») et utiliser des **identifiants générés côté client** et des opérations **idempotentes** (chapitre 3 de la partie 1).

## 7. Pièges fréquents

- **Valeur périmée** dans un effet ou un gestionnaire (dépendance oubliée).
- **Mutation directe** de l'état (`push`, `state.x = ...` hors Immer).
- **Tout mettre en global** ; ou dupliquer dans l'état une donnée dérivable ou déjà dans le cache de requêtes.
- **Effets sans nettoyage** (abonnements, minuteurs).
- **Mise à jour d'un composant démonté** et conditions de concurrence : annuler ou ignorer les réponses obsolètes.
- **Contexte trop large** provoquant des redessins en cascade.

## 8. Exercice de synthèse

Faire évoluer l'application de tâches vers une version connectée :

1. API de test (ou serveur simulé type JSON Server / MSW) exposant `GET/POST/PATCH/DELETE /taches`.
2. Couche de service typée, validation Zod, hooks `useTaches`, `useAjouterTache`.
3. Mise à jour optimiste du changement de statut avec retour arrière en cas d'erreur.
4. Cache persisté pour afficher les dernières tâches hors ligne, bannière « hors ligne ».
5. Session dans un contexte, jeton dans `expo-secure-store`, préférences de thème dans un magasin Zustand persisté.
6. Formulaire de création de tâche validé avec React Hook Form et Zod, avec affichage des erreurs du serveur sur les champs.

## 9. Critères de réussite

- Je maîtrise les hooks, leurs dépendances et leurs nettoyages.
- Je choisis le bon outil selon la nature de l'état (local, global, serveur, persistant).
- Mon écran gère chargement, erreur, vide et rafraîchissement sans code répétitif.
- Mes formulaires sont validés par un schéma partagé et affichent des erreurs claires.
- Mes secrets sont stockés de façon sécurisée et mes données persistées sont versionnées.

## 10. Résumé

| À retenir | |
|---|---|
| Hooks | Immuabilité, dépendances complètes, nettoyage des effets, hooks personnalisés |
| État global | Le plus local possible ; Context pour session et thème, Zustand ou Redux Toolkit au-delà |
| Données distantes | Couche de service typée et TanStack Query (cache, revalidation, mutations) |
| Persistance | Secrets dans `expo-secure-store`, préférences dans MMKV ou AsyncStorage, données structurées dans SQLite |
| Formulaires | React Hook Form et schéma Zod partagé ; erreurs affichées au bon moment |
