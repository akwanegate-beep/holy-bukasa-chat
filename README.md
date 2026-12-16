# Holy Bukasa Chat — Created by Holy Bukasa

**Pour démarrer : lisez GUIDE_WEB.md** (version web, iPhone + Android, gratuite).
Les sections ci-dessous concernent les applications natives (plus tard).

# Holy Bukasa Chat — Created by Holy Bukasa

Version 1.0 — Phase 1 (messagerie de base fonctionnelle)

## Ce qui est réellement fonctionnel dans cette Phase 1
Inscription / connexion (Firebase Auth), profil + photo (Storage), conversations privées en temps réel
(Firestore), confirmation de lecture (✓ / ✓✓ bleu), indicateur en ligne / « vu à », recherche de contacts,
blocage / déblocage (appliqué côté client ET dans les règles Firestore), mode sombre / clair,
confidentialité (masquer le statut en ligne), page Paramètres, page À propos, logo HB.

## Pas encore développé (affiché comme « bientôt » dans l'app)
Phase 2 : notifications push (FCM + Cloud Function), appels audio/vidéo (WebRTC + signalisation Firestore).
Phase 3 : messages vocaux, photos/vidéos/documents, groupes, statuts 24 h, emojis/autocollants.

## Limites connues de la Phase 1
- « En ligne » est mis à jour par l'état de l'app (premier plan / arrière-plan). Si l'app est tuée brutalement
  ou perd le réseau, l'utilisateur peut rester « en ligne » : correctif prévu (Realtime Database onDisconnect
  ou Cloud Function).
- Les messages sont protégés par TLS et les règles d'accès Firebase, mais ne sont PAS chiffrés de bout en bout.
- Le champ « blocked » des profils est lisible par les utilisateurs connectés (nécessaire aux règles actuelles).

## 1. Prérequis
- Flutter SDK 3.22+ (`flutter doctor` sans erreur) ; Android Studio ; pour iOS : un Mac avec Xcode + compte Apple Developer.
- Un compte Google pour Firebase.

## 2. Créer le projet Flutter et y copier le code
```bash
flutter create --org com.holybukasa --project-name holy_bukasa_chat holy_bukasa_chat_app
```
Copiez dans ce nouveau dossier : `lib/`, `assets/`, `pubspec.yaml`, `firestore.rules`, `storage.rules` (remplacez l'existant).
```bash
cd holy_bukasa_chat_app
flutter pub get
```

## 3. Configuration Firebase
1. https://console.firebase.google.com → « Ajouter un projet » (ex. holy-bukasa-chat).
2. Build → Authentication → Commencer → activer **E-mail/Mot de passe**.
3. Build → Firestore Database → Créer (mode production, région proche de vos utilisateurs).
4. Build → Storage → Commencer.
5. Installez les outils puis liez l'app :
```bash
npm install -g firebase-tools
dart pub global activate flutterfire_cli
firebase login
flutterfire configure     # choisissez le projet, cochez Android + iOS
```
Cela génère `lib/firebase_options.dart` (obligatoire, l'app ne compile pas sans lui).
6. Publiez les règles de sécurité :
```bash
firebase init firestore storage   # acceptez les fichiers firestore.rules et storage.rules existants
firebase deploy --only firestore:rules,storage
```

## 4. Réglages plateformes
**Android** : dans `android/app/build.gradle`, mettez `minSdkVersion 23` (ou `minSdk = 23`).
**iOS** : dans `ios/Runner/Info.plist`, ajoutez :
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Choisir votre photo de profil.</string>
```
Puis `cd ios && pod install`.
Nom affiché : Android → `android/app/src/main/AndroidManifest.xml` `android:label="Holy Bukasa Chat"` ;
iOS → `Info.plist` clé `CFBundleDisplayName` = `Holy Bukasa Chat`.

## 5. Tester
```bash
flutter run
```
Testez avec **deux comptes** sur deux appareils/émulateurs : inscription, recherche par nom, envoi de messages,
lecture (✓✓ bleu), blocage, mode sombre.

## 6. Générer l'APK Android
```bash
flutter build apk --release                 # build/app/outputs/flutter-apk/app-release.apk
flutter build appbundle --release           # .aab pour Google Play
```
Pour publier : créez une clé de signature (`keytool -genkey -v -keystore hb.jks -keyalg RSA -keysize 2048 -validity 10000 -alias hb`)
et configurez `key.properties` (doc Flutter : « Build and release an Android app »).

## 7. Générer l'app iOS (sur Mac uniquement)
```bash
flutter build ipa --release
```
Ouvrez `ios/Runner.xcworkspace` dans Xcode → Signing & Capabilities → votre Team → Product → Archive → Distribute (TestFlight / App Store).

## 8. Icône de l'app
`assets/logo_hb.svg` est le logo HB. Exportez-le en PNG 1024×1024 puis utilisez le paquet `flutter_launcher_icons`.
