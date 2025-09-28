# 💸 Expense Tracker App

A modern, full-screen Python GUI application for tracking personal expenses with calendar integration, category summaries, and CSV export. Built using **CustomTkinter**, **tkcalendar**, and **pandas**, this app offers a vibrant and intuitive interface for managing your daily spending.

## 🖼️ Features

- 📅 **Date Picker** – Select expense dates using a calendar widget  
- 🧾 **Category Input** – Choose from predefined categories like Food, Transport, Bills, etc.  
- 💰 **Amount & Notes** – Enter expense amount and optional notes  
- 📥 **Add Expense** – Save entries directly to a CSV file on your Desktop  
- 📊 **View Summary** – See total expenses at a glance  
- 📅 **Monthly Summary** – Breakdown of expenses by category for the current month  
- 📋 **View All Expenses** – Display all recorded expenses in a scrollable text window  
- 💾 **Export to CSV** – Save or update your expense data to a CSV file  
- 🗑️ **Delete Expense** – Remove entries by row index with validation  

## 🛠️ Technologies Used

- **Python 3**  
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) – modern themed widgets  
- [tkcalendar](https://github.com/j4321/tkcalendar) – calendar date picker  
- **pandas** – data handling and CSV operations  
- **tkinter** – base GUI framework  

## 📂 File Storage

All expenses are saved to:

This ensures easy access and backup via OneDrive.

## 🚀 How to Run

1. Install dependencies:
   ```bash
   pip install customtkinter tkcalendar pandas

# run the app   
python expense_tracker.py
