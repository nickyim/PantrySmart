# PantrySmart

A pantry inventory tracker built with Next.js. Add items, adjust quantities, search your pantry, and keep everything synced in the cloud.

**Live site:** https://pantry-smart.vercel.app

## Features

- Add, increment, decrement and remove pantry items
- Search the pantry by item name
- Data stored in Firebase Firestore
- Material UI interface

## Tech Stack

- Next.js 14 (React 18)
- Material UI
- Firebase Firestore

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env.local` file with your Firebase project settings:
   ```
   NEXT_PUBLIC_FIREBASE_API_KEY=
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=
   NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
   NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
   NEXT_PUBLIC_FIREBASE_APP_ID=
   ```
3. Start the dev server:
   ```bash
   npm run dev
   ```
   Then open http://localhost:3000.
