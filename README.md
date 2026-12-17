<div align="center">

<img src="assets/banner.png" alt="Brokr — Crypto Brokerage Platform" width="100%"/>

<br/>

### A modern, semi-manual crypto brokerage. Users buy and sell BTC, ETH and USDT with Naira, and admins manually approve every transaction.

<br/>

![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TanStack Start](https://img.shields.io/badge/TanStack-Start-FF4154?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Typed-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Django Ready](https://img.shields.io/badge/Django-Ready-092E20?style=for-the-badge&logo=django&logoColor=white)

[Features](#-key-features) •
[Screenshots](#-screenshots) •
[Demo Login](#-demo-credentials) •
[Architecture](#-system-overview) •
[API](#-api-endpoints-target-django-backend) •
[Data Models](#-data-models) •
[Integration](#-integration-checklist)

</div>

---

## 📖 About

**Brokr** is a crypto brokerage platform for the Nigerian market. Customers buy and sell **BTC, ETH and USDT** using **naira (NGN)**, and an admin reviews and approves each order by hand. That keeps the process simple, safe and under human control.

> **Status:** Frontend with a **fully mocked API layer**. It is designed to swap to a **Django REST backend with zero component changes**.

---

## ✨ Key Features

| | Feature | Description |
|---|---|---|
| 💱 | **Buy crypto** | Pick an asset, enter the naira amount, add your wallet address and pay through (mock) Paystack. |
| 💸 | **Sell crypto** | Enter the amount, send crypto to the admin wallet and confirm. The admin completes the payout. |
| 📈 | **Live NGN rates** | Rates for BTC, ETH and USDT with 24-hour change, editable by admins. |
| 🧾 | **Transaction history** | Every order is tracked with a clear status badge on the user dashboard. |
| 🛡️ | **Admin panel** | Approve or reject orders, edit rates and view users. |
| 🔐 | **Authentication** | Register, log in and access protected pages with role-based routes (user and admin). |
| 🔌 | **Swappable API layer** | One file to replace when you connect your real backend. |

---

## 📸 Screenshots

### 🏠 Landing Page
<div align="center">
  <img src="assets/home.png" alt="Landing page" width="90%"/>
</div>

### 📊 User Dashboard
<div align="center">
  <img src="assets/dashboard.png" alt="User dashboard" width="90%"/>
</div>

### 🟢 Buy Flow
<div align="center">
  <img src="assets/buy.png" alt="Buy crypto" width="90%"/>
</div>

### 🟠 Sell Flow
<div align="center">
  <img src="assets/sell.png" alt="Sell crypto" width="90%"/>
</div>

### 🛡️ Admin Panel
<div align="center">
  <img src="assets/admin.png" alt="Admin panel" width="90%"/>
</div>

> 💡 *These are illustrative previews with sample data. Replace them with real screenshots of your app by saving them in `assets/` with the same file names.*

---

## 🔑 Demo Credentials

| Role | Email | Password |
|:---:|:---:|:---:|
| 👤 **User** | `demo@brokr.io` | `demo123` |
| 🛡️ **Admin** | `admin@brokr.io` | `admin123` |

> ⚠️ These accounts exist only in the mock API for demonstration. Remove them when you connect a real backend.

---

## 🧭 System Overview

```mermaid
flowchart LR
    A["⚛️ React Frontend<br/>Pages · Auth · Admin"] -->|imports only| B["🧩 services/api.ts<br/>mock, localStorage-backed"]
    B -.->|swap later| C["🐍 Django REST API<br/>+ Paystack"]
```

### Flows

**🟢 Buy**
Select crypto → enter NGN → enter wallet → mock Paystack payment → `PENDING_PAYMENT` → `PAID` → admin marks `COMPLETED`.

**🟠 Sell**
Select crypto → enter amount → see the admin wallet → confirm sent → `PENDING_ADMIN_CONFIRMATION` → admin marks `COMPLETED`.

**🛡️ Admin**
Approves or rejects orders, edits rates and views users.

### Transaction States

```mermaid
stateDiagram-v2
    direction LR
    state "BUY" as buy {
        [*] --> PENDING_PAYMENT
        PENDING_PAYMENT --> PAID
        PAID --> COMPLETED
        PAID --> FAILED
    }
```

```mermaid
stateDiagram-v2
    direction LR
    state "SELL" as sell {
        [*] --> PENDING_ADMIN_CONFIRMATION
        PENDING_ADMIN_CONFIRMATION --> COMPLETED
        PENDING_ADMIN_CONFIRMATION --> FAILED
    }
```

---

## 📂 Project Structure

```text
src/
├── components/        # Header, TransactionTable, TxStatusBadge, ui/
├── context/           # AuthContext.tsx
├── hooks/             # useRequireAuth.ts
├── routes/            # index, login, register, dashboard, buy, sell, admin
├── services/
│   ├── api.ts         # mock API: single point of integration
│   ├── mockData.ts    # types + seed data
│   └── paystack.ts    # mock Paystack init/verify
└── utils/             # format helpers
```

> **To swap to Django:** replace the function bodies in `src/services/api.ts` and `src/services/paystack.ts` with `fetch` / `axios` calls. Components import only from `@/services/*`, so **no business logic lives in the pages**.

---

## 🚀 Getting Started

Install the dependencies and start the dev server with your package manager of choice (npm, pnpm or bun). The exact script names are in `package.json`.

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Then open the local URL printed in the terminal and sign in with the [demo credentials](#-demo-credentials).

---

## 🔌 API Endpoints (Target Django Backend)

### Auth

| Method | Endpoint | Body | Returns |
|:---:|---|---|---|
| `POST` | `/api/auth/register` | `{ name, email, password }` | `{ token, user }` |
| `POST` | `/api/auth/login` | `{ email, password }` | `{ token, user }` |
| `GET` | `/api/auth/user` *(Bearer)* | none | `{ user }` |

### Rates

| Method | Endpoint | Body | Returns |
|:---:|---|---|---|
| `GET` | `/api/rates` | none | `[{ symbol, name, rate, change24h }]` |
| `PUT` | `/api/rates/update` *(admin)* | `{ symbol, rate }` | updated rate |

### Transactions

| Method | Endpoint | Body | Returns |
|:---:|---|---|---|
| `POST` | `/api/transactions/buy` | `{ crypto, fiatAmount, cryptoAmount, walletAddress }` | Transaction (`PENDING_PAYMENT`) |
| `POST` | `/api/transactions/sell` | `{ crypto, fiatAmount, cryptoAmount, walletAddress }` | Transaction (`PENDING_ADMIN_CONFIRMATION`) |
| `GET` | `/api/transactions/user/:id` | none | `Transaction[]` |
| `GET` | `/api/transactions/admin` *(admin)* | none | `Transaction[]` |
| `PATCH` | `/api/transactions/update-status` *(admin)* | `{ id, status }` | Transaction |

### Paystack (server-side proxy recommended)

| Method | Endpoint | Body | Notes |
|:---:|---|---|---|
| `POST` | `/api/payments/initialize` | `{ email, amount, metadata }` | Starts a payment |
| `POST` | `/api/payments/verify` | `{ reference }` | Verifies a payment |
| `POST` | `/api/payments/webhook` | sent by Paystack | Signature verified server-side |

---

## 🗃️ Data Models

<details>
<summary><b>👤 User</b></summary>

```json
{
  "id": "string",
  "name": "string",
  "email": "string",
  "password": "string (hashed server-side)",
  "role": "user | admin"
}
```
</details>

<details>
<summary><b>🧾 Transaction</b></summary>

```json
{
  "id": "string",
  "userId": "string",
  "userEmail": "string",
  "type": "BUY | SELL",
  "crypto": "BTC | ETH | USDT",
  "fiatAmount": 0,
  "cryptoAmount": 0,
  "walletAddress": "string",
  "status": "PENDING_PAYMENT | PAID | PENDING_ADMIN_CONFIRMATION | COMPLETED | FAILED",
  "timestamp": "ISO-8601"
}
```
</details>

<details>
<summary><b>📈 Rate</b></summary>

```json
{ "symbol": "BTC", "name": "Bitcoin", "rate": 65000000, "change24h": 2.34 }
```
</details>

---

## ✅ Integration Checklist

Before going live with a real backend:

- [ ] Replace the functions in `src/services/api.ts` with HTTP calls.
- [ ] Replace `src/services/paystack.ts` with calls to your backend payment proxy.
- [ ] Move the JWT to an `httpOnly` cookie or an `Authorization: Bearer` header (it is stored in `localStorage` for the mock).
- [ ] Implement the Paystack webhook on Django to flip `PENDING_PAYMENT` → `PAID`.
- [ ] Add server-side validation (Django + DRF serializers).
- [ ] Enforce role checks server-side for all `/admin` endpoints.

---

## 🔐 Security Notes

- The mock API stores data and the auth token in `localStorage`. **This is for demonstration only.**
- Never trust the client: validate amounts, rates and statuses on the server.
- Verify every Paystack webhook signature before changing a transaction status.
- Keep admin wallet addresses and API keys in server-side configuration, not in the frontend.

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m "Add AmazingFeature"`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

### ⭐ If you like this project, please give it a star!

Built with React, TanStack Start and Tailwind CSS ⚡

</div>
