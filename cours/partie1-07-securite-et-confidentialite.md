# Chapitre 7 : Sécurité et confidentialité

> *Dernière mise à jour : novembre 2026.*

Une application mobile s'exécute sur un appareil que le développeur ne contrôle pas : il peut être perdu, volé, rooté ou jailbreaké, infecté, et le binaire distribué peut être décompilé par n'importe qui. La sécurité mobile part donc d'un postulat : **le client est un environnement hostile**. Ce chapitre présente les menaces, les protections techniques et le cadre réglementaire.

## 1. Modéliser les menaces

### 1.1 Le référentiel OWASP Mobile

L'**OWASP Mobile Top 10** recense les risques les plus fréquents. Parmi eux :

- **Usage inapproprié de la plateforme** (permissions, Keychain, API mal utilisées).
- **Stockage de données non sécurisé** (secrets en clair, journaux bavards, sauvegardes).
- **Communication non sécurisée** (HTTP, certificats mal vérifiés).
- **Authentification et autorisation faibles**.
- **Cryptographie insuffisante** (algorithmes obsolètes, clés codées en dur).
- **Qualité du code** (injections, validation insuffisante des entrées).
- **Falsification du code** et **rétro-ingénierie**.
- **Chaîne d'approvisionnement** (dépendances et SDK tiers compromis).

Le **MASVS** (*Mobile Application Security Verification Standard*) et le guide de test **MASTG** de l'OWASP fournissent des listes de contrôle exploitables.

### 1.2 Qui attaque, et comment ?

| Acteur | Scénario |
|---|---|
| **Voleur d'appareil** | Accès physique, extraction des données locales |
| **Attaquant réseau** | Interception sur un Wi-Fi public (attaque de l'homme du milieu) |
| **Application malveillante** | Lecture de données partagées, détournement de liens ou d'intentions |
| **Rétro-ingénieur** | Décompilation pour extraire des clés, comprendre l'API, cloner ou pirater l'application |
| **Utilisateur malveillant** | Manipulation des requêtes, contournement de règles (triche, fraude) |
| **Fournisseur tiers** | SDK qui collecte trop de données ou introduit une faille |

Adapter l'effort de protection à la **sensibilité des données** et au **risque métier** : une application bancaire et un jeu de quiz n'ont pas les mêmes exigences.

## 2. Protéger les données sur l'appareil

### 2.1 Ce qu'il ne faut jamais faire

- Stocker **mots de passe ou jetons en clair** (préférences, fichiers, base non chiffrée).
- Placer des **secrets dans le code** : clés d'API privées, identifiants de base de données, secrets OAuth. Tout ce qui est dans l'application est lisible par un attaquant motivé, même obfusqué.
- **Journaliser** des données sensibles (jetons, données personnelles) dans les logs de l'application, lisibles via les outils de débogage ou par d'autres outils.
- Laisser des **captures d'écran automatiques** exposer des données (aperçu dans le sélecteur d'applications).
- Copier des données sensibles dans le **presse-papiers**, accessible à d'autres applications.

### 2.2 Ce qu'il faut faire

- **Stockage sécurisé du système** (Keychain iOS, Keystore Android) pour les secrets, avec contrôle d'accès (biométrie, verrouillage de l'appareil).
- **Chiffrer** les bases ou fichiers contenant des données sensibles (SQLCipher, API de chiffrement du système), avec des clés protégées par le Keystore/Keychain, jamais incluses dans le binaire.
- **Minimiser** les données conservées localement et **limiter leur durée de vie** ; tout effacer à la déconnexion.
- **Masquer** le contenu sensible dans l'aperçu des tâches et désactiver les captures d'écran sur les écrans critiques si nécessaire.
- **Exclure** les secrets des sauvegardes automatiques.

### 2.3 Cryptographie : principes de prudence

- **Ne jamais inventer** son propre algorithme : utiliser les bibliothèques éprouvées.
- Choisir des algorithmes modernes (AES-GCM pour le chiffrement symétrique, SHA-256 ou plus pour le hachage, ECDSA/Ed25519 pour les signatures) et bannir MD5, SHA-1, DES.
- **Gestion des clés** : générer dans le matériel sécurisé quand c'est possible, prévoir la rotation.
- Les mots de passe se **hachent côté serveur** avec un algorithme dédié et lent (Argon2, bcrypt, scrypt), jamais avec un hachage rapide.

