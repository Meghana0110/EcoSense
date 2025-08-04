# EcoSense Skincare 🌿

EcoSense Skincare is a responsive, web-based application designed to showcase and manage skincare products across various categories. It allows users to explore, search, and manage products with a smooth shopping experience and includes an admin dashboard for backend operations.

---

## 🚀 Features

### 👤 User Functionality
- Login and Signup for user authentication
- Browse products by categories (e.g., Cleanser, Moisturizer)
- Add products to shopping cart and manage quantities
- Dynamic search, sort, and filtering of products

### 🛠️ Admin Dashboard
- Manage user accounts (view/delete)
- Add, update, and delete product listings
- View user carts and recent activity

### 📱 Responsive Design
- Olive-green aesthetic theme with consistent layout
- Optimized for desktop and mobile devices

### ⚙️ Dynamic Product Display
- Products loaded dynamically via database or JSON
- Enhanced user experience with filters and sort options

---

## 🧰 Tech Stack

| Layer       | Technology                            |
|-------------|----------------------------------------|
| Frontend    | HTML, CSS, JavaScript (AJAX)          |
| Backend     | PHP                                   |
| Database    | MySQL (via phpMyAdmin)                |
| Styling     | Custom olive-green theme              |

---

## 🗂️ Project Structure

EcoSense/
├── assets/
│ ├── css/
│ │ └── styles.css
│ ├── images/
│ └── js/
│ └── category-script.js
├── includes/
│ ├── db_connection.php
│ ├── header.php
│ └── footer.php
├── public/
│ ├── index.php
│ ├── categories.php
│ ├── cleanser.php
│ ├── cart.php
│ ├── login.php
│ └── signup.php
├── admin/
│ ├── user_dashboard.php
│ └── product_dashboard.php
├── sql/
│ └── schema.sql
└── README.md


---

## 🧾 Database Schema

### Users Table
- `id` (Primary Key)
- `username`
- `email` (unique)
- `password_hash`

### Categories Table
- `id` (Primary Key)
- `name`
- `image_path`

### Products Table
- `id` (Primary Key)
- `name`
- `price`
- `category`
- `image_path`

### Cart Table
- `id` (Primary Key)
- `user_id` (Foreign Key)
- `product_id` (Foreign Key)
- `quantity`

---

## ⚙️ Setup Instructions

### 📌 Database Setup
1. Import the `schema.sql` file in phpMyAdmin to create the necessary tables.

### 🖥️ Application Setup
1. Place the entire project folder inside your web server directory (e.g., `htdocs` if using XAMPP).
2. Update database credentials in `includes/db_connection.php`.

### ▶️ Running the Application
- Open `public/index.php` in your browser to start using the app.

---

## 📸 Key Screens

- **Home Page** – Introduction and navigation
- **Login/Signup** – User registration and login
- **Categories Page** – Dynamic listing by category
- **Cleanser Page** – Sample dynamic product page
- **Admin Dashboard** – Manage users and products

---

## 🔮 Future Enhancements

- Advanced filtering and recommendation engine
- Payment gateway integration
- Product reviews and user ratings

---

## 👩‍💻 Team Members

- Jyostna Sree Somisetty  
- Sireesha Kuchimanchi  
- **Meghana Veerla**  
- Sree Rama Vijay Tummalapalli  
- Saiteja Thodigoppula  

---

## 📄 License

This project is for academic and educational purposes only.

