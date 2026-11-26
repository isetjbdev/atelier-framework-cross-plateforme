# Chapitre 2 : Interface utilisateur et expérience

> *Dernière mise à jour : novembre 2026.*

Sur mobile, l'interface n'est pas un habillage : c'est le produit lui-même. L'écran est petit, l'attention fragmentée, l'interaction tactile et le contexte d'usage variable (dans les transports, à une main, en plein soleil). Ce chapitre présente les principes qui permettent de concevoir des interfaces efficaces, adaptables et inclusives.

## 1. Les guidelines de conception des plateformes

### 1.1 Material Design (Android)

Material Design, conçu par Google, repose sur la métaphore du « papier » et de l'élévation : surfaces, ombres, profondeur, animations expressives. Ses points clés :

- **Composants standardisés** : boutons, cartes, barres d'application, boutons d'action flottants (FAB), feuilles de dialogue.
- **Système de couleurs dynamiques** (Material You) : la palette s'adapte au fond d'écran de l'utilisateur.
- **Typographie et espacements** définis sur une grille de 4 ou 8 dp.
- **Retour visuel** : effets d'ondulation (*ripple*) au toucher.

### 1.2 Human Interface Guidelines (iOS)

Les HIG d'Apple privilégient la clarté, la déférence au contenu et la profondeur :

- **Navigation** par barres d'onglets en bas et barres de navigation avec bouton retour en haut à gauche.
- **Gestes système** : balayage depuis le bord gauche pour revenir, geste de fermeture de feuille modale.
- **Typographie système** (San Francisco) et prise en charge du *Dynamic Type*.
- **Retours haptiques** subtils et animations fluides.

### 1.3 Respecter ou unifier ?

Les utilisateurs ont des habitudes : un bouton retour matériel sur Android, un geste de balayage sur iOS. Deux écoles existent :

- **Adapter** les composants à chaque plateforme (approche conseillée pour les applications utilitaires).
- **Imposer une identité de marque** identique partout (fréquent pour les applications grand public très typées).

Le compromis courant : une identité visuelle commune (couleurs, logo, ton) avec des comportements de navigation et d'interaction conformes à chaque système.

## 2. Mise en page adaptative

### 2.1 Unités et densités d'écran

Les écrans diffèrent par leur taille physique et leur densité de pixels. On raisonne donc en **unités indépendantes de la densité** (*dp* sur Android, *points* sur iOS), jamais en pixels bruts. Un élément de 48 dp occupera sensiblement la même taille physique sur tous les appareils.

Les ressources graphiques sont fournies en plusieurs résolutions (@1x, @2x, @3x) ou en format vectoriel (SVG, VectorDrawable, PDF vectoriel) pour rester nettes.

### 2.2 Tailles, orientations et appareils

- **Téléphones compacts à grands**, **pliables**, **tablettes** : l'interface doit exploiter l'espace sans simplement étirer les éléments.
- **Orientation paysage** : à prévoir ou à verrouiller volontairement.
- **Mode multi-fenêtres** (Android, iPadOS) : l'application peut occuper une fraction de l'écran.
- **Points de rupture** : à partir d'une certaine largeur, passer d'une navigation par onglets à un panneau latéral, ou d'une liste à un affichage maître/détail.

### 2.3 Zones sûres (*safe areas*)

Encoches, îlots dynamiques, coins arrondis, barre de gestes et barres système réduisent l'espace utilisable. Les **safe areas** définissent la zone où le contenu interactif ne sera pas masqué. Le fond peut déborder (immersion), pas les contrôles.

### 2.4 Clavier et saisie

- Le clavier recouvre jusqu'à la moitié de l'écran : il faut **faire remonter les champs** concernés et permettre le défilement.
- Adapter le **type de clavier** (e-mail, numérique, téléphone) et l'**autocomplétion** (code SMS, mots de passe).
- Prévoir les actions de validation (touche « Suivant », « Terminé »).

### 2.5 Mode sombre et thèmes

Le mode sombre est attendu par les utilisateurs et économise la batterie sur écrans OLED. Bonnes pratiques :

- Définir des **jetons de design** (*design tokens*) sémantiques (`fond`, `texte-principal`, `accent`) plutôt que des couleurs en dur.
- Éviter le noir pur et le blanc pur ; vérifier les contrastes dans les deux thèmes.
- Tester les images et icônes sur fonds clair et sombre.

## 3. Navigation

### 3.1 Les patterns fondamentaux

| Pattern | Usage | Exemple |
|---|---|---|
| **Pile (stack)** | Parcours hiérarchique, avec retour | Liste → détail → édition |
| **Onglets (tabs)** | 3 à 5 destinations principales de même niveau | Accueil, Recherche, Profil |
| **Tiroir (drawer)** | Nombreuses destinations secondaires | Menu latéral d'une application métier |
| **Modale** | Tâche ponctuelle interrompant le flux | Création, filtre, confirmation |
| **Feuille inférieure (bottom sheet)** | Actions ou détails contextuels | Partage, sélection d'options |

Les applications réelles **combinent** ces patterns : des onglets en racine, chacun contenant sa propre pile, et des modales par-dessus.

### 3.2 Liens profonds (*deep links*)

