# Smart Wallet Pro

Smart Wallet Pro is a modern, single-page expense tracker application built to help you manage your finances efficiently. It features a sleek, professional dark theme and real-time syncing capabilities.

## Features

- **Real-Time Tracking:** Instantly add and view your income and expenses.
- **Firebase Integration:** Your data is securely synced and stored in real-time using Firebase Firestore and Anonymous Authentication.
- **Smart Detect:** Automatically categorizes transactions as 'Income' or 'Expense' based on common keywords (e.g., "Salary", "Rent", "Groceries").
- **Visual Analytics:** View your total balance, total income, total expenses, and a visual budget bar tracking your spending ratio.
- **Data Export:** Easily export your entire transaction history to a CSV file for backup or further analysis.
- **Professional Dark Theme:** A clean, modern UI built with Tailwind CSS, featuring slate backgrounds with intuitive color coding (blue for income, rose for expenses).

## Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript (ES6 Modules)
- **Styling:** Tailwind CSS (via CDN)
- **Icons:** Lucide Icons (via CDN)
- **Backend/Database:** Firebase Authentication & Cloud Firestore

## Setup & Usage

Since this is a client-side application using Firebase via CDN, no complex build process is required.

1. Clone or download the repository.
2. Open `index.html` directly in your web browser.
3. The app will automatically authenticate you anonymously and sync your data to the configured Firebase project.

## Note
This project uses a public Firebase configuration for demonstration purposes. For production use, please ensure you configure your own Firebase project and set appropriate Firestore security rules.
