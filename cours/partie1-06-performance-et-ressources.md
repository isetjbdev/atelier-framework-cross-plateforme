# Chapitre 6 : Performance et ressources

> *Dernière mise à jour : novembre 2026.*

Sur mobile, les ressources sont comptées : processeur limité, mémoire partagée avec des dizaines d'autres applications, batterie finie, réseau capricieux. Une application lente ou gourmande est désinstallée. Ce chapitre présente les notions de performance à maîtriser, les outils pour la mesurer et les pratiques pour l'améliorer.

## 1. Pourquoi la performance est un enjeu produit

- **Perception** : en dessous d'environ 100 ms, une réaction semble instantanée ; au-delà d'une seconde, l'utilisateur perd le fil ; à plusieurs secondes, il abandonne.
- **Notes sur les stores** : lenteur, plantages et consommation de batterie sont parmi les premiers motifs de mauvaises notes.
- **Classement** : Google Play pénalise les applications qui plantent ou se figent trop souvent (indicateurs « Android vitals »).
- **Diversité du parc** : l'application tourne aussi sur des appareils d'entrée de gamme, anciens, avec peu de mémoire. Tester uniquement sur le dernier modèle haut de gamme est un biais classique.

> **Règle d'or : mesurer avant d'optimiser.** L'intuition sur les goulots d'étranglement est souvent fausse. On optimise ce que les mesures désignent, pas ce que l'on croit lent.

## 2. La fluidité de l'interface

### 2.1 Le budget de 16 ms

Les écrans rafraîchissent l'image 60 fois par seconde (parfois 90 ou 120 Hz). Chaque image doit donc être produite en **environ 16,6 ms** (8,3 ms à 120 Hz). Si le travail dépasse ce budget, des images sont sautées : c'est le **jank** (saccade), perceptible lors du défilement et des animations.

### 2.2 Fil principal et fils de travail

L'application possède un **fil principal (thread UI)** qui gère l'interface et les interactions. Règle absolue : **ne jamais le bloquer**. Y faire un calcul lourd, une lecture de fichier ou un appel réseau synchrone gèle l'application, voire déclenche un message « L'application ne répond pas » (ANR) sur Android.

À déporter vers des fils d'arrière-plan : accès réseau, lecture/écriture de disque, parsing de gros volumes JSON, traitement d'images, chiffrement, calculs.

Dans les frameworks cross-plateformes, il faut en plus comprendre **comment le code applicatif et l'interface sont répartis** entre fils (par exemple en React Native : fil JavaScript, fil UI, fils natifs). Un fil JavaScript saturé fige la logique et les réponses aux gestes même si l'interface native, elle, est libre.

### 2.3 Causes fréquentes de saccades

