# 🐞 BugBlaster

A clean, lightweight React bug and issue tracking application built to manage, prioritize, and resolve software tickets efficiently.

## ✨ Features

* **Create & Manage Tickets:** Add new bug reports with titles, descriptions, and priority levels.
* **Edit & Delete:** Update existing ticket details on the fly or remove resolved bugs from the list.
* **Priority Sorting:** Dynamically sort active tickets from **High to Low** or **Low to High** priority.
* **Centralized State Management:** Uses React's `useReducer` hook for predictable, scalable state updates without external state libraries.

## 🛠️ Tech Stack

* **Frontend:** React (bootstrapped with Create React App)
* **State Management:** React `useReducer` Hook
* **Styling:** Custom CSS

## 📂 Project Structure

```text
src/
├── components/
│   ├── TicketForm.js       # Form for creating and editing bug tickets
│   └── TicketList.js       # Displays the list of active tickets
├── reducers/
│   └── ticketReducer.js    # Centralized state logic for CRUD and sorting actions
├── utilities/
│   └── sortingUtilities.js # Helper functions for priority sorting
├── App.js                  # Main application layout and state initialization
└── styles.css              # Application styling
```

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```

2. **Navigate to the project directory:**
   ```bash
   cd BugBlaster
   ```

3. **Install dependencies:**
   ```bash
   npm install
   ```

4. **Start the development server:**
   ```bash
   npm start
   ```
   Open http://localhost:3000 to view it in your browser.
