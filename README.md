🛒 ORDER AND PURCHASE MANAGEMENT SYSTEM (C Programming)
📄 ABSTRACT

The Order and Purchase Management System is a console-based application developed in the C programming language to efficiently manage product orders and purchase records in a small business environment.

It provides essential operations such as adding new orders, viewing all orders, searching for orders, updating existing order details, and deleting unwanted records.

The system uses a binary file (orders.dat) to store all order information permanently, ensuring that data is preserved between program executions.

This project demonstrates the use of structures, file handling, loops, conditional statements, and modular programming concepts in C. It is ideal for academic coursework, practical learning, and beginner-level system development.

✨ FEATURES
🔧 Core Functionalities

➕ Add new order or purchase records (Order ID, Product Name, Quantity, Price, Customer Name)

📋 Display all stored orders in a well-formatted table

🔍 Search for a specific order by Order ID

✏️ Update existing order details

❌ Delete order or purchase records

💾 Persistent data storage using binary file (orders.dat)

🖥️ Simple, menu-driven terminal interface

👨‍💻 Beginner-friendly modular structure

⚙️ Automatically creates the data file if missing

⚠️ Basic input checking and error handling

🛠️ TECHNICAL REQUIREMENTS
🖥️ System Requirements

Operating System: Windows / Linux / macOS

Command Prompt / Terminal

Minimum 4 MB RAM

Few KB disk space for orders.dat

💾 Software Requirements

C Compiler: GCC / MinGW / Clang / MSVC

Editor/IDE: VS Code, Dev-C++, Code::Blocks, Turbo C, etc.

(Optional) Make utility if using Makefile

💻 Programming Requirements

Language: C

Standards: C89 / C99 / C11

Header Files:

stdio.h

stdlib.h

string.h

📁 File Handling

Binary file storage: orders.dat

Requires read/write permissions

File auto-created if not present

Fast and safe record updates

📌 FUNCTIONAL REQUIREMENTS
🖥️ User Interface

Console/terminal based

Clean and easy-to-use menu

Validates essential inputs

🛒 Order & Purchase Operations
➕ Add Order

Enter:

Order ID

Product Name

Quantity

Price

Customer Name

Stored in binary file

📋 Display All Orders

Shows all orders in a clear, formatted table

🔍 Search Order

Search using Order ID

Displays order details if found

✏️ Update Order

Modify:

Product Name

Quantity

Price

Customer Name

❌ Delete Order

Deletes order permanently using temporary file handling

🔧 DATA MANAGEMENT

Stores records in binary format → fast and secure

Safe handling of updates and deletions

Manages missing or empty file gracefully

🔄 PROGRAM FLOW

Menu runs continuously in a loop

Displays success/error messages

Includes Exit option

Simple operation navigation

▶️ RUNNING THE PROGRAM
1️⃣ Compile
gcc orders.c -o orders

2️⃣ Run the Program

Linux / macOS

./orders


Windows

orders.exe

3️⃣ Data File

Auto-created as orders.dat

Stores all records in binary format

📸 Screenshots (Optional)

Main Menu
<img width="383" height="122" alt="Screenshot 2025-11-27 234405" src="https://github.com/user-attachments/assets/8bc46630-652b-41d5-9d5e-4cb08483d958" />

Add shipment
<img width="529" height="227" alt="Screenshot 2025-11-27 232547" src="https://github.com/user-attachments/assets/b43d9363-badb-471d-b1e1-c05f62738af8" />


Track shipment
<img width="438" height="268" alt="Screenshot 2025-11-27 232626" src="https://github.com/user-attachments/assets/9a602388-5d64-46a1-b364-3382bf236e39" />


Exit
<img width="462" height="148" alt="Screenshot 2025-11-27 232642" src="https://github.com/user-attachments/assets/83b40c43-10f8-43e7-a42e-b98abd6e703c" />
