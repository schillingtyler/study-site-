# StudySync

This is a React + Firebase study app that allows users to:

- Sign in with Google
- Create and share study sets by uploading links or manual input
- Study with flashcards, quizzes, and memorization modes
- Host and join real-time multiplayer study games with lobby, timer, and kicking features
- View global leaderboard and user profiles with stats
- Dark theme included using Tailwind CSS

## Setup

1. Replace `src/firebaseConfig.js` with your Firebase config (see Firebase Console).
2. Run `npm install` to install dependencies.
3. Run `npm start` to launch the app locally.

## Notes

- Some features like fetching URLs depend on CORS and may require a proxy.
- The full source code is inside the `src` folder.
- This project uses Firebase Firestore for data storage and Firebase Auth for Google sign-in.

