# Holy Bukasa Chat — version web (iPhone + Android), gratuite

À faire sur l'ORDINATEUR. Résultat : un lien à ouvrir dans Safari, puis « Sur l'écran d'accueil ».

## 1. Firebase (console.firebase.google.com, projet « Holy bukasa »)
- **Authentication** → Commencer → **E-mail/Mot de passe** → Activer → Enregistrer.
- **Firestore Database** → Créer → mode **production** → une région → Activer.
  Onglet **Règles** → tout effacer → coller le contenu de `firestore.rules` → **Publier**.
- (Facultatif) Storage : seulement pour la photo de profil. Peut exiger un forfait payant. Vous pouvez l'ignorer.

## 2. Ajouter l'application Web dans Firebase
Paramètres du projet ⚙ → « Ajouter une application » → icône **Web `</>`** → pseudo : Holy Bukasa Chat
→ NE cochez PAS « Hosting » → Enregistrer. Un bloc de code `firebaseConfig` s'affiche.

## 3. Copier 6 valeurs
Ouvrez `lib/firebase_options.dart` dans VS Code. Dans la section WEB, remplacez chaque `COLLER_ICI_...`
par la valeur du même nom dans firebaseConfig (gardez les guillemets). Enregistrez (Ctrl+S).

## 4. GitHub
1. Compte sur github.com → « New repository » → nom : `holy-bukasa-chat` → **Public** → Create.
   (Public est nécessaire pour la publication gratuite. Les clés web Firebase ne sont pas des mots de passe :
   la protection vient des règles Firestore.)
2. « uploading an existing file » → glissez TOUT le contenu du dossier du projet → Commit changes.
   Si le dossier `.github` manque : Add file → Create new file → nom `.github/workflows/deploy-web.yml` → collez le contenu.
3. **Settings → Pages → Source : GitHub Actions.**
4. Onglet **Actions** → « Publier la version web » → Run workflow. Attendez ~5 à 10 min (coche verte ✓).

Votre lien : `https://VOTRE-NOM-GITHUB.github.io/holy-bukasa-chat/`

## 5. Autoriser le lien dans Firebase (obligatoire)
Firebase → Authentication → **Paramètres** → **Domaines autorisés** → Ajouter `VOTRE-NOM-GITHUB.github.io`.

## 6. Sur l'iPhone
Safari → ouvrez le lien → bouton Partager (carré avec flèche) → **Sur l'écran d'accueil** → Ajouter.

## Si ça ne marche pas
Envoyez-moi une capture ou les dernières lignes d'erreur (onglet Actions → exécution en rouge).
Si les photos de profil ne s'affichent pas : un réglage unique sur Storage est nécessaire, je vous le donnerai.