Un lien profond ouvre directement un écran précis de l'application depuis l'extérieur : notification, e-mail, page web, QR code. On distingue :

- **Schémas personnalisés** (`monapp://commande/123`) : simples, mais non vérifiés.
- **Universal Links (iOS) / App Links (Android)** : liens web classiques (`https://exemple.com/commande/123`) qui ouvrent l'application si elle est installée, sinon la page web. Plus sûrs et plus propres.

Le routage doit gérer le cas où l'utilisateur n'est pas connecté (conserver la destination, authentifier, puis rediriger).

### 3.3 Principes d'une bonne navigation

- L'utilisateur doit toujours savoir **où il est** et **comment revenir**.
- Respecter les conventions de retour de chaque plateforme.
- Préserver l'état d'un onglet quand on le quitte puis qu'on y revient.
- Limiter la profondeur des parcours et éviter les impasses.

## 4. Ergonomie tactile

- **Cibles tactiles** : au minimum environ 44 pt (iOS) ou 48 dp (Android), avec des espaces suffisants entre éléments.
- **Zone du pouce** : placer les actions fréquentes dans le tiers inférieur de l'écran (utilisation à une main).
- **Feedback immédiat** : état pressé, indicateur de chargement, animations de transition.
- **Gestes** : balayage, appui long, tirer pour rafraîchir. Toujours proposer une alternative visible (un geste caché est un geste ignoré).
- **États vides, de chargement et d'erreur** : trois écrans systématiquement oubliés, et pourtant très fréquents en production. Les concevoir dès le départ (squelettes de chargement, messages utiles avec action de reprise).

## 5. Accessibilité

L'accessibilité n'est pas optionnelle : elle concerne les personnes en situation de handicap permanent, temporaire (bras cassé) ou situationnel (soleil, bruit), et elle est de plus en plus exigée juridiquement (directive européenne sur l'accessibilité, notamment).

### 5.1 Technologies d'assistance

- **Lecteurs d'écran** : *VoiceOver* (iOS) et *TalkBack* (Android) lisent l'interface à voix haute et exigent des **étiquettes d'accessibilité** pertinentes sur chaque élément interactif, un ordre de focus logique et des rôles corrects (bouton, lien, titre).
- **Commande vocale**, **contacteurs externes**, **loupe**.

### 5.2 Bonnes pratiques

- **Contrastes** : rapport minimal de 4,5:1 pour le texte courant (norme WCAG AA).
- **Taille de texte** : respecter les réglages système (texte agrandi jusqu'à 200 %) ; ne pas tronquer ni casser la mise en page.
- **Ne pas coder l'information par la couleur seule** (ajouter icône ou texte pour les erreurs, par exemple).
- **Alternatives textuelles** pour les images porteuses de sens.
- **Réduction des animations** pour les utilisateurs sensibles au mouvement.
- **Tester** avec les outils d'audit intégrés et, idéalement, avec de vrais utilisateurs.

## 6. Internationalisation et localisation

- **Externaliser tous les textes** dans des fichiers de ressources par langue ; jamais de chaînes en dur dans le code.
- **Pluriels et genres** : les règles varient selon les langues (l'arabe possède six formes de pluriel).
- **Formats régionaux** : dates, heures, nombres, devises, unités (utiliser les API de formatage du système).
- **Langues de droite à gauche (RTL)** : arabe, hébreu, persan. Il faut **inverser la mise en page** (navigation, icônes directionnelles, alignements), pas seulement le texte. À tester dès le début, car la rétrofitter est coûteux. C'est un point particulièrement pertinent dans un contexte francophone et arabophone.
- **Extension du texte** : la traduction allemande ou française est souvent 30 % plus longue que l'anglais ; prévoir de l'espace.
- **Polices** : vérifier la prise en charge des scripts (caractères arabes, asiatiques, diacritiques).

## 7. Résumé du chapitre

| À retenir | |
|---|---|
| Guidelines | Material (Android) et HIG (iOS) : s'en inspirer, adapter les comportements |
| Adaptatif | Unités indépendantes de la densité, safe areas, clavier, tablettes, mode sombre |
| Navigation | Pile, onglets, tiroir, modales, et liens profonds bien gérés |
| Ergonomie | Cibles larges, zone du pouce, états vide/chargement/erreur |
| Accessibilité | Lecteurs d'écran, contrastes, texte agrandi : dès la conception |
| i18n | Textes externalisés, pluriels, formats, RTL |

## 8. Pour aller plus loin

- Parcourir les catalogues officiels : *Material Design 3* et *HIG*.
- Réaliser un audit d'accessibilité d'une application existante avec VoiceOver ou TalkBack.
- Concevoir une maquette d'écran de liste avec ses états vide, chargement et erreur, en français et en arabe (RTL).

## 9. Dans React Native

La mise en page, les zones sûres, les thèmes clair et sombre, l'internationalisation et le RTL sont mis en pratique dans la **partie 2, étape 2** (`partie2-02-style-et-mise-en-page.md`). Les patterns de navigation et les liens profonds correspondent à l'**étape 3** (`partie2-03-navigation.md`), et les animations à l'**étape 6** (`partie2-06-animations-et-interactions.md`).
