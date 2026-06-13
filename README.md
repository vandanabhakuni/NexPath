# NexPath – Smart Career Preparation Platform

NexPath is a centralized platform designed to help students and job seekers prepare for their careers through personalized roadmaps, mock tests, and community engagement.

## Firebase Authentication Setup

This project uses Firebase Authentication for user management. Follow these steps to initialize and configure it:

### 1. Configuration File
The application expects a `firebase-applet-config.json` file in the root directory. This file should contain your Firebase project credentials:

```json
{
  "apiKey": "YOUR_API_KEY",
  "authDomain": "YOUR_PROJECT_ID.firebaseapp.com",
  "projectId": "YOUR_PROJECT_ID",
  "storageBucket": "YOUR_PROJECT_ID.appspot.com",
  "messagingSenderId": "YOUR_SENDER_ID",
  "appId": "YOUR_APP_ID",
  "firestoreDatabaseId": "(default)"
}
```

### 2. Initialization Code
Firebase is initialized in `src/lib/firebase.ts`. The following code sets up the core services:

```typescript
import { initializeApp } from 'firebase/app';
import { getAuth, GoogleAuthProvider } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';
import firebaseConfig from '../../firebase-applet-config.json';

// Initialize Firebase App
const app = initializeApp(firebaseConfig);

// Initialize Firebase Authentication
export const auth = getAuth(app);

// Initialize Firestore Database
export const db = getFirestore(app, firebaseConfig.firestoreDatabaseId);

// Configure Google Auth Provider
export const googleProvider = new GoogleAuthProvider();
```

### 3. Usage in React
The application uses a `AuthProvider` component (found in `src/components/auth/AuthProvider.tsx`) to manage the authentication state globally.

To sign in with Google:
```typescript
import { signInWithPopup } from 'firebase/auth';
import { auth, googleProvider } from './lib/firebase';

const handleSignIn = async () => {
  try {
    await signInWithPopup(auth, googleProvider);
  } catch (error) {
    console.error("Authentication error:", error);
  }
};
```

### 4. Security Rules
Ensure your `firestore.rules` are deployed to protect user data. The project includes a pre-configured `firestore.rules` file that restricts data access based on user ownership.

## Features
- **Smart Roadmap Generator**: AI-powered personalized career paths.
- **Mock Tests**: Industry-standard timed assessments.
- **Community Forum**: Discussion boards for career advice and technical help.
- **AI Resume Analyzer**: Feedback on your resume using Gemini AI.
- **Gamification**: Earn points and level up as you complete tasks.
