
🍽️ Danny's Diner Case Study – SQL Solutions
#
This project contains SQL solutions for the popular
8 Week SQL Challenge – Case Study 
#
#1: Danny’s Diner.

<p align="center">
  <img src="1.png" alt="Danny's Diner Banner" width="600">
</p>


📂 Dataset Tables

- sales → Order history
- menu → Item price list
- members → Membership start dates

📊 Entity Relationship Diagram
This diagram shows the relationship between the three main tables: Sales, Menu, and Members.
#
![Danny's Diner ER Diagram](er_diagram.png)
#
                                
📝 Case Study Questions and SQL Answers with steps

1️⃣ What is the total amount each customer spent at the restaurant?
- Steps:
- Join sales and menu to get item prices
- Group data by customer
- Calculate sum of price

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT customer_id, SUM(m.price) AS total FROM sales s JOIN menu m ON s.product_id = m.product_id GROUP BY customer_id; </pre>

2️⃣ How many days has each customer visited the restaurant?
- Steps:
- Count unique order_date values for each customer

- Query :<pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT customer_id, COUNT(DISTINCT order_date) AS No_visit FROM sales GROUP BY customer_id; </pre>


3️⃣ What was the first item from the menu purchased by each customer?
- Steps:
- Join sales and menu
- Find the earliest order date per customer
- Select the item from that date using window function(row_number)

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT * FROM ( SELECT *, ROW_NUMBER() OVER(PARTITION BY customer_id ORDER BY order_date) AS rn FROM sales AS s JOIN menu AS m USING(product_id) ) AS t WHERE rn = 1; </pre>


4️⃣ What is the most purchased item on the menu and how many times was it purchased by all customers?
- Steps:
- Join sales and menu 
- Count how many times each item,sort descending, and limit to 1.

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT m.product_name, COUNT(*) AS total_purchase FROM sales s JOIN menu m ON s.product_id = m.product_id GROUP BY m.product_name
ORDER BY total_purchase DESC LIMIT 1; </pre>

5️⃣ Which item was the most popular for each customer?
- Steps:
- Join sales and menu
- Count per item per customer
- Select the item from product using window function(rank)

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT * FROM ( SELECT customer_id, product_name, COUNT() AS total_orders, RANK() OVER(PARTITION BY customer_id ORDER BY COUNT() DESC) AS rn FROM sales s JOIN menu m USING(product_id) GROUP BY customer_id, product_name ) AS t WHERE rn = 1; </pre>

6️⃣ Which item was purchased first by the customer after they became a member?
- Steps:
- Join sales,menu and members and use CTE
- Compare order date with join date
- Take the earliest order after joining using window function(rank)

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> WITH onetable AS ( SELECT s.*, m.product_name, m.price, mb.join_date FROM sales s JOIN members mb USING(customer_id) JOIN menu m USING(product_id) WHERE order_date > join_date ), onetables AS ( SELECT *, RANK() OVER(PARTITION BY customer_id ORDER BY order_date ASC) AS rn FROM onetable ) SELECT customer_id, product_name FROM onetables WHERE rn = 1; </pre>

7️⃣ Which item was purchased just before the customer became a member?
- Steps:
- Join sales,menu and members and use CTE
- Find last purchase date before join date using window function(row_number)

- Query :<pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> WITH cte AS ( SELECT customer_id, product_name, order_date, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn FROM sales s JOIN menu m USING(product_id) JOIN members mb USING(customer_id) WHERE order_date < join_date ) SELECT customer_id, product_name FROM cte WHERE rn = 1; </pre>

8️⃣ What is the total items and amount spent for each member before they became a member?
- Steps:
- Join sales,menu and members
- Filter orders before join date
- Count items and sum prices per member

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT s.customer_id, COUNT(*) AS total, SUM(price) AS total_price FROM sales s JOIN menu m USING(product_id) JOIN members mb ON s.customer_id = mb.customer_id WHERE s.order_date < mb.join_date GROUP BY s.customer_id ORDER BY customer_id; </pre>


9️⃣ If each $1 spent equates to 10 points and sushi has a 2x points multiplier - how many points would each customer have?
- Steps:
- Join sales and menu
- Assign points →(Sushi → price * 20) ,(Others → price * 10) using conditional statements
- Total points per customer

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT customer_id, SUM( CASE WHEN product_name = 'sushi' THEN price * 20 ELSE price * 10 END ) AS points FROM sales s JOIN menu m USING(product_id) GROUP BY customer_id; </pre>

🔟 In the first week after a customer joins the program (including their join date) they earn 2x points on all items, not just sushi - how many points do customer A and B have at the end of January?
- Steps:
- Join sales,menu and member
- Identify 1st week after joining
- Double points for any item in that week
- Sushi always double points
- Sum points till 31 Jan

- Query : <pre style="background-color: white; color: black; padding: 10px; border: 1px solid #ddd;"> SELECT customer_id, SUM( CASE WHEN s.order_date BETWEEN join_date AND DATE_ADD(join_date, INTERVAL 6 DAY) THEN price * 20
WHEN product_name = 'sushi' THEN price * 20 ELSE price * 10 END ) AS points FROM sales s JOIN menu m USING(product_id) JOIN members mb USING(customer_id) WHERE s.order_date <= '2021-01-31' GROUP BY customer_id; </pre>







