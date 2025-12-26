# Configuration Firebase pour Flutter Credit App

## 🔥 Étape 1 : Créer un projet Firebase

1. Aller sur [Firebase Console](https://console.firebase.google.com/)
2. Cliquer sur **"Ajouter un projet"**
3. Nommer votre projet (ex: `credit-app`)
4. (Optionnel) Activer Google Analytics
5. Cliquer sur **"Créer un projet"**

## 📊 Étape 2 : Activer Firestore Database

1. Dans le menu de gauche, cliquer sur **"Firestore Database"**
2. Cliquer sur **"Créer une base de données"**
3. Choisir **"Démarrer en mode production"**
4. Choisir un emplacement (ex: `europe-west3`)
5. Cliquer sur **"Activer"**

### Configurer les règles de sécurité

Pour le développement, utilisez ces règles (⚠️ **À NE PAS utiliser en production**) :

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

Pour la production, utilisez des règles plus strictes :

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Clients
    match /clients/{clientId} {
      allow read, write: if request.auth != null;
    }
    
    // Demandes de crédit
    match /credit_applications/{applicationId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## 📱 Étape 3 : Ajouter une application Flutter

### Option A : Utiliser FlutterFire CLI (Recommandé)

C'est la méthode la plus simple et automatique.

```bash
# Installer FlutterFire CLI
dart pub global activate flutterfire_cli

# Se connecter à Firebase (va ouvrir le navigateur)
firebase login

# Configurer Firebase pour Flutter
cd flutter_credit_app
flutterfire configure
```

**Sélectionner :**
1. Votre projet Firebase
2. Les plateformes (Android, iOS, Web, etc.)
3. Le bundle ID / package name

Cela va :
- Créer le fichier `lib/firebase_options.dart`
- Configurer automatiquement iOS et Android
- Télécharger les fichiers de configuration

### Option B : Configuration manuelle

#### Pour Android

1. Dans Firebase Console, cliquer sur l'icône **Android**
2. Renseigner le package name : `com.example.flutter_credit_app`
3. (Optionnel) SHA-1 de debug certificate
4. Télécharger `google-services.json`
5. Placer `google-services.json` dans `android/app/`

Modifier `android/build.gradle` (projet root) :

```gradle
buildscript {
    dependencies {
        // Ajouter cette ligne
        classpath 'com.google.gms:google-services:4.4.0'
    }
}
```

Modifier `android/app/build.gradle` :

```gradle
// Ajouter à la fin du fichier
apply plugin: 'com.google.gms.google-services'
```

#### Pour iOS

1. Dans Firebase Console, cliquer sur l'icône **iOS**
2. Renseigner le bundle ID : `com.example.flutterCreditApp`
3. Télécharger `GoogleService-Info.plist`
4. Dans Xcode, ouvrir `ios/Runner.xcworkspace`
5. Glisser-déposer `GoogleService-Info.plist` dans `Runner/Runner`
6. Cocher **"Copy items if needed"**

## 🔧 Étape 4 : Activer Firebase dans le code

Dans `lib/main.dart`, décommenter :

```dart
import 'firebase_options.dart'; // Ajouter cet import

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Décommenter ces lignes
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  
  runApp(const MyApp());
}
```

## ✅ Étape 5 : Tester la connexion

```bash
flutter run
```

Si tout est bien configuré, l'application va :
1. Se connecter à Firebase
2. Initialiser Firestore
3. Afficher l'écran de connexion

### Debug Firebase

Pour voir les logs Firebase :

```bash
# Android
flutter run --verbose

# iOS
flutter run --verbose
```

## 🔐 Étape 6 : (Optionnel) Ajouter Firebase Authentication

Pour une vraie authentification admin :

1. Dans Firebase Console, aller sur **"Authentication"**
2. Cliquer sur **"Commencer"**
3. Activer **"E-mail/Password"**
4. Créer un utilisateur admin manuellement

Modifier `lib/services/firebase_service.dart` pour utiliser Firebase Auth au lieu de l'authentification hardcodée.

## 📝 Collections Firestore à créer

Les collections seront créées automatiquement lors de la première insertion. Mais vous pouvez les créer manuellement pour tester :

### Collection `clients`

Exemple de document :
```json
{
  "nom": "Jean Dupont",
  "email": "jean@example.com",
  "telephone": "+212600000000",
  "age": 35,
  "status": "ACTIF",
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

### Collection `credit_applications`

Exemple de document :
```json
{
  "clientId": "abc123",
  "clientNom": "Jean Dupont",
  "age": 35,
  "monthlyIncome": 7000,
  "realEstateLoans": 1,
  "dependents": 0,
  "montantDemande": 50000,
  "dureeMois": 60,
  "consentement": true,
  "revolvingUtilization": 0.45,
  "past30Days": 0,
  "debtRatio": 0.3,
  "openCredits": 5,
  "past90Days": 0,
  "past60Days": 0,
  "probabilityDefault": 0.15,
  "solvable": true,
  "aiPredictionDate": "2024-01-15T10:30:00Z",
  "status": "ACCEPTE",
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

## 🐛 Troubleshooting

### Erreur : "DefaultFirebaseOptions is not defined"

**Solution** : Exécuter `flutterfire configure` ou créer manuellement `firebase_options.dart`

### Erreur : "google-services.json not found"

**Solution** : 
1. Télécharger `google-services.json` depuis Firebase Console
2. Le placer dans `android/app/`
3. Rebuild l'application

### Erreur : "PERMISSION_DENIED"

**Solution** : Vérifier les règles Firestore. Pour le développement, autoriser tout le monde (voir ci-dessus)

### L'app crash au démarrage

**Solution** : 
1. Vérifier que Firebase est bien initialisé dans `main.dart`
2. Vérifier les logs : `flutter run --verbose`
3. Nettoyer et rebuilder : `flutter clean && flutter run`

## 🚀 Prêt !

Votre application Flutter est maintenant connectée à Firebase ! Vous pouvez maintenant créer des demandes de crédit et les voir apparaître en temps réel dans Firestore.
