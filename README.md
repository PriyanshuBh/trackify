<a name="readme-top"></a>

<br />
<div align="center">
  <a href="https://github.com/priyanshubh/Trackify">
    <img src="https://cdn-icons-png.flaticon.com/512/2936/2936758.png" alt="Trackify Logo" width="80" height="80">
  </a>

  <h3 align="center">Trackify</h3>

  <p align="center">
    Smart Budget Manager & Expense Tracker
    <!-- <br />
    <a href="https://priyanshubharti.vercel.app"><strong>View Demo »</strong></a>
    <br /> -->
    <br />
    <a href="https://github.com/priyanshubh/Trackify">View Code</a>
    ·
    <a href="https://github.com/priyanshubh/Trackify/issues">Report Bug</a>
    ·
    <a href="https://github.com/priyanshubh/Trackify/issues">Request Feature</a>
  </p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Reanimated-FF4081?style=for-the-badge&logo=react&logoColor=white" alt="Reanimated" />
  <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" alt="Cloudinary" />
</div>

<br />

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#-about-the-project">About The Project</a></li>
    <li><a href="#-key-features">Key Features</a></li>
    <li><a href="#-tech-stack">Tech Stack</a></li>
    <li><a href="#-architecture">Architecture</a></li>
    <li><a href="#-getting-started">Getting Started</a></li>
    <li><a href="#-contributing">Contributing</a></li>
    <li><a href="#-contact">Contact</a></li>
  </ol>
</details>

---

## 🤖 About The Project

**Trackify** is a powerful cross-platform mobile application designed to help users master their finances. Built with **React Native** and **Expo**, it offers a seamless way to track daily income and expenses, manage multiple wallets, and visualize spending habits.

The app utilizes **Firebase** for real-time data synchronization and secure authentication. During beta testing with over **10 users**, Trackify received **95% positive feedback** and demonstrated a **20% improvement in tracking accuracy** through its intelligent categorization algorithms[cite: 34, 35].

<div align="center">
  <img src="./public/image.png" alt="App Screenshot" height="300" />
</div>

---

## 🔥 Key Features

- **💰 Multi-Wallet Management**
 Create and organize separate wallets (e.g., Cash, Bank, Savings) to keep finances structured and accessible.

- **📊 Visual Data Analytics**
 Provides comprehensive statistical insights with data visualization, allowing users to analyze spending trends over time.

- **🤖 Intelligent Categorization**
 Engineered smart algorithms that automatically categorize expenses, improving tracking accuracy by **20%** compared to manual entry.

- **🧾 Receipt Management**
 Integrated **Cloudinary** to allow users to upload and store images of receipts directly within transaction records.

- **🔐 Real-Time Security**
 Powered by **Firebase**, featuring secure authentication, session management, and a real-time database for instant updates across devices.

- **🎨 Smooth UX/UI**
 Utilizes **React Native Reanimated** to deliver fluid animations and a responsive, user-friendly interface.

---

## ⚙️ Tech Stack

| Category | Technology | Description |
| :--- | :--- | :--- |
| **Framework** | <img src="https://img.shields.io/badge/React_Native-20232A?style=flat&logo=react&logoColor=61DAFB"/> <img src="https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white"/> | Cross-platform mobile development framework. |
| **Backend & Auth** | <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black"/> | Real-time database, authentication, and backend-as-a-service. |
| **Media** | <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat&logo=cloudinary&logoColor=white"/> | Cloud storage optimization for receipt images. |
| **Animation** | <img src="https://img.shields.io/badge/Reanimated-FF4081?style=flat&logo=react&logoColor=white"/> | Library for building high-performance animations. |

---

## 🏗 Architecture

```mermaid
graph TD
    subgraph User Device
        App[Trackify Mobile App]
    end

    subgraph Backend Services
        Auth[Firebase Auth]
        DB[Firebase Realtime DB]
        Storage[Cloudinary]
    end

    App -->|Sign In/Up| Auth
    App -->|Sync Data| DB
    DB -->|Push Updates| App
    App -->|Upload Receipts| Storage
    Storage -->|Image URL| App

```

---

## 🧰 Getting Started

Follow these steps to set up the project locally on your machine.

### Prerequisites

* **Node.js** (v18+)
* **Expo Go** app installed on your physical device (iOS/Android) or an Emulator.

### Installation

1. **Clone the repository**
```bash
git clone [https://github.com/priyanshubh/Trackify.git](https://github.com/priyanshubh/Trackify.git)
cd Trackify

```


2. **Install dependencies**
```bash
npm install
# or
yarn install

```


3. **Environment Variables**
Create a `.env` file in the root directory and add your Firebase and Cloudinary keys:
```env
EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name

```


4. **Start the application**
```bash
npx expo start

```


Scan the QR code with the Expo Go app to run it on your phone.

---

## 🔧 Contributing

Contributions are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/NewFeature`)
3. Commit your Changes (`git commit -m 'Add NewFeature'`)
4. Push to the Branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

---

## 🚀 Follow Me


<div align="center">
  <a href="https://github.com/priyanshubh">
    <img src="https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/priyanshu-bharti">
    <img src="https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://priyanshubharti.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
</div>

<br />
<p align="center">Built with ❤️ by <a href="https://www.google.com/search?q=https://github.com/priyanshubh">Priyanshu Bharti</a></p>

```

```