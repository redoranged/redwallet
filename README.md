# 🟥 RedWallet — by RedOrange

> “All your wallets, one place.”

RedWallet is a modern **personal wallet management app** built with **Flutter**, featuring a clean UI, **Riverpod** for state management, and a scalable **Clean Architecture** foundation.  
It aims to help users organize multiple wallets (cash, bank, or e-wallets) in one unified view.

---

## 🚀 Features (v0.1 - MVP)

- 💰 Manage multiple wallets (cash, bank, e-wallet)
- 🧠 State management using **Riverpod**
- 🎨 Modern UI with Material 3 and RedOrange theme
- 🧱 Clean Architecture (data, domain, presentation separation)
- 🛣️ Navigation using **go_router**
- ⚙️ Scalable structure ready for feature expansion

---

## 🧩 Architecture Overview

The project follows a **modular Clean Architecture** approach:

```
lib/
├── core/
│   ├── theme/             → global theme and styling
│   ├── utils/             → helper and utility functions
│   └── constants/         → app-wide constants
│
├── features/
│   └── wallet_management/
│       ├── data/          → data sources, providers
│       ├── domain/        → entities, repositories
│       └── presentation/  → UI, widgets, pages
│
└── main.dart              → app entry point
```

This ensures **separation of concerns**, **testability**, and **maintainability** — ideal for long-term development or scaling into a SaaS product.

---

## 🧠 Tech Stack

| Layer | Tools |
|:--|:--|
| Framework | Flutter (Material 3) |
| State Management | Riverpod |
| Navigation | go_router |
| Code Generation | Freezed, JsonSerializable |
| Linting | flutter_lints |
| Theming | Custom RedOrange Palette |

---

## 🧑‍💻 Author

RedOrange (Daniel D. Fortuna)
Software Developer & ERP Specialist — focused on clean, scalable, and data-driven applications.
