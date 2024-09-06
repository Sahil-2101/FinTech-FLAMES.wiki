The backend of the **Learn to Bank** project is designed to handle all server-side logic, database management, and API communication. The purpose is to support the requirements including account management, money transfers, bill payments, admin functionalities, and additional features such as PDF statements, transaction search, recurring payments, and a chatbot for user queries.

Below, there is a detailed break down of the backend development process.

## Project Setup
    1. Clone the Repository
    2. Install Dependencies
    3. Environment Configurations
    4. Run the Development Server

## Backend Architecture
    learn-to-bank/
    │
    ├── controllers/         # Handles business logic
│   ├── accountController.js
│   ├── transactionController.js
│   ├── billController.js
│   ├── adminController.js
│   └── chatbotController.js
│
├── models/              # Defines MongoDB schemas
│   ├── user.js
│   ├── transaction.js
│   └── bill.js
│
├── routes/              # Defines API routes
│   ├── accountRoutes.js
│   ├── transactionRoutes.js
│   ├── billRoutes.js
│   ├── adminRoutes.js
│   └── chatbotRoutes.js
│
├── utils/               # Contains utility functions (e.g., PDF generation, schedulers)
│   ├── pdfGenerator.js
│   ├── scheduler.js
│   └── auth.js
│
├── config/              # Database configuration (optional)
│   └── db.js
│
├── server.js            # Entry point for the application
├── .env                 # Environment variables
└── package.json         # Project dependencies