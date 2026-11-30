
# Monster Energy Website

## 1. Project Overview

The Monster Energy Website is a multi-page frontend web application developed using HTML, CSS, and JavaScript. It uses JSON Server as a mock backend to store and manage product, order, and contact message data.

The website has a modern black and neon-green design inspired by Monster Energy branding.

## 2. Objectives

- To develop a multi-page website.
- To understand HTML, CSS, and JavaScript.
- To connect a frontend application with a mock backend.
- To perform CRUD-related operations using REST APIs.
- To implement product search and filtering.
- To create a shopping cart system.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Website structure |
| CSS | Website design and styling |
| JavaScript | Functionality and interactivity |
| JSON Server | Mock backend |
| JSON | Store project data |
| Local Storage | Save cart items |
| Node.js | Run JSON Server |

## 4. Project Features

1. **Home Page**
   - Attractive landing page.
   - Featured products.
   - Navigation menu.

2. **Products Page**
   - Display available products.
   - Search products.
   - Filter products by category.
   - Add products to cart.

3. **Shopping Cart**
   - View selected products.
   - Increase or decrease quantity.
   - Remove products.
   - Calculate total price.
   - Place a demo order.

4. **Contact Page**
   - Contact form.
   - Submit customer messages.
   - Store messages in the mock backend.

5. **Mock Backend**
   - Fetch product information.
   - Store customer orders.
   - Store contact messages.

## 5. Project Folder Structure

```text
Monster-Energy-Website/
│
├── index.html
├── products.html
├── cart.html
├── contact.html
├── db.json
├── package.json
├── README.md
│
├── css/
│   └── style.css
│
└── js/
    ├── app.js
    ├── api.js
    ├── home.js
    ├── products.js
    ├── cart.js
    └── contact.js
```

## 6. Installation and Setup

### Step 1: Install Node.js

Download and install Node.js from:

https://nodejs.org/

### Step 2: Extract Project

Extract the downloaded ZIP file into a folder.

### Step 3: Open Command Prompt

Open the project folder and type `cmd` in the File Explorer address bar. Press Enter.

### Step 4: Install Dependencies

Run:

```bash
npm install
```

### Step 5: Start JSON Server

Run:

```bash
npm run api
```

The backend will run at:

```text
http://localhost:3000
```

### Step 6: Start the Website

Open another Command Prompt window in the same project folder and run:

```bash
npx http-server . -p 5500
```

Open this address in your browser:

```text
http://localhost:5500
```

**Important:** Keep both Command Prompt windows running while using the website.

## 7. Backend API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /products | Get all products |
| GET | /products/1 | Get a specific product |
| POST | /orders | Save a new order |
| GET | /orders | View saved orders |
| POST | /messages | Save a contact message |
| GET | /messages | View contact messages |

## 8. Database Structure

The `db.json` file contains three main collections:

- **Products:** Stores product ID, name, price, category, and image information.
- **Orders:** Stores customer order details.
- **Messages:** Stores contact form submissions.

## 9. Working of the Project

1. The user opens the website.
2. JavaScript requests product data from JSON Server.
3. Products are displayed on the website.
4. The user can search and add products to the cart.
5. Cart information is saved in browser Local Storage.
6. During demo checkout, order information is sent to JSON Server.
7. Contact form information is also saved through the backend API.

## 10. Limitations

- This project uses a mock backend.
- No real payment gateway is integrated.
- User authentication is not implemented.
- It is an educational demonstration project.

## 11. Future Scope

- Add user registration and login.
- Integrate a real database.
- Add a secure payment gateway.
- Create an admin dashboard.
- Add order tracking.
- Improve product recommendations.

## 12. Conclusion

The Monster Energy Website demonstrates how HTML, CSS, and JavaScript can be used to create a modern multi-page e-commerce application. JSON Server provides mock backend functionality for managing products, orders, and contact messages.

This project helped in understanding frontend development, REST API integration, JSON data management, and basic e-commerce functionality.

---

**Project Name:** Monster Energy Website  
**Project Type:** Mini Project  
**Frontend:** HTML, CSS, JavaScript  
**Backend:** JSON Server  
**Database:** JSON File
