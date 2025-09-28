# 🚀 Next.js + Firebase + Tailwind Starter

This is a **Next.js 13+ project** integrated with **Firebase**, **Tailwind CSS**, and **TypeScript**, built for modern full-stack web applications.

---

## 🛠 Features
- ⚡ Next.js 13+ (App Router)
- 🎨 Tailwind CSS for styling
- 🔥 Firebase (Auth, Firestore, Storage)
- 🧩 Radix UI + Lucide Icons (UI components)
- 🤖 Genkit AI (optional, for AI features)
- ✅ TypeScript support

---

## 📂 Project Structure
```

my-app/
├── app/                 # Next.js App Router pages & API routes
│   ├── api/             # API routes (e.g. Firebase endpoints)
│   ├── globals.css      # Global styles
│   └── page.tsx         # Homepage
├── components/          # Reusable UI components
├── firebase/            # Firebase configuration
│   └── firebaseConfig.ts
├── public/              # Static assets
├── tailwind.config.ts   # Tailwind CSS config
├── tsconfig.json        # TypeScript config
├── package.json         # Dependencies & scripts
└── README.md            # Project documentation

````

---

## 🔧 Setup & Installation

### 1. Clone the repo
```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
````

### 2. Install dependencies

```bash
npm install
```

### 3. Configure Firebase

* Go to [Firebase Console](https://console.firebase.google.com/)
* Create a new project
* Enable **Authentication**, **Firestore**, and **Storage** (as needed)
* Copy the project config and paste it into `firebase/firebaseConfig.ts`

```ts
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID",
};
```

### 4. Run the development server

```bash
npm run dev
```

Now open [http://localhost:3000](http://localhost:3000).

---

## ⚡ Firebase Example

### Firestore Usage

```ts
import { db } from "@/firebase/firebaseConfig";
import { collection, addDoc } from "firebase/firestore";

const addUser = async () => {
  await addDoc(collection(db, "users"), {
    name: "Jithu",
    email: "jithu@example.com",
  });
};
```

### Authentication Example

```ts
import { auth } from "@/firebase/firebaseConfig";
import { createUserWithEmailAndPassword } from "firebase/auth";

const signUp = async () => {
  await createUserWithEmailAndPassword(auth, "test@email.com", "password123");
};
```

---

## 🚀 Deployment

### Deploy to Vercel

The easiest way:

1. Push your code to GitHub
2. Import repo in [Vercel](https://vercel.com)
3. Deploy 🎉

### Deploy to Firebase Hosting

```bash
firebase init hosting
firebase deploy
```


