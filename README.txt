KOREAN SMART VOCABULARY V2.0

Included:
- Firebase Email/Password and Google sign-in
- Cloud Firestore storage at users/{uid}/words/{wordId}
- Personal word lists, search, JSON import/export
- Flashcards and spaced repetition (Forgot 10 minutes; Hard 1 day; Remember 1/3/7/14/30 days)
- Korean speech using browser text-to-speech is not yet included in this rebuild.
- PWA shell files for HTTPS hosting

IMPORTANT SETUP:
1. Firebase Console > Authentication > Sign-in method:
   Enable Email/Password and Google. For Google, select a support email.
2. Firestore database must exist.
3. Firestore Rules must allow only an authenticated user to access their own path:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/words/{wordId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}

4. Authentication > Settings > Authorized domains:
   Add the HTTPS hosting domain you use (Firebase Hosting usually adds its own domain).
5. Upload index.html, manifest.webmanifest and sw.js to an HTTPS host.
   Opening index.html directly from My Files will not enable PWA installation or Google sign-in.
6. The app uses Firebase Web SDK via CDN. The Firebase web config is included in index.html.
   Firebase Web apiKey is a public client identifier, not a private server key. Never publish service-account private keys.
7. This is a starter app. Cloud sync starts only after it is hosted on HTTPS and sign-in succeeds.
