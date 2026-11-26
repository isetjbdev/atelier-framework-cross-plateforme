# Étape 8 : Build, déploiement et maintenance

> **Versions de référence :** Expo SDK 58 · React Native 0.88 (état : novembre 2026). Ces outils évoluent vite : vérifiez la documentation de la version que vous utilisez.  
> **Durée indicative :** 1 semaine · **Partie 1 associée :** chapitre 8 (qualité, tests et livraison)

Les principes de la livraison (pyramide de tests, CI/CD, revue des stores, déploiement progressif, suivi en production) sont exposés au chapitre 8 de la partie 1. Cette étape montre comment les mettre en œuvre dans un projet React Native avec Expo et EAS (*Expo Application Services*) : compiler, signer, distribuer, publier, mettre à jour et maintenir.

## 1. Les builds

### 1.1 Formats

- **Android** : **APK** (installation directe, tests) ou **AAB** (*Android App Bundle*, format exigé par Google Play, qui génère des APK optimisés par appareil).
- **iOS** : archive **IPA**, signée avec un certificat et un profil de provisionnement.

Un build assemble le code natif, le **bundle JavaScript** compilé en bytecode Hermes, les ressources (images, polices) et la configuration (identifiants, permissions, icône).

### 1.2 Profils de build

| Profil | Usage | Particularités |
|---|---|---|
| **development** | Développer avec code natif personnalisé | Menu développeur, rechargement rapide, non optimisé |
| **preview** | Tests par l'équipe ou des testeurs | Proche de la production, distribution interne |
| **production** | Publication sur les stores | Optimisé, signé, sans outils de développement |

