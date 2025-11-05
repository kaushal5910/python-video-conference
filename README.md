# Python Video Conference

A Python-based **client–server video conferencing system** that supports real-time webcam video, voice chat, screen sharing, public & private chat messaging, **file sharing**, and **virtual background effects** — all built with a clean and modern UI.

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🎥 **Real-Time Video Streaming** | Sends webcam video frames using UDP for low latency. |
| 🎙️ **Live Audio Communication** | Streams microphone audio between participants. |
| 💬 **Chat Messaging** | Supports public group chat and private direct messages. |
| 🖥️ **Screen Sharing** | Share your screen with all connected users instantly. |
| 📁 **File Sharing** | Send and receive files through the server. |
| 🪄 **Virtual Background** | Replace your background using segmentation (optional). |
| 👤 **User List Panel** | View connected participants in real time. |
| 🌙 **Modern UI** | Clean interface with simple controls for users. |

---

## 🧱 Architecture Overview

This is a **Client–Server model**.

**Server handles:**
- Client authentication/registration
- Forwarding video & audio streams
- Managing chat and screen sharing
- Handling file transfers

**Clients handle:**
- Capturing webcam & microphone data
- Displaying remote video/audio streams
- Sending UI interactions (chat, share, send file)

---

## 📁 Project Structure
```
.
├── client.py      # Client-side application (UI, webcam, audio, chat, file & screen sharing)
├── server.py      # Server-side program handling routing of video, audio, chat & files
├── icon.jpg       # Application icon for UI (optional)
└── README.md      # Documentation
```


---

## 🔧 Requirements

- Python **3.8+**
- Webcam + Microphone (for client use)

### Install Dependencies (Client)
pip install customtkinter opencv-python numpy pyaudio mediapipe mss pillow

### Install Dependencies (Server)
pip install numpy


---

## 🚀 How to Run

### Start Server
python server.py


### Start Client
python client.py


### Connect
- Enter **Server IP**
- Enter **Username**
- Click **Connect**

---

## 🎮 Controls Overview

| UI Element | Function |
|-----------|----------|
| Video Toggle | Enable/Disable webcam |
| Mic Toggle | Mute/Unmute microphone |
| Screen Share | Start broadcasting your screen |
| Chat Panel | Public & private messaging |
| File Sharing | Upload & download files |
| Virtual Background | Replace background (optional) |
| User List | Shows currently connected users |

---

## ⚠️ Notes

- Works best when server and clients are on the **same LAN/Wi-Fi**.
- For internet usage, **port forwarding** or VPN may be required.
- Virtual background feature may require moderate CPU power.

---

## 👤 Authors

- **Kaushal Murthy**
- **Varshith**

---

## 📜 License
For educational and academic use.
