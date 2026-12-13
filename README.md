<p align="center">
  <img src="https://img.shields.io/badge/Expo-52-000020?style=for-the-badge&logo=expo&logoColor=white" />
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
</p>

<h1 align="center">Expo Realtime Chat 💬</h1>

<p align="center">
  A full-stack real-time chat app built with Expo (React Native), Node.js, Socket.IO and MongoDB — with push notifications and presence tracking.
</p>

---

## 📸 Preview

| Chat list | Conversation | Push notification |
|---|---|---|
| _add screenshot / GIF_ | _add screenshot_ | _add screenshot_ |

---

## ✨ Features

- 💬 **Real-time messaging** over Socket.IO
- 🔔 **Push notifications** via Expo Notifications
- 👀 **Presence tracking** — online / in-chat status
- ⌨️ **Typing indicators**
- 📥 **Message persistence** in MongoDB
- 🔗 **Deep linking** — tapping a notification opens the right chat room
- 📱 Cross-platform: Android & iOS with Expo

---

## 🧱 Tech Stack

**Mobile**
- Expo (React Native) + Expo Router
- AsyncStorage
- Expo Notifications

**Backend**
- Node.js + Express
- Socket.IO
- MongoDB + Mongoose

---

## 🏗 How it works

```mermaid
sequenceDiagram
    participant A as User A (App)
    participant S as Socket.IO Server
    participant DB as MongoDB
    participant B as User B (App)

    A->>S: send message
    S->>DB: persist message
    S-->>B: broadcast message (real-time)
    alt User B is not in chat
        S-->>B: push notification
        B->>B: tap → deep link to chat room
    end
```

1. Clients connect to the Socket.IO server
2. Messages are broadcast instantly to the room
3. Every message is persisted in MongoDB
4. If the receiver isn't active in the chat, a push notification is sent
5. Tapping the notification opens the correct chat room

---

## 📁 Project Structure

```
expo-realtime-chat/
├── realtime-chat/          # Expo mobile app
└── real-time-backend/      # Node.js + Socket.IO + MongoDB API
    ├── controllers/        # login, chat logic
    ├── modals/             # Mongoose models (user, message)
    └── ...
```

---

## 🚀 Getting Started

### 1. Clone
```bash
git clone https://github.com/Mani0919/expo-realtime-chat.git
cd expo-realtime-chat
```

### 2. Backend
```bash
cd real-time-backend
npm install
```

Create a `.env`:
```env
PORT=5000
MONGO_URI="mongodb://localhost:27017/realtime-chat"
```

Run it:
```bash
npm start
```

### 3. Mobile app
```bash
cd ../realtime-chat
npm install
npx expo start -c
```

Set your API/socket URL to your machine's LAN IP (e.g. `http://192.168.1.10:5000`) so a physical device can reach the backend.

---

## 🔧 Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Backend port (default `5000`) |
| `MONGO_URI` | MongoDB connection string |

---

## 🗺 Roadmap
- [ ] Group chats
- [ ] Read receipts
- [ ] Image / file attachments
- [ ] End-to-end encryption

---

## ⚠️ Note
> `node_modules` should not be committed. If you're cloning this to run it, just run `npm install`. (Maintainer: run `git rm -r --cached real-time-backend/node_modules` and add a `.gitignore`.)