Les trois profils doivent pouvoir cohabiter sur un appareil (identifiants d'application distincts) et pointer vers des environnements distincts.

## 2. EAS Build ou build local

### 2.1 EAS Build (cloud)

EAS compile dans le cloud, y compris pour iOS **sans Mac**, et gère la signature.

```bash
npm install -g eas-cli
eas login
eas build:configure          # crée eas.json
eas build --platform android --profile production
eas build --platform ios --profile production
```

```json
{
  "cli": { "appVersionSource": "remote" },
  "build": {
    "development": { "developmentClient": true, "distribution": "internal", "env": { "EXPO_PUBLIC_API_URL": "https://dev.api.exemple.com" } },
    "preview":     { "distribution": "internal", "env": { "EXPO_PUBLIC_API_URL": "https://recette.api.exemple.com" } },
    "production":  { "autoIncrement": true, "env": { "EXPO_PUBLIC_API_URL": "https://api.exemple.com" } }
  },
  "submit": { "production": {} }
}
```

Avantages : aucune infrastructure à maintenir, builds reproductibles, certificats gérés. Contraintes : coût selon le volume (offre gratuite limitée), dépendance au service, files d'attente selon l'offre.

### 2.2 Build local

- `npx expo run:android` / `npx expo run:ios` compilent localement après génération des dossiers natifs (*prebuild*). La commande iOS exige macOS, Xcode et CocoaPods ; Android exige Android Studio (SDK, JDK).
- `eas build --local` exécute la même procédure qu'EAS sur votre machine.
- Sans Expo, les builds se font avec Gradle (`./gradlew bundleRelease`) et Xcode (archive, export).

On peut combiner : développer avec Expo, construire en local ou sur sa propre CI pour des besoins particuliers.

## 3. Configuration, environnements et secrets

### 3.1 Identité de l'application

Dans `app.json` ou `app.config.ts` : nom, **identifiant** (`ios.bundleIdentifier`, `android.package`) **unique et définitif** (le changer revient à publier une autre application), version, icône, écran de lancement, schéma de liens profonds, permissions, plugins. Une configuration dynamique (`app.config.ts`) fait varier nom, identifiant et icône selon le profil (« MonApp Dev » avec une pastille de couleur).

### 3.2 Variables d'environnement

- Les variables **`EXPO_PUBLIC_*`** sont intégrées au bundle au moment du build : **n'importe qui peut les lire** en décompilant l'application. N'y mettre que des valeurs publiques.
- Les **secrets** (clés privées, secrets serveur) restent côté serveur, jamais dans l'application.
- Les **secrets de build** (jetons, clés de service) se déclarent dans les variables d'environnement EAS ou le coffre de la CI, jamais dans le dépôt.
- Valider au démarrage que les variables requises sont présentes.

### 3.3 Versions

- **Version affichée** (`version`) et **numéro de build** (`android.versionCode`, `ios.buildNumber`) : avec `"appVersionSource": "remote"` et `autoIncrement`, EAS incrémente le numéro de build à chaque build de production.
- **`runtimeVersion`** : identifie la compatibilité du code natif pour les mises à jour à distance (section 6). La politique `fingerprint` la calcule automatiquement à partir du code natif.

## 4. Signature : identifiants gérés par EAS

- **Android** : EAS génère et stocke le *keystore* ; avec *Play App Signing*, Google conserve la clé de distribution et votre keystore sert de clé d'envoi. Téléchargez-en une copie de secours (`eas credentials`) : **la perdre bloque les mises à jour**.
- **iOS** : après connexion à votre compte Apple Developer, EAS crée et renouvelle certificats et profils de provisionnement. En dehors d'EAS, **Fastlane Match** centralise ces éléments dans un dépôt chiffré partagé par l'équipe.
- Documenter qui détient les accès, et prévoir plusieurs administrateurs sur les comptes des stores.

## 5. Distribution et soumission

### 5.1 Distribuer aux testeurs

| Canal | Plateforme | Usage |
|---|---|---|
| **Distribution interne EAS** | Les deux | Liens d'installation directs ; sur iOS, les appareils doivent être enregistrés (`eas device:create`) |
| **TestFlight** | iOS | Testeurs internes et externes (revue légère pour les externes) |
| **Pistes de test Google Play** | Android | Interne (jusqu'à 100 testeurs, sans revue), fermé, ouvert |

### 5.2 Soumettre avec EAS Submit

```bash
eas submit --platform ios --latest
eas submit --platform android --latest
```

EAS Submit envoie le build vers App Store Connect ou la Play Console. Prérequis : application créée dans chaque console, fiche, captures, politique de confidentialité, étiquettes de données, suppression de compte accessible depuis l'application, compte de démonstration pour les relecteurs. Pour Android, le premier envoi d'une application doit souvent se faire manuellement dans la Play Console, puis EAS Submit (avec une clé de compte de service) automatise les suivants.

### 5.3 Premier lancement Google Play depuis un compte personnel

Les comptes **personnels** créés après le **13 novembre 2023** doivent mener un **test fermé avec au moins 12 testeurs inscrits sans interruption pendant 14 jours** avant de demander l'accès à la production. Points pratiques :

- Les testeurs doivent s'inscrire via le lien de test et installer l'application **depuis Google Play** ; la piste de test interne ne compte pas.
- Si le nombre de testeurs descend sous 12, le décompte peut s'interrompre : recruter quelques testeurs de marge.
- Publier des builds pendant la période montre que l'application est activement développée ; les réponses au questionnaire de demande d'accès sont examinées.
- Un **compte d'organisation** (numéro D-U-N-S, vérification de l'entreprise) n'est pas soumis à cette règle : c'est la voie naturelle pour une application d'entreprise.

Les motifs de rejet et le déploiement progressif sont détaillés au chapitre 8 de la partie 1.

## 6. Mises à jour à distance avec EAS Update

### 6.1 Principe

Une application React Native se compose d'une partie **native** (publiée via les stores) et d'une partie **JavaScript** (bundle et ressources), qui peut être **remplacée à distance** : c'est une mise à jour *Over-The-Air* (OTA).

```bash
eas update --channel production --message "Correction du calcul des échéances"
```

- **Canaux** associés aux profils de build (`preview`, `production`).
- **`runtimeVersion`** : une mise à jour n'atteint que les binaires compatibles, ce qui évite d'envoyer du JavaScript attendant un module natif absent.
- **Politique de récupération** (`expo-updates`) : au lancement, en arrière-plan, avec ou sans attente.
- **Retour arrière** en republiant la version précédente ; **déploiement progressif** possible.
- Les versions récentes d'Expo ne transfèrent que les **différences de bytecode** Hermes, ce qui réduit fortement le volume téléchargé.
- CodePush (Microsoft App Center) a été arrêté : les anciens tutoriels qui l'utilisent sont obsolètes.

### 6.2 Limites et règles

- **JavaScript et ressources uniquement** : toute modification native (nouveau module, permission, configuration) exige un nouveau build publié via les stores.
- **Respecter les règles des stores** : pas de changement de nature ou de finalité de l'application.
- **Prudence** : tester sur le canal de prévisualisation, déployer progressivement, surveiller les erreurs, et associer chaque rapport d'erreur à la version OTA.

## 7. Suivi en production

- **Sentry** ou **Firebase Crashlytics** : installer le SDK, puis envoyer à chaque build les **source maps** JavaScript et les fichiers de symboles natifs (dSYM iOS, fichiers de mapping Android). Le plugin Expo de Sentry automatise cet envoi avec EAS Build et EAS Update. Filtrer les données personnelles avant l'envoi.
- **Analytique** (PostHog, Firebase Analytics, Amplitude…) avec consentement.
- **`expo-store-review`** pour demander un avis au bon moment.
- **Tableaux de bord** : taux de sessions sans plantage, adoption des versions et des mises à jour OTA.

## 8. CI/CD avec GitHub Actions et EAS

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  qualite:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5          # vérifier la dernière version majeure
      - uses: actions/setup-node@v5
        with: { node-version: 22, cache: npm }   # Node 22 LTS minimum (Node 20 n'est plus maintenu)
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
      - run: npm test -- --ci
      - run: npx expo-doctor

  apercu:
    needs: qualite
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with: { node-version: 22, cache: npm }
      - uses: expo/expo-github-action@v8
        with: { eas-version: latest, token: ${{ secrets.EXPO_TOKEN }} }
      - run: npm ci
      - run: eas update --channel preview --message "${{ github.event.head_commit.message }}" --non-interactive
```

Les builds de production peuvent être déclenchés sur étiquette de version (`eas build --profile production --non-interactive --no-wait`, suivi d'`eas submit`), ou avec les *workflows* EAS intégrés à Expo. Alternatives : Fastlane, Bitrise, Codemagic, GitLab CI, Azure DevOps ; un runner macOS reste nécessaire pour compiler iOS hors EAS.

## 9. Maintenance

- **Montées de version** : React Native publie plusieurs versions par an, Expo plusieurs SDK ; chaque SDK n'est maintenu que pendant une durée limitée. Planifier les montées régulièrement, sur une branche, avec l'outil de comparaison officiel (*Upgrade Helper*), `npx expo install --fix` et `npx expo-doctor`, puis toute la suite de tests et un essai sur appareils réels.
- **Bibliothèques** : vérifier leur compatibilité avant chaque montée ; remplacer celles qui sont abandonnées avant qu'elles ne bloquent.
- **Exigences des stores** : niveau d'API Android cible et SDK iOS minimal relevés chaque année ; un SDK Expo récent les satisfait généralement.
- **Mise à jour forcée** côté application lorsque l'API change de façon incompatible.

## 10. Checklist de publication

- [ ] Identifiants (`bundleIdentifier`, `package`) définitifs et uniques.
- [ ] Version et numéro de build incrémentés ; `runtimeVersion` cohérente.
- [ ] Variables de production vérifiées ; aucun secret dans les variables `EXPO_PUBLIC_*`.
- [ ] Permissions justifiées, textes d'explication rédigés dans chaque langue.
- [ ] Politique de confidentialité, étiquettes de données et suppression de compte en place.
- [ ] Tests au vert ; essai sur appareils réels ; mise à jour testée depuis la version précédente.
- [ ] Source maps et fichiers de symboles envoyés à l'outil de suivi d'erreurs.
- [ ] Captures d'écran, descriptions et notes de version localisées.
- [ ] Compte de démonstration fourni aux relecteurs ; test fermé Google Play réalisé si compte personnel.
- [ ] Déploiement progressif configuré, tableau de bord et plan de repli prêts.

## 11. Exercice de synthèse

Publier l'application de tâches en bêta :

1. Configurer `eas.json` avec trois profils et des identifiants distincts.
2. Construire un build de prévisualisation Android (APK) et iOS (TestFlight) et l'installer sur des appareils réels.
3. Intégrer Sentry avec envoi des source maps, provoquer une erreur volontaire et vérifier sa remontée lisible.
4. Publier une mise à jour OTA sur le canal de prévisualisation et constater son application.
5. Mettre en place le pipeline CI (lint, types, tests, mise à jour OTA).
6. Préparer la fiche du store : captures, descriptions, politique de confidentialité, étiquettes de données.

## 12. Critères de réussite

- Je sais produire et distribuer un build de test sur les deux plateformes.
- Je distingue mise à jour OTA et nouvelle publication, et je sais laquelle utiliser.
- Mes secrets, clés et certificats sont gérés de façon sûre et sauvegardés.
- Je peux publier, surveiller et corriger une version en production, puis planifier sa maintenance.

## 13. Résumé

| À retenir | |
|---|---|
| Builds | Profils development / preview / production ; EAS Build dans le cloud ou build local |
| Configuration | Identifiants définitifs ; `EXPO_PUBLIC_*` lisibles par tous ; secrets côté serveur |
| Signature | Identifiants gérés par EAS, copie de secours du keystore |
| Publication | EAS Submit ; test fermé de 12 testeurs pendant 14 jours pour un compte Google Play personnel |
| OTA | EAS Update pour le JavaScript uniquement, compatible via `runtimeVersion` |
| Production et CI | Source maps envoyées, pipeline Node 22, montées de version planifiées |
