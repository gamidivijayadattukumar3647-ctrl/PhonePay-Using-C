🏦 Console Based ATM Management System (C Language)
📌 Project Overview

This project is a Console-Based ATM Management System developed in C programming language.
It simulates basic banking operations such as:

Account creation with OTP verification

Secure login using Name, Phone Number, and PIN

Balance checking

Money withdrawal

PIN validation with retry limits

Simple file-based user database

The program uses file handling, loops, conditional statements, and menu-driven programming to create a realistic ATM simulation.

🚀 Features

✅ Create a new bank account
✅ OTP-based account verification
✅ Secure login system
✅ Transaction system
✅ Balance inquiry
✅ PIN retry with time delay protection
✅ Multi-user support using file storage
✅ Menu-driven console interface

🛠️ Technologies Used

Language: C

Concepts Used:

File Handling (fopen, fscanf, fprintf)

Conditional Statements

Loops

Functions (basic modular logic)

Goto Labels (for menu navigation)

Sleep delay for security timing

📂 File Structure
📁 Project Folder
 ├── main.c        → Source Code
 ├── Bank.txt      → Stores user data (Name, Phone, PIN)
 ├── pin.txt       → Stores PIN values
 └── README.md     → Project Documentation

⚙️ How to Compile and Run
🔧 Compile
gcc main.c -o atm

▶️ Run
./atm

🧪 How the System Works
🔹 Account Creation

User enters phone number

System validates length

OTP is generated

User sets PIN

Data is stored in files

🔹 Login

User enters name, phone, and PIN

System verifies data from file

If matched → access granted

🔹 Transactions

Withdraw money

Check bank balance

PIN verification required

🔐 Security Logic

PIN verification before transactions

Retry counter implemented

Delay added after multiple wrong attempts

Basic authentication via stored user records

🎯 Learning Outcomes

Through this project I practiced:

File-based database management

Real-world login system design

Console UI development

Debugging complex logic flows

Implementing retry and delay mechanisms

Handling multi-user records

🚧 Future Improvements

Remove goto statements and refactor with functions

Add encrypted PIN storage

Introduce user struct-based data model

Improve UI formatting

Add deposit feature

Implement transaction history log

👨‍💻 Author

Vijaya Dattu Kumar

C Programming | Systems Programming | Aspiring Game AI Developer

⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork it

🛠️ Suggest improvements