## 3. Sécuriser les communications

### 3.1 TLS obligatoire

Tout échange doit passer par **HTTPS (TLS 1.2 minimum, idéalement 1.3)**. Les systèmes bloquent par défaut le HTTP non chiffré (*App Transport Security* sur iOS, configuration de trafic en clair sur Android). Désactiver ces protections « pour tester » et oublier de les réactiver est une faute classique.

### 3.2 Épinglage de certificat (*certificate pinning*)

Principe : l'application ne fait confiance qu'à un certificat ou une clé publique précis, et non à n'importe quelle autorité reconnue par l'appareil. Cela contre les attaques où un certificat frauduleux est installé sur l'appareil.

- **Avantages** : protection renforcée contre l'interception.
- **Risques** : si le certificat change sans que l'application soit mise à jour, **toutes les connexions échouent**. Prévoir un **épinglage de clé publique** plutôt que de certificat complet, des **clés de secours**, et une stratégie de rotation.
- Utile surtout pour les applications à fort enjeu (banque, santé) ; à évaluer en coût/bénéfice pour les autres.

### 3.3 Autres bonnes pratiques

- **Valider toujours côté serveur** : l'application peut être contournée.
- **Limiter les débits** et détecter les abus côté serveur.
- **Ne pas exposer** plus d'informations que nécessaire dans les réponses d'API et les messages d'erreur.
- **Protéger les liens profonds et intentions** : valider les paramètres reçus, ne jamais exécuter d'action sensible sur la seule foi d'un lien (confirmation et authentification requises).
- **Prudence avec les WebViews** : désactiver JavaScript et l'accès aux fichiers s'ils ne sont pas nécessaires, charger uniquement du contenu de confiance, n'exposer aucune interface native inutile.

## 4. Protection du code et de l'application

### 4.1 Obfuscation et durcissement

