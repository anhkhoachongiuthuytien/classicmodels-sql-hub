# Trọn bộ 82 Bài Tập SQL trên CSDL `classicmodels`

> [!TIP]
> **Cách luyện nhanh cho 1 tuần:** Ưu tiên làm trước các câu đánh dấu **⭐ (sát đề thi UET)**. Bỏ qua Phần 7 (*Spatial Data*) và 4 câu *Function/Procedure* (`General 11, 12, 16, 17`) nếu đề cương không thi Stored Procedure.
> Tải file SQL nạp vào MySQL tại: [MySQLTutorial – ClassicModels Sample Database](https://www.mysqltutorial.org/getting-started-with-mysql/mysql-sample-database/)

---

## Phần 1: Single Entity (15 câu — Truy vấn 1 bảng)
- [ ] **1.** Prepare a list of offices sorted by country, state, city. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_1.sql)
- [ ] **2.** How many employees are there in the company? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_2.sql)
- [ ] **3.** What is the total of payments received? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_3.sql)
- [ ] **4.** List the product lines that contain `'Cars'`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_4.sql)
- [ ] **5.** Report total payments for October 28, 2004. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_5.sql)
- [ ] **6.** Report those payments greater than \$100,000. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_6.sql)
- [ ] **7.** List the products in each product line. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_7.sql)
- [ ] **8.** How many products in each product line? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_8.sql)
- [ ] **9.** What is the minimum payment received? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_9.sql)
- [ ] **10. ⭐** List all payments greater than twice the average payment. *(Sát form Câu 25–26)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_10.sql)
- [ ] **11.** What is the average percentage markup of the MSRP on `buyPrice`? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_11.sql)
- [ ] **12.** How many distinct products does ClassicModels sell? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_12.sql)
- [ ] **13. ⭐** Report the name and city of customers who don't have sales representatives. *(Luyện `IS NULL`)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_13.sql)
- [ ] **14. ⭐** What are the names of executives with `VP` or `Manager` in their title? Use `CONCAT` to combine first name and last name. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_14.sql)
- [ ] **15. ⭐** Which orders have a value greater than \$5,000? *(Luyện `GROUP BY` + `HAVING`)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Single-Entity/query_15.sql)

---

## Phần 2: One-to-Many Relationship (10 câu — Quan hệ 1–N & JOIN)
- [ ] **1.** Report the account representative for each customer. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_1.sql)
- [ ] **2.** Report total payments for `Atelier graphique`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_2.sql)
- [ ] **3.** Report the total payments by date. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_3.sql)
- [ ] **4. ⭐** Report the products that have not been sold. *(Kinh điển `LEFT JOIN ... IS NULL` / `NOT IN`)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_4.sql)
- [ ] **5. ⭐** List the amount paid by each customer. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_5.sql)
- [ ] **6.** How many orders have been placed by `Herkku Gifts`? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_6.sql)
- [ ] **7.** Who are the employees in Boston? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_7.sql)
- [ ] **8. ⭐** Report those payments greater than \$100,000. Sort so the customer who made the highest payment appears first. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_8.sql)
- [ ] **9. ⭐** List the value of `'On Hold'` orders. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_9.sql)
- [ ] **10. ⭐** Report the number of orders `'On Hold'` for each customer. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/One-to-Many-Relationship/query_10.sql)

---

## Phần 3: Many-to-Many Relationship (8 câu — Quan hệ N–N)
- [ ] **1.** List products sold by order date. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_1.sql)
- [ ] **2.** List the order dates in descending order for orders for the `1940 Ford Pickup Truck`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_2.sql)
- [ ] **3. ⭐** List the names of customers and their corresponding order number where a particular order from that customer has a value greater than \$25,000. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_3.sql)
- [ ] **4. ⭐** Are there any products that appear on all orders? *(Tương đương phép chia $\div$ trong đại số quan hệ!)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_4.sql)
- [ ] **5.** List the names of products sold at less than 80% of the MSRP. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_5.sql)
- [ ] **6.** Report those products that have been sold with a markup of 100% or more (`priceEach >= 2 * buyPrice`). — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_6.sql)
- [ ] **7.** List the products ordered on a Monday. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_7.sql)
- [ ] **8.** What is the quantity on hand for products listed on `'On Hold'` orders? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Many-to-Many-Relationship/query_8.sql)

---

## Phần 4: Regular Expressions (11 câu — `LIKE` / `REGEXP`)
- [ ] **1.** Find products containing the name `'Ford'`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_1.sql)
- [ ] **2.** List products ending in `'ship'`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_2.sql)
- [ ] **3.** Report the number of customers in Denmark, Norway, and Sweden. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_3.sql)
- [ ] **4.** What are the products with a product code in the range `S700_1000` to `S700_1499`? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_4.sql)
- [ ] **5.** Which customers have a digit in their name? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_5.sql)
- [ ] **6.** List the names of employees called `Dianne` or `Diane`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_6.sql)
- [ ] **7.** List the products containing `ship` or `boat` in their product name. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_7.sql)
- [ ] **8.** List the products with a product code beginning with `S700`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_8.sql)
- [ ] **9.** List the names of employees called `Larry` or `Barry`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_9.sql)
- [ ] **10.** List the names of employees with non-alphabetic characters in their names. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_10.sql)
- [ ] **11.** List the vendors whose name ends in `Diecast`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Regular-Expressions/query_11.sql)

