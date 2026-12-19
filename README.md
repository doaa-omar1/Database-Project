# Lost & Found - Database Project

## 👥 Team Members
- Duaa Omar
- Ranim

## 📚 Course
Database Course

## 📖 Project Description
This project is a database system for a Lost & Found application.
It helps users report lost items, report found items, and claim items.
The system stores all data in a structured relational database.

## 🗄️ Database Design
The database includes the following main tables:

- **Users** - Stores user information (name, email, phone)
- **Items** - Stores lost and found items (title, description, category, status)
- **Claims** - Stores claim requests for items
- **Categories** - Stores item categories

## 🔗 Relationships
- One User can add Many Items
- One Item belongs to One Category
- One User can make Many Claims
- One Item can have Many Claims

## 📁 Project Files
- `database.sql` - SQL script to create tables and insert sample data
- `ERD.png` - Entity Relationship Diagram
- `README.md` - Project documentation

## ▶️ How to Run
1. Open MySQL / phpMyAdmin / Oracle / SQL Server
2. Run the `database.sql` file
3. Check that all tables are created successfully
4. Run SELECT queries to test the data

## 🛠️ Tools Used
- MySQL
- Draw.io (for ERD)
- GitHub

## ✨ Features
- Add lost item
- Add found item
- Search for items
- Claim an item
- View all items