- **Listes** longues non virtualisées (toutes les lignes créées d'un coup).
- **Redessins excessifs** : un changement d'état provoque la reconstruction d'une grande partie de l'écran.
- **Mises en page complexes** et très imbriquées.
- **Images volumineuses** décodées sur le fil principal ou non redimensionnées.
- **Animations** exécutées côté logique plutôt que pilotées par le moteur natif.
- **Transparences, ombres et flous** coûteux sur les appareils modestes.

### 2.4 Remèdes courants

- **Virtualisation des listes** : ne créer que les éléments visibles, recycler les vues.
- **Mémoïsation** et découpage des composants pour limiter les redessins.
- **Pagination** et chargement progressif.
- **Animations natives** (exécutées hors du fil de la logique applicative).
- **Chargement paresseux** (*lazy loading*) des écrans et ressources.
- **Squelettes de chargement** : ne réduisent pas le temps réel, mais améliorent le temps **perçu**.

## 3. Temps de démarrage

Le démarrage est la première impression. On distingue :

- **Démarrage à froid** (processus à créer) : le plus lent, le plus critique.
- **Démarrage tiède** et **à chaud** : plus rapides.

Pistes d'amélioration :

- **Différer** toute initialisation non indispensable (analytics, SDK publicitaires, synchronisations) après l'affichage du premier écran.
- **Réduire la taille du code chargé au lancement** (découpage, chargement différé).
- **Écran de lancement** léger et immédiat, qui masque l'attente sans la prolonger.
- **Éviter les appels réseau bloquants** avant le premier affichage : afficher d'abord les données en cache.
- **Mesurer** le temps jusqu'au premier écran utile (*time to interactive*) sur des appareils d'entrée de gamme.

## 4. Mémoire

### 4.1 Contraintes

La mémoire est partagée et limitée. Quand elle manque, le système **tue les applications en arrière-plan**, parfois la vôtre au premier plan (erreur *Out Of Memory*). Les appareils bas de gamme disposent parfois de 2 à 3 Go au total, partagés avec le système et les autres applications.

### 4.2 Consommateurs principaux

- **Images** : une photo de 12 mégapixels décodée occupe environ 48 Mo en mémoire, indépendamment de son poids de fichier compressé. Charger une dizaine d'images pleine résolution dans une liste suffit à saturer l'application.
- **Listes** et caches non bornés.
- **Données en mémoire** conservées indéfiniment.
- **Objets non libérés** (fuites).

### 4.3 Fuites mémoire

Une **fuite** survient quand un objet n'est plus utile mais reste référencé, empêchant sa libération. Causes classiques :

- Écouteurs d'événements, abonnements ou minuteurs **jamais désinscrits** à la fermeture d'un écran.
- Références circulaires (en langages à comptage de références, comme Swift).
- Références à un écran ou contexte détruit conservées dans un objet de longue durée (singleton, cache global).
- Fermetures (*closures*) qui capturent plus que prévu.

Conséquences : consommation croissante au fil de l'usage, ralentissements, puis plantage. Les fuites sont insidieuses car invisibles en test court.

### 4.4 Bonnes pratiques

- **Redimensionner** les images au plus près de leur taille d'affichage, utiliser des miniatures et des formats efficaces.
- **Borner les caches** (taille maximale, politique d'éviction LRU).
- **Libérer** les ressources lors des événements de faible mémoire.
- **Nettoyer** abonnements, minuteurs et écouteurs à la destruction d'un écran.
- **Surveiller** l'évolution de la mémoire sur une session longue (aller-retour répété entre écrans).

## 5. Batterie et énergie

La batterie est une ressource que l'utilisateur surveille, avec des tableaux de bord système qui désignent les applications gourmandes.

**Principaux postes de consommation :**

| Poste | Pourquoi c'est coûteux |
|---|---|
| **Radio cellulaire et réseau** | Chaque réveil de la radio consomme ; plusieurs petites requêtes dispersées coûtent plus qu'un lot groupé |
| **GPS** | Capteur très gourmand en usage continu |
| **Écran** | Luminosité, animations constantes, vidéo |
| **Processeur** | Calculs en boucle, travail en arrière-plan |
| **Capteurs actifs** | Bluetooth, accéléromètre en continu |

**Pratiques :**

- **Regrouper** les requêtes réseau (*batching*) et éviter les interrogations périodiques fréquentes (polling) ; préférer les notifications push.
- **Utiliser les API de planification du système** (WorkManager sur Android, BackgroundTasks sur iOS) qui regroupent le travail et respectent l'état de la batterie.
- **Adapter** le comportement au mode économie d'énergie et à la charge.
- **Arrêter** localisation, capteurs et animations dès qu'ils ne servent plus.
- **Modes sombres** sur écrans OLED, qui réduisent la consommation.
- **Mesurer** avec les outils énergétiques (Energy Log de Xcode, Battery Historian pour Android).

## 6. Taille de l'application

La taille influence directement le **taux d'installation** (surtout dans les marchés à connexion limitée ou forfaits restreints) et le nombre de désinstallations. Les stores imposent aussi des limites sur les téléchargements en réseau mobile.

Leviers de réduction :

- **Formats de distribution modernes** : *Android App Bundle* (le store ne livre que les ressources adaptées à l'appareil) et *App Thinning* sur iOS.
- **Compression et formats d'images efficaces** (WebP, AVIF, SVG), suppression des ressources inutilisées.
- **Minification et suppression du code mort** (R8/ProGuard, *tree shaking*).
- **Audit des dépendances** : une bibliothèque lourde pour une seule fonction est un mauvais calcul.
- **Téléchargement à la demande** des contenus volumineux (vidéos, cartes hors ligne, modules rarement utilisés).

## 7. Outils de profilage et de mesure

On ne corrige que ce que l'on voit.

| Outil | Usage |
|---|---|
| **Android Studio Profiler** | CPU, mémoire, réseau, énergie sur Android |
| **Xcode Instruments** | Allocations, fuites, temps CPU, énergie, animations sur iOS |
| **Perfetto / Systrace** | Traces système détaillées |
| **Outils du framework** (ex. moniteur de performance de React Native, React DevTools Profiler) | Redessins, fil JS, fréquence d'images |
| **Firebase Performance, Sentry, Datadog** | Mesures en conditions réelles de production |
| **Android vitals, MetricKit (iOS)** | Statistiques agrégées de plantages, démarrages et lenteurs |

Démarche conseillée :

1. **Définir des objectifs** mesurables (ex. : démarrage à froid inférieur à 2 s sur appareil d'entrée de gamme ; défilement à 60 fps).
2. **Mesurer** une base de référence sur des **appareils réels**, en version de production (les versions de débogage sont bien plus lentes).
3. **Identifier** le goulot d'étranglement avec le profileur.
4. **Corriger**, puis **remesurer**.
5. **Surveiller en production** pour détecter les régressions.

## 8. Performance en conditions réelles

- **Appareils bas de gamme** : conserver quelques modèles modestes dans le parc de test.
- **Réseau dégradé** : tester en 3G simulée.
- **Sessions longues** : usage prolongé et alternance entre applications pour révéler fuites et purges de mémoire.
- **Version de production uniquement** : le mode débogage fausse les mesures.
- **Mesurer l'impact des bibliothèques tierces** (SDK publicitaires et de suivi, souvent grosses sources de ralentissement et de plantage).
- **Budgets de performance** intégrés à l'intégration continue : alerter quand la taille ou le temps de démarrage dépasse un seuil.

## 9. Résumé du chapitre

| À retenir | |
|---|---|
| Fluidité | Budget de 16 ms par image ; ne jamais bloquer le fil principal |
| Démarrage | Différer, alléger, afficher le cache d'abord |
| Mémoire | Images = premier consommateur ; fuites = écouteurs non libérés |
| Batterie | Regrouper les requêtes, limiter GPS et arrière-plan |
| Taille | Bundles, compression, audit des dépendances |
| Méthode | Mesurer, optimiser, remesurer, surveiller en production |

## 10. Pour aller plus loin

- Profiler une liste de 1 000 éléments avec et sans virtualisation, et comparer images par seconde et mémoire.
- Provoquer volontairement une fuite (minuteur non annulé) et la repérer avec le profileur.
- Fixer des budgets de taille et de démarrage pour votre application et les vérifier à chaque build.

## 11. Dans React Native

Les causes de lenteur propres à React Native (fil JavaScript, rendus inutiles, listes, images) et leurs remèdes sont traités dans la **partie 2, étape 7** (`partie2-07-qualite-et-performance.md`). Les animations exécutées sur le fil UI sont présentées dans l'**étape 6** (`partie2-06-animations-et-interactions.md`).
