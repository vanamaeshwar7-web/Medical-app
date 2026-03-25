# 🏥 Medical Health App - Setup Guide

This guide will help you set up the Medical Health App project on your local development environment.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

### 1. Node.js and npm
- **Node.js** (v16 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)

To verify installation:
```bash
node --version
npm --version
```

### 2. Expo CLI
```bash
npm install -g @expo/cli
```

### 3. Development Tools
- **Android Studio** (for Android development)
- **Xcode** (for iOS development, macOS only)
- **Expo Go** app on your mobile device

## 🚀 Project Setup

### Step 1: Install Node.js
If you haven't installed Node.js yet:

1. Go to [https://nodejs.org/](https://nodejs.org/)
2. Download the LTS version
3. Run the installer and follow the setup wizard
4. Restart your terminal/command prompt

### Step 2: Create the Project
Once Node.js is installed, you can create the project:

```bash
# Navigate to your desired directory
cd /path/to/your/projects

# Create the Expo project
npx create-expo-app@latest medical-health-app --template blank-typescript

# Navigate to the project directory
cd medical-health-app
```

### Step 3: Install Dependencies
Replace the existing `package.json` with the one provided in this project, then install dependencies:

```bash
# Install all dependencies
npm install

# Install additional dependencies if needed
npm install @reduxjs/toolkit react-redux
npm install @react-navigation/native @react-navigation/stack @react-navigation/bottom-tabs
npm install react-native-elements react-native-vector-icons
npm install expo-camera expo-image-picker expo-file-system
npm install expo-local-notifications expo-notifications
npm install expo-secure-store expo-crypto
npm install @react-native-async-storage/async-storage
npm install expo-calendar expo-contacts
npm install expo-auth-session expo-crypto
npm install expo-device expo-constants
npm install expo-linking expo-web-browser
npm install expo-image-manipulator
npm install expo-media-library
npm install expo-permissions
npm install expo-sensors
npm install expo-haptics
npm install expo-av
npm install expo-barcode-scanner
npm install expo-print
npm install expo-sharing
npm install expo-sqlite
npm install expo-task-manager
npm install expo-background-fetch
npm install expo-location
npm install expo-battery
npm install expo-network
npm install expo-application
npm install expo-screen-orientation
npm install expo-splash-screen
npm install expo-status-bar
npm install expo-system-ui
npm install expo-updates
npm install expo-linear-gradient
npm install expo-blur
npm install expo-keep-awake
npm install firebase
```

### Step 4: Configure Firebase

1. **Create a Firebase Project:**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click "Add project"
   - Enter project name: "Medical Health App"
   - Follow the setup wizard

2. **Enable Authentication:**
   - In Firebase Console, go to Authentication
   - Click "Get started"
   - Enable Email/Password authentication
   - Enable Google Sign-In (optional)
   - Enable Apple Sign-In (optional)

3. **Enable Firestore Database:**
   - Go to Firestore Database
   - Click "Create database"
   - Choose "Start in test mode"
   - Select a location close to your users

4. **Get Firebase Configuration:**
   - Go to Project Settings
   - Scroll down to "Your apps"
   - Click the web app icon (</>)
   - Register your app
   - Copy the configuration object

5. **Create Environment File:**
   Create a `.env` file in the root directory:
   ```
   EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key
   EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
   EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   EXPO_PUBLIC_FIREBASE_APP_ID=your_app_id
   ```

### Step 5: Configure Google Cloud Vision API

1. **Create Google Cloud Project:**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one

2. **Enable Cloud Vision API:**
   - Go to APIs & Services > Library
   - Search for "Cloud Vision API"
   - Click "Enable"

3. **Create Service Account:**
   - Go to APIs & Services > Credentials
   - Click "Create credentials" > "Service account"
   - Fill in the details
   - Download the JSON key file

4. **Add API Key to Environment:**
   Add to your `.env` file:
   ```
   EXPO_PUBLIC_GOOGLE_CLOUD_API_KEY=your_google_cloud_api_key
   ```

### Step 6: Configure App Icons and Splash Screen

1. **Replace App Icons:**
   - Replace `src/assets/icon.png` with your app icon (1024x1024)
   - Replace `src/assets/adaptive-icon.png` with your adaptive icon (1024x1024)
   - Replace `src/assets/favicon.png` with your favicon (48x48)

2. **Replace Splash Screen:**
   - Replace `src/assets/splash.png` with your splash screen image

### Step 7: Run the App

```bash
# Start the development server
npx expo start

# For Android
npx expo start --android

# For iOS
npx expo start --ios
```

## 📱 Testing the App

### Using Expo Go
1. Install Expo Go on your mobile device
2. Scan the QR code from the terminal
3. The app will load on your device

### Using Emulators
1. **Android Emulator:**
   - Open Android Studio
   - Go to AVD Manager
   - Create and start an emulator
   - Run `npx expo start --android`

2. **iOS Simulator (macOS only):**
   - Open Xcode
   - Go to Xcode > Open Developer Tool > Simulator
   - Run `npx expo start --ios`

## 🔧 Development Workflow

### 1. Making Changes
- Edit files in the `src` directory
- Changes will automatically reload in the app
- Use hot reload for faster development

### 2. Adding New Features
- Create new screens in `src/screens/`
- Add navigation routes in `src/navigation/`
- Create Redux slices in `src/store/slices/`
- Add services in `src/services/`

### 3. Testing
```bash
# Run tests
npm test

# Run linting
npm run lint

# Type checking
npm run type-check
```

## 🚀 Building for Production

### 1. Build for Android
```bash
# Build APK
eas build --platform android

# Or build AAB for Play Store
eas build --platform android --profile production
```

### 2. Build for iOS
```bash
# Build for iOS
eas build --platform ios
```

### 3. Publish Updates
```bash
# Publish OTA update
expo publish
```

## 🔒 Security Considerations

### 1. Environment Variables
- Never commit `.env` files to version control
- Use different API keys for development and production
- Rotate API keys regularly

### 2. Firebase Security Rules
Set up proper Firestore security rules:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /prescriptions/{prescriptionId} {
      allow read, write: if request.auth != null && 
        request.auth.uid == resource.data.userId;
    }
  }
}
```

### 3. API Key Security
- Use environment variables for all API keys
- Implement proper authentication
- Use HTTPS for all API calls

## 🐛 Troubleshooting

### Common Issues

1. **Node.js not found:**
   - Reinstall Node.js
   - Restart your terminal
   - Check PATH environment variable

2. **Expo CLI not found:**
   ```bash
   npm install -g @expo/cli
   ```

3. **Firebase configuration errors:**
   - Check your `.env` file
   - Verify Firebase project settings
   - Ensure all required services are enabled

4. **Permission errors:**
   - Grant camera permissions in device settings
   - Check app permissions in device settings

5. **Build errors:**
   - Clear cache: `expo r -c`
   - Delete node_modules and reinstall
   - Check for conflicting dependencies

### Getting Help

1. Check the [Expo documentation](https://docs.expo.dev/)
2. Check the [React Native documentation](https://reactnative.dev/)
3. Check the [Firebase documentation](https://firebase.google.com/docs)
4. Create an issue in the project repository

## 📚 Next Steps

After setting up the project:

1. **Implement Core Features:**
   - Complete authentication flow
   - Implement prescription scanning
   - Add medication management
   - Set up notifications

2. **Add AI Features:**
   - Integrate OCR for prescription scanning
   - Add medication suggestions
   - Implement health monitoring

3. **Enhance User Experience:**
   - Add animations and transitions
   - Implement dark mode
   - Add accessibility features

4. **Testing and Deployment:**
   - Write unit tests
   - Perform integration testing
   - Deploy to app stores

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

---

**Note**: This app handles sensitive medical information. Ensure compliance with local healthcare regulations and data protection laws (HIPAA, GDPR, etc.). 