# Affordable Bundles GH 🇬🇭

A web platform for selling affordable data bundles (MTN, Telecel, Tigo Big-Time, Tigo I-Share) and handling AFA membership registrations.  
Built with **React (Vite)**, **Firebase Authentication & Firestore**, and **Paystack** for secure payments.  

---

## 🚀 Features
- 🔑 User authentication (Sign up / Login) with Firebase  
- 📦 Buy affordable bundles (MTN, Telecel, Tigo Big-Time, Tigo I-Share)  
- 💳 Payments powered by **Paystack**  
- 📝 AFA membership registration form  
- 👨‍💼 Admin Panel (only for store admins)  
- 📱 Mobile-friendly design  

---

## 🛠️ Tech Stack
- [React (Vite)](https://vitejs.dev/)
- [Firebase (Auth + Firestore)](https://firebase.google.com/)
- [Paystack Payments](https://paystack.com/)
- [TailwindCSS](https://tailwindcss.com/)
- Deployed with [Vercel](https://vercel.com/)

---

## 📦 Installation (Local Setup)

1. **Clone the repo**
   ```bash
   git clone https://github.com/YOUR-USERNAME/affordable-bundles-gh.git
   cd affordable-bundles-gh
   npm install
   VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id

VITE_PAYSTACK_PUBLIC_KEY=your_paystack_public_key
