# Chapitre 5 : Capacités de l'appareil

> *Dernière mise à jour : novembre 2026.*

Ce qui distingue une application mobile d'un site web, c'est sa proximité avec le matériel : caméra, localisation, capteurs, biométrie, stockage, connectivité sans fil. Ce chapitre présente ces capacités, le modèle de permissions qui les encadre, et les bonnes pratiques pour les utiliser sans trahir la confiance de l'utilisateur.

## 1. Le modèle de permissions

### 1.1 Pourquoi des permissions ?

Le système d'exploitation protège l'utilisateur en isolant chaque application (**sandbox**) et en exigeant son consentement pour accéder aux ressources sensibles. Une application n'a accès, par défaut, ni à la caméra, ni au micro, ni à la position, ni aux contacts, ni aux photos des autres applications.

### 1.2 Familles de permissions

| Catégorie | Exemples |
|---|---|
| **Capteurs et médias** | Caméra, microphone, localisation |
| **Données personnelles** | Contacts, calendrier, photos, fichiers |
| **Communication** | Bluetooth, réseau local, notifications, téléphone, SMS |
| **Santé et mouvement** | Activité physique, données de santé |
| **Suivi publicitaire** | Autorisation de suivi inter-applications (iOS) |

Certaines permissions dites « normales » (accès Internet, vibreur) sont accordées automatiquement ; les permissions « dangereuses » ou sensibles exigent une demande explicite à l'exécution.

### 1.3 Déclaration et demande

Deux étapes distinctes :

1. **Déclaration statique** : dans le manifeste (`AndroidManifest.xml`) ou le fichier de configuration iOS (`Info.plist`), avec, sur iOS, un **texte d'explication obligatoire** pour chaque permission. L'absence de ce texte provoque un plantage ou un rejet du store.
2. **Demande à l'exécution** : une boîte de dialogue système, affichée au moment opportun.

### 1.4 États possibles et gestion du refus

