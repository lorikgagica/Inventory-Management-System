# 📦 Inventory Management System

A simple Python console app for tracking and managing product inventory. Add products, sell items, calculate discounts, and view the total stock — all with an interactive menu!

---

## ✨ Features

- **Add products** to the inventory (name, price, quantity)
- **View all products** and see details (name, price, quantity)
- **Sell products** (update quantity, error if not enough in stock)
- **Calculate price discounts** for any item
- **See report of total items** in inventory (class-level metric)
- **Menu-driven user experience**

---

## 🚀 How to Run

1. Make sure Python is installed (3.x recommended).
2. Save the script as `inventory.py`.
3. Open your terminal or command prompt.
4. Run: `python inventory.py`

---

## 💡 Example Menu

--- Inventory Management System ---

1. Add Product

2. View Products

3. Sell Product

4. Calculate Discount

5. Total Items Report

6. Exit
Enter your choice(1-6): 1
Enter product name: Coffee
Enter price: 8.99
Enter quantity: 30
30 Coffee(s) added to inventory.

--- Inventory Management System ---
2
--- Inventory ---
Product Name: Coffee
Price: 8.99
Quantity: 30

---

## 🛠 How It Works

- Each product is an object with name, price, and quantity.
- Selling a product reduces its quantity and updates total inventory count.
- Use "Calculate Discount" to see the discounted price of any item.
- "Total Items Report" shows the class-level count of all units stored.

---

## 📄 License

MIT License — free to use, modify, and share.

---

Easily manage your stock and sales from the console!
