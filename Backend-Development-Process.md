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
    ├── controllers/         
    │   ├── accountController.js
    │   ├── transactionController.js
    │   ├── billController.js
    │   ├── adminController.js
    │   └── chatbotController.js
    │
    ├── models/             
    │   ├── user.js
    │   ├── transaction.js
    │   └── bill.js
    │
    ├── routes/             
    │   ├── accountRoutes.js
    │   ├── transactionRoutes.js
    │   ├── billRoutes.js
    │   ├── adminRoutes.js
    │   └── chatbotRoutes.js
    │
    ├── utils/               
    │   ├── pdfGenerator.js
    │   ├── scheduler.js
    │   └── auth.js
    │
    ├── config/              
    │   └── db.js
    │
    ├── server.js            
    ├── .env                 
    └── package.json         