Une permission peut être : **non demandée**, **accordée**, **refusée**, **refusée définitivement** (« ne plus demander » sur Android, ou refus unique sur iOS), **limitée** (iOS : accès à une sélection de photos, localisation approximative), **restreinte** (contrôle parental, politique d'entreprise).

Bonnes pratiques :

- **Demander au bon moment** et en contexte : demander l'accès à la caméra lorsque l'utilisateur appuie sur « Scanner », pas au premier lancement.
- **Préparer l'utilisateur** : un écran explicatif avant la boîte système (« Pourquoi nous avons besoin de votre position ») augmente le taux d'acceptation. Le dialogue système ne peut souvent être présenté qu'une fois.
- **Prévoir une dégradation gracieuse** : si la permission est refusée, proposer une alternative (saisir une adresse manuellement plutôt que la géolocalisation).
- **Orienter vers les réglages** quand le refus est définitif, avec un bouton qui ouvre la page de réglages de l'application.
- **Revérifier** la permission à chaque utilisation : l'utilisateur peut la révoquer à tout moment, y compris pendant que l'application est en arrière-plan.
- **Minimiser** : ne demander que ce qui est strictement nécessaire (principe de minimisation, exigé aussi par le RGPD et par les stores).

## 2. Localisation

### 2.1 Sources et précision

- **GPS** : précis (quelques mètres), mais gourmand en énergie et peu efficace en intérieur.
- **Wi-Fi et antennes mobiles** : plus rapides et moins coûteux, précision moindre.
- **Localisation approximative** (permission distincte) : quelques kilomètres, suffisante pour la météo ou les contenus régionaux.

### 2.2 Modes d'accès

- **Au premier plan** (pendant l'utilisation) : navigation, recherche « près de moi ».
- **En arrière-plan** : suivi d'itinéraire, livraison, sport. Soumis à une justification stricte, vérifiée à la publication, et très surveillée par les utilisateurs.
- **Surveillance de zones** (*geofencing*) et **changements significatifs de position** : bien plus sobres en énergie que le suivi continu.

### 2.3 Bonnes pratiques

Choisir la **précision minimale suffisante**, arrêter les mises à jour dès qu'elles sont inutiles, regrouper les demandes, et se rappeler que la position est l'une des données les plus sensibles qui soient : ne la stocker et ne la transmettre qu'en cas de nécessité réelle.

## 3. Caméra, micro et médias

- **Prise de photo / vidéo** : via l'interface système (simple, sans permission dans certains cas) ou via une **interface personnalisée** (aperçu en direct, scan de codes, réalité augmentée), qui exige la permission caméra.
- **Scan de codes-barres et QR** : cas d'usage très fréquent, bibliothèques de détection intégrées aux systèmes.
- **Sélecteur de photos du système** : permet d'accéder à une image **sans** demander d'accès global à la photothèque (plus respectueux de la vie privée et moins coûteux en permission).
- **Enregistrement audio** : permission micro, gestion des interruptions (appel entrant), des sessions audio (musique en cours) et de l'arrière-plan.
- **Traitement des médias** : redimensionner et compresser avant l'envoi (une photo moderne pèse plusieurs mégaoctets), retirer les métadonnées EXIF sensibles (géolocalisation) si nécessaire.
- **Lecture audio/vidéo** : formats pris en charge, streaming adaptatif (HLS, DASH), contrôles depuis l'écran verrouillé.

## 4. Capteurs

Un smartphone embarque un ensemble de capteurs exploitables :

| Capteur | Usage typique |
|---|---|
| **Accéléromètre, gyroscope** | Détection de mouvement, podomètre, jeux, rotation d'écran |
| **Magnétomètre** | Boussole |
| **Baromètre** | Altitude, météo |
| **Proximité / luminosité** | Extinction de l'écran pendant un appel, luminosité automatique |
| **Empreinte, reconnaissance faciale** | Authentification biométrique |
| **NFC** | Paiement sans contact, lecture d'étiquettes, documents d'identité |
| **LiDAR / profondeur** (certains modèles) | Mesure, réalité augmentée |

Précautions : un capteur interrogé en continu vide la batterie ; adapter la **fréquence d'échantillonnage** au besoin ; prévoir le cas où le capteur est **absent** de l'appareil (tous les modèles Android ne disposent pas de tous les capteurs).

## 5. Fichiers et partage

- **Espaces de stockage** : privé à l'application (accessible à elle seule) versus partagé (documents, téléchargements). Depuis Android 10+, le **stockage cloisonné** (*scoped storage*) limite l'accès aux fichiers des autres applications.
- **Sélecteurs de documents** système pour importer ou exporter un fichier sans permission large.
- **Partage** : feuille de partage système (envoyer un contenu vers une autre application) et **réception** de contenus partagés depuis d'autres applications (extensions de partage).
- **Ouverture de fichiers** par types associés (PDF, images) et visionneuses intégrées.
- **Sauvegardes** : décider ce qui est inclus dans les sauvegardes automatiques du système (et exclure les secrets).

## 6. Biométrie

Face ID, Touch ID et l'empreinte Android offrent une authentification **rapide et sûre**, mais son rôle doit être bien compris :

- La biométrie **ne transmet jamais l'empreinte à l'application** : le système répond simplement « réussi » ou « échec ».
- Le schéma sécurisé : un secret (jeton) est stocké dans le Keychain/Keystore, **protégé par la biométrie** ; son déverrouillage nécessite la reconnaissance.
- Toujours prévoir une **solution de repli** (code de l'appareil, mot de passe) pour les utilisateurs sans biométrie ou en cas d'échec répété.
- Gérer les **changements d'enrôlement** (ajout d'une nouvelle empreinte) qui peuvent invalider la clé protégée.

## 7. Connectivité sans fil

- **Bluetooth Classic et BLE (Bluetooth Low Energy)** : objets connectés, balises, accessoires médicaux et sportifs. Complexité notable : appairage, reconnexion, restrictions en arrière-plan, comportements divergents selon constructeurs Android.
- **NFC** : paiement, identifiants, étiquettes ; support de lecture sur iOS plus restreint qu'Android pour certains usages.
- **Wi-Fi** : connexion à un réseau donné, scan (restreint sur les versions récentes).
- **Communication proche** (Nearby Share, AirDrop) : échange direct entre appareils.
- **Appel, SMS** : fortement restreints par les stores pour limiter les abus ; préférer le **lien vers l'application Téléphone/Messages** à l'accès direct.

Ces fonctions sont souvent les plus **spécifiques à chaque plateforme**. En cross-plateforme, elles nécessitent fréquemment une bibliothèque communautaire, voire un **module natif** écrit sur mesure.

## 8. Énergie, thermique et contexte

- **Économie d'énergie** : le mode économie de batterie du système peut brider l'arrière-plan et les synchronisations. Ne pas supposer des tâches planifiées exactes.
- **Surveillance de l'état** : niveau de batterie, charge, mode économie, connexion (wifi / cellulaire), pour adapter le comportement (reporter un gros téléversement jusqu'à la charge et au wifi).
- **Gestion des interruptions** : appel entrant, notification, retrait d'un casque audio, rotation, pliage de l'appareil.
- **Retours haptiques** : à utiliser avec parcimonie, pour confirmer une action.

## 9. Respect de la vie privée : le fil conducteur

Chaque capacité exposée est aussi un **risque** pour la confiance des utilisateurs. Principes à retenir :

1. **Nécessité** : n'accéder qu'à ce dont on a réellement besoin.
2. **Transparence** : expliquer clairement l'usage.
3. **Contrôle** : permettre à l'utilisateur de refuser ou de retirer son accord sans perdre toute la fonctionnalité de l'application.
4. **Protection** : chiffrer et limiter la durée de conservation.
5. **Cohérence avec les déclarations** : les stores exigent des étiquettes de confidentialité (*Privacy Nutrition Labels*, *Data Safety*) qui doivent refléter la réalité du code, y compris des bibliothèques tierces.

## 10. Résumé du chapitre

| À retenir | |
|---|---|
| Permissions | Déclarer, expliquer, demander en contexte, gérer le refus, revérifier |
| Localisation | Précision minimale suffisante ; arrière-plan très encadré |
| Médias | Sélecteurs système, compression, attention aux métadonnées |
| Capteurs | Fréquence adaptée ; vérifier leur présence |
| Biométrie | Déverrouille un secret local ; toujours un repli |
| Connectivité | BLE/NFC : spécifique à chaque plateforme, souvent du code natif |
| Vie privée | Nécessité, transparence, contrôle, protection |

## 11. Pour aller plus loin

- Concevoir un parcours de demande de permission avec écran d'explication et gestion du refus définitif.
- Comparer la consommation de batterie entre un suivi GPS continu et la détection de changements significatifs.
- Lire les politiques des stores sur l'accès en arrière-plan à la localisation et sur les étiquettes de confidentialité.

## 12. Dans React Native

Les permissions, les modules Expo (caméra, localisation, notifications, biométrie…), les development builds et l'écriture de modules natifs sont détaillés dans la **partie 2, étape 5** (`partie2-05-fonctionnalites-natives.md`).
