# ParkFlow AI

A smart parking system that recognises drivers by face, opens the gate and finds free parking slots with AI. It combines a mobile-ready web app, a Node.js server and a Raspberry Pi with two cameras.

> The source code is in `park-flow-ai.zip`. Extract it to get the three parts described below.

## Features

**Gate**
- Face matching from a live Raspberry Pi camera
- A servo gate that opens for a registered driver
- Entry, exit and parking payment recorded automatically

**Parking slots**
- An overhead camera checks slots every 60 seconds
- Gemini marks each slot as free or occupied
- Live slot counts for two parking areas

**Driver account**
- Face enrolment and national ID (NID) reading
- Vehicle management, with number plate reading that supports Bangla
- Vehicle type recognition
- E-wallet with Stripe top-ups, transactions and parking history

## How it works

```mermaid
flowchart LR
  C1[Slot camera] --> P[Raspberry Pi]
  C2[Gate camera] --> P
  P --> G[Servo gate]
  P <-->|REST and Socket.IO| S[Node.js server]
  S --> V[Vertex AI Gemini]
  S --> F[Face matching]
  S <--> D[(MongoDB)]
  S <-->|REST and Socket.IO| A[Web and Android app]
```

## Built with

| Part | Technology |
|---|---|
| App | React, Vite, Tailwind CSS, Capacitor, Firebase Authentication |
| Server | Node.js, Express, Socket.IO, MongoDB, face-api, Vertex AI, Stripe |
| Gate and cameras | Raspberry Pi, Python, OpenCV, gpiozero |

## Getting started

Extract the archive, then work inside the `Project` folder.

### Server

You need Node.js 20, MongoDB and a Google Cloud project with Vertex AI.

```bash
cd park-flow-ai-server
npm install
npm start
```

| Variable | Purpose |
|---|---|
| `PORT` | Server port; the default is `8080` |
| `MONGODB_URI` | MongoDB connection string |
| `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION` | Vertex AI settings |
| `STRIPE_SECRET_KEY` | Wallet top-ups |
| `BDT_TO_USD_RATE` | Currency conversion rate |
| `FRONTEND_URI`, `LOCAL_HOST_URI`, `LOCAL_HOST_CAPACITOR_URI_1`, `LOCAL_HOST_CAPACITOR_URI_2` | Allowed app addresses |

### App

```bash
cd park-flow-ai-frontend
npm install
npm run dev
```

Set your server's address in `src/services/api.js` and your Firebase project in `src/services/firebase.js`.

### Raspberry Pi

Connect both USB cameras and a display, and connect the servo signal to GPIO12 (pin 32). Set your server address and camera numbers at the top of `pi_main.py`.

```bash
cd pi_code
pip install opencv-python requests "python-socketio[client]" gpiozero lgpio
python3 pi_main.py
```

## Author

**Md. Mohiuddin Maruf** · [GitHub](https://github.com/maruf119459)
