# 🚗 Car Market Analysis using SQL  

This mini-project is based on the **CarDekho dataset**, where I performed SQL queries to analyze used car trends between 2015–2023.  

## 📌 Features of the Project
- Total cars available year-wise  
- Cars filtered by **fuel type** (Petrol, Diesel, CNG)  
- Cars filtered by **seller type**  
- Price insights (average, min, max selling price)  
- Market trends like **most popular year** and **top 10 high-priced cars**  

## 🛠️ Tech Stack
- MySQL  

## 📂 Files
- `mini_project.sql` → All queries used in this project  
- `dataset/` → Sample dataset (if available)  

## 🚀 How to Run
1. Create a new schema in MySQL  
2. Import the dataset into a table named `car_dekho`  
3. Run the queries from `mini_project.sql`  

## 📊 Sample Queries
```sql
-- Total cars available in 2023
SELECT COUNT(*) AS total FROM car_dekho WHERE year=2023;

-- Cars by fuel type
SELECT fuel, COUNT(*) AS total_cars 
FROM car_dekho 
GROUP BY fuel;
