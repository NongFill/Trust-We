# Trust-We

> 🚧 **Status: In development.** Core booking flow works. Online payments are not finished yet.

**Trust-We** is a mobile app that connects people who need to store their bags or belongings with nearby shops that offer storage. Users find a storage spot on a live map, book by bag size and duration, and track the order. Shop owners register their location and manage incoming orders and income from their own dashboard.

Built with **React Native (Expo)** and **Firebase**. Runs on iOS and Android.

---

## ✨ Features

### 👤 For users
- 🗺️ **Map search**: see storage shops near your current location, or search a specific area
- 🏪 **Shop details**: view a shop's profile, address, opening hours, and get directions in Maps
- 🧳 **Booking**: choose bag size (small / medium / large), quantity, and number of hours, with the price calculated automatically
- 💳 **Payment options**: cash, PromptPay QR, TrueMoney, and credit/debit card via Stripe *(online payments are in progress)*
- 📜 **Order history**: follow the status of each order, from pending through to completed
- 👤 **Profile**: edit personal information from the side drawer

### 🏪 For shop owners (service providers)
- 📝 **4-step sign-up**: account, address and map pin, opening hours, and confirmation
- 📥 **Order management**: accept incoming storage requests and mark them as received and completed
- 💰 **Income dashboard**: see total earnings and statistics from completed orders
- 🕒 **Opening hours**: set and update when the shop is available

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Mobile app | React Native 0.81, Expo SDK 54, React Navigation 7 |
| Maps & location | react-native-maps, expo-location |
| Auth & database | Firebase Authentication, Cloud Firestore |
| File storage | Firebase Storage |
| Backend | Firebase Cloud Functions (Node.js / Express) |
| Payments | Stripe, PromptPay QR (`promptpay-qr`), TrueMoney *(in progress)* |

---

## 📁 Project Structure

```
Trust-We/
├── App.js                  # Entry point and navigation stack
├── UserDrawer.js           # Side drawer navigation for users
├── screen_user/            # User screens (map, booking, payment, history)
├── screen_serve/           # Shop owner screens (sign-up, dashboard, orders)
│   └── Detail_Home.js/     # Order, history and income detail screens
├── components/             # Shared components (drawer content, edit profile)
├── Database/
│   └── firebaseConfig.js   # Firebase client configuration
├── functions/              # Firebase Cloud Functions (backend APIs)
├── assets/                 # Logos and payment icons
└── Rule(Firebase)          # Firestore security rules
```

---

## 🗄️ Data Model (Firestore)

```
users/{userId}
  ├── orders/{orderId}      # Orders placed by the user
  └── history/{historyId}   # Completed orders

serve/{storeId}             # Shop profile, location and opening hours
  ├── orders/{orderId}      # Incoming orders for the shop
  └── history/{historyId}   # Completed orders and income
```

---