- **Minification et obfuscation** (R8/ProGuard sur Android, outils d'obfuscation pour le code JavaScript compilé en bytecode) : rendent la lecture du code plus difficile, **sans l'empêcher**. C'est un ralentisseur, pas une protection absolue.
- **Suppression des symboles de débogage** et des journaux verbeux en production.
- **Chaînes sensibles** : éviter de les laisser lisibles dans le binaire.

### 4.2 Détection d'environnement compromis

- **Root / jailbreak** : l'appareil a perdu ses protections de base. Selon la sensibilité, on avertit, on restreint des fonctions, voire on refuse de fonctionner. Ces détections sont contournables, donc complémentaires, jamais uniques.
- **Débogueurs et instrumentation** (Frida), **émulateurs**, **applications falsifiées**.
- **Attestation d'intégrité** : *Play Integrity API* (Android) et *App Attest / DeviceCheck* (iOS) permettent au serveur de vérifier que la requête provient d'une application authentique, non modifiée, sur un appareil légitime.

### 4.3 Protéger les clés d'API

Les clés placées dans une application sont, par nature, exposées. Stratégies :

- **Ne jamais embarquer de secret privé** : déléguer les opérations sensibles à votre backend, qui appelle les services tiers avec ses propres secrets.
- Pour les clés qui doivent être côté client (cartographie, analytics) : **restreindre** leur usage (par identifiant d'application, par domaine, par quotas) pour limiter l'abus en cas de fuite.
- Prévoir la **révocation et la rotation**.

## 5. Chaîne d'approvisionnement et dépendances

Une application moderne repose sur des dizaines, parfois centaines de bibliothèques. Chacune est une surface d'attaque.

- **Auditer** les dépendances (`npm audit`, Dependabot, OWASP Dependency-Check) et corriger les vulnérabilités connues.
- **Épingler les versions** et utiliser des fichiers de verrouillage (*lockfiles*) ; attention aux paquets malveillants usurpant des noms proches (*typosquatting*) et aux mises à jour compromises.
- **Évaluer chaque SDK tiers** : quelles données collecte-t-il ? Quelles permissions ajoute-t-il ? Est-il maintenu ?
- **Maintenir à jour** les frameworks et dépendances : une faille connue et non corrigée est une invitation.
- **Sécuriser la chaîne de build** : secrets d'intégration continue protégés, signatures vérifiées, accès restreints.

## 6. Confidentialité et conformité

### 6.1 RGPD et protection des données

Pour toute application traitant des données de personnes situées dans l'Union européenne (le RGPD s'applique indépendamment de la localisation de l'éditeur), les principes essentiels sont :

- **Licéité et transparence** : base légale claire (consentement, contrat, intérêt légitime), information compréhensible.
- **Minimisation** : ne collecter que le nécessaire.
- **Limitation de finalité** et **durée de conservation** définie.
- **Droits des personnes** : accès, rectification, effacement (« droit à l'oubli »), portabilité, opposition. L'application doit prévoir, par exemple, une **fonction de suppression de compte** (d'ailleurs exigée par les stores).
- **Sécurité** et **notification des violations** de données dans un délai de 72 heures.
- **Protection dès la conception** (*privacy by design*) et par défaut.
- **Consentement** libre, éclairé, spécifique et révocable pour les traceurs non essentiels (analytics, publicité).

Des cadres comparables existent ailleurs : CCPA en Californie, LGPD au Brésil, loi tunisienne sur la protection des données personnelles (loi organique n° 2004-63) et son instance nationale, etc. Selon le public visé, plusieurs régimes peuvent se cumuler ; l'avis d'un juriste ou d'un délégué à la protection des données est précieux.

### 6.2 Exigences des stores

- **Politique de confidentialité** accessible dans l'application et sur la fiche du store.
- **Étiquettes de confidentialité** (*App Privacy* sur iOS, *Data Safety* sur Google Play) : déclaration détaillée des données collectées et de leur usage. Elles doivent correspondre à ce que **fait réellement l'application, SDK tiers compris**. Une fausse déclaration entraîne un rejet ou un retrait.
- **App Tracking Transparency** (iOS) : consentement explicite avant tout suivi publicitaire inter-applications.
- **Suppression de compte** déclenchable depuis l'application.
- **Contrôle des mineurs** et règles spécifiques pour les applications destinées aux enfants.

### 6.3 Données sensibles

Les **données de santé, biométriques, de localisation précise, financières, relatives aux enfants** ou à l'origine ethnique, aux opinions ou à la religion sont soumises à des règles renforcées. Elles exigent généralement un consentement explicite, une analyse d'impact et des mesures de sécurité accrues.

## 7. Sécurité dans le cycle de développement

- **Sécurité dès la conception** : modélisation des menaces au début, pas à la fin.
- **Revues de code** avec points de contrôle sécurité.
- **Analyse statique (SAST)** et **dynamique (DAST)** ; outils de scan de secrets dans les dépôts (ne jamais committer de clés).
- **Tests d'intrusion** avant la mise en production pour les applications sensibles.
- **Plan de réponse aux incidents** : savoir révoquer des jetons, forcer une mise à jour, prévenir les utilisateurs et les autorités.
- **Mise à jour forcée** : capacité à imposer une version minimale lorsqu'une faille critique est corrigée.

## 8. Résumé du chapitre

| À retenir | |
|---|---|
| Postulat | Le client est hostile : rien de secret dans l'application, validation côté serveur |
| Stockage | Keychain/Keystore pour les secrets, chiffrement des données sensibles, minimisation |
| Réseau | HTTPS partout ; épinglage de certificat avec stratégie de rotation |
| Code | Obfuscation = ralentisseur ; attestation d'intégrité pour vérifier le client |
| Dépendances | Audit, verrouillage de versions, évaluation des SDK |
| Conformité | RGPD, politique de confidentialité, étiquettes des stores, suppression de compte |

## 9. Pour aller plus loin

- Parcourir la liste de contrôle **OWASP MASVS** et évaluer une application sur deux ou trois critères.
- Décompiler votre propre application de test pour constater ce qu'un attaquant peut y lire.
- Rédiger le registre des données collectées par votre application et vérifier la cohérence avec les étiquettes de confidentialité des stores.

## 10. Dans React Native

La traduction de ces principes en React Native (contenu lisible du bundle, `expo-secure-store`, épinglage de certificat, attestation d'intégrité, WebViews) est présentée dans la **partie 2, étape 7** (`partie2-07-qualite-et-performance.md`). La gestion des secrets de build et des identifiants de signature figure dans l'**étape 8** (`partie2-08-build-deploiement-maintenance.md`).
