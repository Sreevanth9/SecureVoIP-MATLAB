# 🔐 Secure VoIP Communication System (MATLAB)

A secure real-time Voice over IP (VoIP) communication system developed in MATLAB using AES encryption, RSA digital signatures, and TCP socket programming.

---

## 📌 Features

- Real-time audio transmission
- AES-128 encryption for confidentiality
- RSA digital signatures for authentication
- Integrity verification of voice packets
- TCP socket-based communication
- Secure sender-receiver architecture

---

## 🛠️ Technologies Used

- MATLAB
- TCP Socket Programming
- AES Cryptography
- RSA Cryptography
- Digital Signatures
- Audio Processing

---

## 📂 Project Structure

- `SecureVOIP_Sender.m` → Captures, encrypts, signs, and sends audio
- `SecureVOIP_Receiver.m` → Receives, verifies, decrypts, and plays audio
- `aesEncrypt.m` → AES encryption logic
- `aesDecrypt.m` → AES decryption logic
- `rsaSign.m` → RSA digital signature generation
- `rsaVerify.m` → Signature verification

---

## 🔄 Workflow

Microphone → Packetization → AES Encryption → RSA Signature → TCP Transmission → Verification → Decryption → Audio Playback

---

## ▶️ How to Run

### Step 1
Run:
```matlab
SecureVOIP_Receiver
