# 📡 Dead-Zone Sentinel AI

> **An Edge-Native Multi-SIM Telemetry & Offline Financial Fallback Agent** 🚀

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Backend](https://img.shields.io/badge/Backend-Python_FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Language](https://img.shields.io/badge/Language-Kotlin_%7C_Python-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

---

## 📌 Problem Statement

In developing transit corridors, rural highway stretches, and tier-3 hubs across India, mobile network coverage frequently drops without warning. Travelers and commuters face broken transactions (UPI/Banking) and loss of essential digital travel credentials (PNR/passes) precisely when they enter zero-connectivity dead zones.

## 💡 Solution Architecture

**Dead-Zone Sentinel AI** bridges the gap between full internet connectivity and absolute dead zones:

* 📶 **Multi-SIM Real-Time Monitoring:** Native Android background listener checking dual-SIM signal strength (`TelephonyManager`).
* ⚡ **Predictive Edge Cache:** Pre-fetches compressed, time-sensitive financial and travel tokens before entering known low-signal regions.
* 📨 **Encrypted SMS Fallback Protocol:** Automatically converts pending transactions into lightweight, encrypted SMS payloads when cellular data drops below 10%.

---

## 🛠️ Tech Stack & Systems Architecture
