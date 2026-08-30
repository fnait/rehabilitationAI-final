# RehabilitationCV
**Current version:** `0.16.9`
RehabilitationCV is a React + Vite web application for at-home rehabilitation, featuring patient and doctor roles, CV-based exercise analysis (MediaPipe), and progress tracking stored in Firebase/Firestore.

## Stack
- Frontend: React, Vite, React Router, i18next
- Movement CV analysis: MediaPipe Pose Landmarker
- Backend/data: Firebase Auth + Firestore

## Running the frontend
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

## Environment variables (`frontend/.env`)
```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

## Brief flow
- **Patient:** sign in/register → Dashboard → individual exercises or a pre-built workout → results saved → Progress.
- **Doctor:** Doctor Dashboard → view patients → patient page with results → create/edit an assigned plan.

## Firestore collections
`users`, `exerciseResults`, `workoutResults`, `assignedPlans`, `personalPlans`.

## Doctor role
The role is set via the `role` field on the user's document in `users` (`"doctor"` for a doctor).

## Important limitations and notes
- Camera video is **not stored** and **not sent** to Firestore; only exercise results/metadata are saved.
- The CV analysis in this project is a **prototype/MVP** and **is not a medical diagnostic tool**.
- The thesis version uses a simplified model for doctor-to-patient access. A production version would need explicit assignment of patients to doctors.
- In the current version, the pre-built workout works as an MVP scenario, and the accuracy of step-by-step counting depends on the user performing exercises correctly.