---

## Phần 5: General Queries (28 câu — Tổng hợp, trọng tâm thi!)
- [ ] **1.** Who is at the top of the organization (reports to no one)? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_1.sql)
- [ ] **2.** Who reports to `William Patterson`? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_2.sql)
- [ ] **3.** List all the products purchased by `Herkku Gifts`. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_3.sql)
- [ ] **4.** Compute the commission for each sales representative (5% of order value). Sort by last name, first name. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_4.sql)
- [ ] **5.** What is the difference in days between the most recent and oldest `orderDate`? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_5.sql)
- [ ] **6.** Compute the average time between `orderDate` and `shippedDate` for each customer, ordered by largest difference. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_6.sql)
- [ ] **7. ⭐** What is the value of orders shipped in August 2004? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_7.sql)
- [ ] **8. ⭐** Compute the total value ordered, total amount paid, and their difference for each customer for orders placed in 2004 and payments received in 2004. *(Cực sát Câu 23!)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_8.sql)
- [ ] **9.** List the employees who report to those employees who report to `Diane Murphy` (use `CONCAT`). — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_9.sql)
- [ ] **10. ⭐** What is the percentage value of each product in inventory sorted by highest percentage first? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_10.sql)
- [ ] **11.** *(Function)* Write a function to convert miles per gallon to liters per 100 km. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_11.sql)
- [ ] **12.** *(Procedure)* Write a procedure to increase the price of a specified product category by a given percentage. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_12.sql)
- [ ] **13. ⭐** What is the value of payments received in July 2004? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_13.sql)
- [ ] **14. ⭐** What is the ratio of the value of payments made to orders received for each month of 2004? *(Rất sát Câu 23!)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_14.sql)
- [ ] **15. ⭐** What is the difference in the amount received for each month of 2004 compared to 2003? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_15.sql)
- [ ] **16.** *(Procedure)* Report the amount ordered in a specific month & year for customers whose name contains a given string. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_16.sql)
- [ ] **17.** *(Procedure)* Change the credit limit of all customers in a specified country by a specified percentage. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_17.sql)
- [ ] **18.** Basket analysis: Report the names of products that appear in the same order 10 or more times. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_18.sql)
- [ ] **19. ⭐** ABC reporting: Compute the revenue generated by each customer based on their orders, and each customer's revenue as a percentage of total revenue. Sort by customer name. *(Cực sát Câu 21 & 25!)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_19.sql)
- [ ] **20. ⭐** Compute the profit generated by each customer based on their orders + percentage of total profit. Sort by profit descending. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_20.sql)
- [ ] **21.** Compute the revenue generated by each sales representative based on orders from their customers. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_21.sql)
- [ ] **22.** Compute the profit generated by each sales representative. Sort descending. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_22.sql)
- [ ] **23.** Compute the revenue generated by each product, sorted by product name. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_23.sql)
- [ ] **24.** Compute the profit generated by each product line, sorted by profit descending. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_24.sql)
- [ ] **25. ⭐** Compute the ratio for each product of sales for 2003 versus 2004. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_25.sql)
- [ ] **26. ⭐** Compute the ratio of payments for each customer for 2003 versus 2004. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_26.sql)
- [ ] **27. ⭐** Find the products sold in 2003 but not 2004. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_27.sql)
- [ ] **28. ⭐** Find the customers without payments in 2003. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/General-Queries/query_28.sql)

---

## Phần 6: Correlated Subqueries (4 câu — Truy vấn con tương quan, siêu hay ra!)
- [ ] **1. ⭐** Who reports to `Mary Patterson`? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Correlated-Subqueries/query_1.sql)
- [ ] **2. ⭐** Which payments in any month and year are more than twice the average for that month and year? Order by payment date. *(Trùng ~95% Câu 26!)* — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Correlated-Subqueries/query_2.sql)
- [ ] **3. ⭐** Report for each product the percentage value of its stock on hand as a percentage of the stock on hand for its product line. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Correlated-Subqueries/query_3.sql)
- [ ] **4. ⭐** For orders containing more than two products, report those products that constitute more than 50% of the value of the order. — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Correlated-Subqueries/query_4.sql)

---

## Phần 7: Spatial Data (6 câu — Tọa độ địa lý, thường KHÔNG thi)
- [ ] **1.** Which customers are in the Southern Hemisphere? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Spatial-Data/query_1.sql)
- [ ] **2.** Which US customers are south west of the New York office? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Spatial-Data/query_2.sql)
- [ ] **3.** Which customers are closest to the Tokyo office? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Spatial-Data/query_3.sql)
- [ ] **4.** Which French customer is furthest from the Paris office? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Spatial-Data/query_4.sql)
- [ ] **5.** Who is the northernmost customer? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Spatial-Data/query_5.sql)
- [ ] **6.** What is the distance between the Paris and Boston offices? — [Xem lời giải](https://github.com/Mikegr1990/ClassicModels-SQL-Solutions/blob/main/Spatial-Data/query_6.sql)
