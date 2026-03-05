# **README – Restaurant Menu Database**

## **Project Description**
This project contains a relational database designed for managing restaurant menus. It supports year‑round and seasonal menus, product categories, allergens, and menu pricing. The database structure allows assigning products to categories, linking allergens to products, and defining which items appear in each menu.

[Database documentation ](DB-jidelni-listek.pdf)
---

## **Database Structure**
The database consists of six tables:

- **Listok** — menu list with name and validity dates  
- **Kategoria** — categories of dishes and drinks  
- **Produkt** — individual menu items  
- **Alergen** — allergen definitions  
- **Produkt_Alergen** — allergens assigned to products  
- **Ponuka** — menu offers including price and assigned product  

---

## **Database Schema**
The SQL scripts include creation of all tables, primary keys, and foreign key relationships.

Example:

```sql
create table Produkt(
    ProduktID int not null,
    Nazov varchar(200) not null,
    KategoriaID int not null,
    primary key(ProduktID),
    foreign key (KategoriaID) references Kategoria(KategoriaID)
);
```

---

## **Sample Data**
The project includes example records for:

- allergens  
- categories  
- menu lists  
- products  
- menu offers  
- product–allergen assignments  

These cover pizzas, pasta dishes, alcoholic and non‑alcoholic drinks, and seasonal items.

---

## **Example SQL Queries**

### **Selection Queries**
- menus valid in a specific period  
- allergens for a selected product  
- products by category  
- offers with price below a given value  
- products available in a specific menu  
- product names with their prices  

### **Aggregation Queries**
- number of products in each category  
- minimum and maximum offer price  
- average offer price  

### **Function-Based Queries**
- converting category names to uppercase  

### **Insert Queries**
- adding a new product  
- adding a product with allergens  

### **Delete Queries**
- removing a product  
- removing offers above a certain price  

### **Update Queries**
- updating offer prices  
- updating menu validity dates  
- modifying allergens for a product  

---

## **Summary**
This project provides a complete database model for managing restaurant menus, including structure, sample data, and practical SQL queries for working with products, categories, allergens, and menu offers.

---

This README was generated with the assistance of AI.
