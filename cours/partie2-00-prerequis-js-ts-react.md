# Étape 0 : Prérequis (JavaScript moderne, TypeScript et React)

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 à 2 semaines · **Partie 1 associée :** chapitre 3 (notion d'état)

React Native n'est pas un langage : c'est React appliqué au mobile. Toute difficulté en JavaScript ou en React se retrouve donc amplifiée dans une application mobile. Cette étape consolide les bases avant de toucher au moindre composant natif. Comptez une à deux semaines si vous partez de zéro, quelques jours si vous avez déjà une expérience web.

## 1. JavaScript moderne (ES6+)

### 1.1 Variables et portée

- `const` par défaut, `let` si la valeur doit être réassignée, `var` à éviter.
- La portée est celle du **bloc** pour `let`/`const`. Comprendre la différence avec `var` (portée de fonction, remontée de déclaration) évite des bugs classiques.
- `const` protège la **référence**, pas le contenu : un tableau ou un objet `const` reste modifiable. Cela compte beaucoup avec l'immuabilité de l'état (chapitre 3 de la partie 1).

### 1.2 Fonctions

```js
// Fonction fléchée : syntaxe courte, `this` hérité du contexte
const additionner = (a, b) => a + b;

// Paramètres par défaut et reste
const saluer = (nom = 'invité', ...titres) => `Bonjour ${titres.join(' ')} ${nom}`;
```

Notions à maîtriser : fonctions de première classe (passées en paramètre, retournées), **fermetures** (closures : une fonction se souvient des variables de son contexte de création), et fonctions d'ordre supérieur. Les fermetures sont au cœur des hooks React, et sont aussi la cause de bugs fréquents de « valeur périmée ».

### 1.3 Structures de données et opérateurs modernes

```js
const user = { nom: 'Sami', adresse: { ville: 'Tunis' }, roles: ['admin', 'dev'] };

const { nom, adresse: { ville } } = user;        // déstructuration d'objet
const [premier, ...autres] = user.roles;          // déstructuration de tableau
const copie = { ...user, nom: 'Leila' };          // opérateur de décomposition (copie superficielle)
const ville2 = user.adresse?.ville ?? 'inconnue'; // chaînage optionnel + coalescence des nuls
```

- **Copie superficielle vs profonde** : `{ ...obj }` ne copie que le premier niveau. Modifier un objet imbriqué dans la copie modifie l'original.
- `?.` évite les erreurs sur des valeurs absentes ; `??` ne remplace que `null`/`undefined` (contrairement à `||`, qui remplace aussi `0` et `''`).

### 1.4 Méthodes de tableaux

Ces méthodes sont omniprésentes dans le rendu des listes et la transformation des données :

| Méthode | Rôle | Exemple |
|---|---|---|
| `map` | Transformer chaque élément | `tasks.map(t => t.titre)` |
| `filter` | Garder certains éléments | `tasks.filter(t => !t.faite)` |
| `find` / `some` / `every` | Chercher / tester | `tasks.find(t => t.id === 3)` |
| `reduce` | Agréger en une valeur | `prix.reduce((s, p) => s + p, 0)` |
| `sort` | Trier (**modifie** le tableau) | `[...liste].sort(...)` |

Point d'attention : `sort`, `push`, `splice` **mutent** le tableau. Pour l'état, préférer `[...liste, nouveau]`, `filter`, `map`, ou `toSorted` quand il est disponible.

### 1.5 Asynchronisme

L'asynchronisme est central : réseau, stockage, capteurs, tout est asynchrone.

```js
async function chargerCommandes() {
  try {
    const reponse = await fetch('https://api.exemple.com/commandes');
    if (!reponse.ok) throw new Error(`HTTP ${reponse.status}`);
    return await reponse.json();
  } catch (erreur) {
    console.error('Échec du chargement', erreur);
    throw erreur;
  }
}
```

À comprendre :

- **Promesses** : états *pending*, *fulfilled*, *rejected* ; `Promise.all` (en parallèle, échoue si une échoue) et `Promise.allSettled`.
- **async/await** : sucre syntaxique sur les promesses ; ne pas oublier `await`, ni de gérer les erreurs avec `try/catch`.
- **Boucle d'événements** : JavaScript est mono-thread ; un calcul long bloque tout (point crucial en React Native, voir étape 7).
- Annulation avec `AbortController` pour les requêtes devenues inutiles.

### 1.6 Modules

`import`/`export` (modules ES) structurent le code : exports nommés vs export par défaut, imports relatifs vs paquets. Comprendre la résolution des modules aide à diagnostiquer les erreurs « module introuvable » fréquentes lors de l'ajout de bibliothèques.

## 2. TypeScript

TypeScript ajoute un système de types statique à JavaScript. Dans un projet mobile, où une erreur découverte en production implique une publication sur les stores, détecter les erreurs à la compilation est très précieux.

### 2.1 Les bases

```ts
type Statut = 'a_faire' | 'en_cours' | 'terminee';   // union de littéraux

interface Tache {
  id: string;
  titre: string;
  statut: Statut;
  echeance?: Date;          // propriété optionnelle
}

function terminer(tache: Tache): Tache {
  return { ...tache, statut: 'terminee' };
}
```

Notions à acquérir :

- **Types primitifs**, tableaux (`string[]`), tuples, objets (`interface` / `type`).
- **Unions et intersections**, **littéraux** (très utiles pour les statuts et les noms d'écrans).
- **Génériques** (`Array<T>`, `Promise<T>`) : écrire des fonctions et composants réutilisables typés.
- **Inférence** : ne pas annoter ce que TypeScript déduit seul.
- **Rétrécissement de type** (*narrowing*) avec `typeof`, `in`, ou des unions discriminées.
- **Types utilitaires** : `Partial<T>`, `Pick<T, K>`, `Omit<T, K>`, `Record<K, V>`, `ReturnType<T>`.

### 2.2 Configuration et rigueur

Activer `"strict": true` dans `tsconfig.json` dès le départ. Les projets Expo récents sont créés avec TypeScript et un mode strict recommandé. Éviter `any` : préférer `unknown` puis rétrécir. Le typage apporte aussi l'**autocomplétion** et une navigation de code bien plus fiable.

### 2.3 Typer les données externes

Les types disparaissent à l'exécution : une réponse d'API n'est pas vérifiée par TypeScript. Pour les données externes, valider avec une bibliothèque de schémas (Zod, Valibot) et en dériver le type, plutôt que de « croire » la forme des données.

## 3. React : les fondamentaux

### 3.1 Composants et JSX

Un composant est une **fonction qui retourne de l'interface** à partir de ses entrées (props) et de son état.

```tsx
type Props = { titre: string; terminee: boolean; onBasculer: () => void };

function LigneTache({ titre, terminee, onBasculer }: Props) {
  return (
    <Pressable onPress={onBasculer}>
      <Text style={{ textDecorationLine: terminee ? 'line-through' : 'none' }}>
        {titre}
      </Text>
    </Pressable>
  );
}
```

Le **JSX** ressemble à du HTML mais est du JavaScript : accolades pour les expressions, `className` en web (ici `style`), un seul élément racine (ou fragment `<>...</>`), composants en `PascalCase`.

### 3.2 Props et état

- **Props** : données entrantes, **en lecture seule**. Un composant ne modifie jamais ses props.
- **État** (`useState`) : mémoire locale du composant ; sa modification déclenche un nouveau rendu.

```tsx
const [compteur, setCompteur] = useState(0);
setCompteur(c => c + 1);   // forme fonctionnelle : à utiliser quand le nouvel état dépend de l'ancien
```

Principe fondateur : **l'interface est une fonction de l'état**. On décrit ce qu'on veut voir pour un état donné, React s'occupe de la mise à jour.

### 3.3 Rendu conditionnel et listes

```tsx
{chargement ? <ActivityIndicator /> : <Liste donnees={taches} />}
{erreur && <MessageErreur texte={erreur} />}

{taches.map(t => <LigneTache key={t.id} {...t} />)}
```

- Le **`key`** doit être **stable et unique** parmi les frères (un identifiant, pas l'index si la liste peut être réordonnée). Il permet à React d'identifier chaque élément entre deux rendus.
- Attention au piège `{liste.length && <X />}` : si la longueur vaut `0`, React affiche `0`. Préférer `{liste.length > 0 && ...}`.

### 3.4 Cycle de rendu

Comprendre quand React redessine un composant : quand son **état** change, quand ses **props** changent, ou quand son **parent** se redessine. Un rendu est un calcul (appeler la fonction composant), pas forcément une modification de l'écran : React compare l'ancien et le nouveau résultat (réconciliation) et ne met à jour que la différence.

Règle de pureté : le corps d'un composant doit être **sans effet de bord** (pas d'appel réseau, pas de modification de variable externe pendant le rendu). Les effets se placent dans `useEffect` ou dans les gestionnaires d'événements.

### 3.5 Aperçu des hooks

Cette étape ne fait que les introduire ; l'étape 4 les approfondit.

- `useState`, `useEffect`, `useRef`, `useContext`.
- **Règles des hooks** : les appeler uniquement au niveau racine du composant (jamais dans une condition ou une boucle), et uniquement dans des composants ou hooks personnalisés.

## 4. Outils du quotidien

- **Node.js** en version LTS récente (22 ou plus : les projets Expo récents l'exigent) et un gestionnaire de paquets (`npm`, `yarn`, `pnpm` ou `bun`).
- **Git** : branches, commits, résolution de conflits. Indispensable pour tout travail d'équipe.
- **Éditeur** : VS Code avec les extensions ESLint, Prettier et TypeScript.
- **Terminal** : naviguer, lancer des scripts, lire les messages d'erreur.
- **Lire une erreur** : trace d'appels (*stack trace*), numéro de ligne, message. Une grande part de l'apprentissage consiste à apprendre à les lire plutôt qu'à les copier à l'aveugle.

## 5. Exercices recommandés

1. **JavaScript** : écrire des fonctions qui filtrent, trient et regroupent une liste de tâches en utilisant uniquement `map`, `filter`, `reduce`, sans muter l'original.
2. **Asynchrone** : appeler une API publique (par exemple une API de test JSON), gérer le chargement, le succès et l'erreur, avec `async/await`.
3. **TypeScript** : typer entièrement les exercices précédents en mode strict, sans `any`.
4. **React (web, avec Vite ou l'éditeur en ligne)** : construire une liste de tâches avec ajout, suppression et filtre, en n'utilisant que `useState`.

## 6. Critères de réussite avant de passer à l'étape 1

- Je sais expliquer la différence entre mutation et copie, et pourquoi elle compte pour l'état.
- Je sais utiliser `async/await` avec gestion d'erreur sans aide.
- Je lis un message d'erreur TypeScript et je sais le corriger.
- Je construis seul un composant avec props, état, liste avec `key` et rendu conditionnel.

## 7. Ressources conseillées

- La documentation officielle de React (react.dev), ses tutoriels interactifs et sa section « Penser en React ».
- Le site javascript.info pour un JavaScript moderne complet.
- Le manuel officiel de TypeScript (typescriptlang.org/docs).

## 8. Résumé

| À retenir | |
|---|---|
| JavaScript | `const` par défaut, méthodes de tableaux sans mutation, `async/await` avec gestion d'erreur |
| TypeScript | Mode strict, unions de littéraux, génériques ; valider les données externes avec Zod |
| React | L'interface est une fonction de l'état ; props en lecture seule ; `key` stable dans les listes |
| Rendu | Composants purs ; effets dans `useEffect` ou dans les gestionnaires d'événements |
| Outils | Node 22 ou plus, Git, VS Code avec ESLint et Prettier ; savoir lire une erreur |
