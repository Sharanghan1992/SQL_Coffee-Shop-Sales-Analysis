# SQL_Coffee-Shop-Sales-Analysis
The goal of this project was to analyze sales, customer behavior, and market trends for a coffee retail business across various cities using SQL. The project aimed to deliver data-driven insights into sales performance, customer segmentation, and market potential by city.
```SQL
SELECT * FROM city
SELECT * FROM customers
SELECT * FROM products
SELECT * FROM sales

--Q1) How many people in each city are estimated to consume coffee, 
--given that 25% of the population does?f
SELECT
	city_name,
	(population * 0.25) AS number_of_people,
	city_rank
FROM
	city
ORDER BY
	2 DESC

--Q2)Total Revenue from Coffee Sales
--	 What is the total revenue generated from coffee sales across all cities in
--the last quarter of 2023?
SELECT
	 city.city_name,
	 SUM(sales.total) AS total_sales
FROM
	city
JOIN
	customers ON customers.city_id = city.city_id
JOIN
	sales ON sales.customer_id = customers.customer_id
GROUP BY
	city.city_name
ORDER BY
	2 DESC

--Q3) How many uits of each coffee units have been sold?
SELECT
	products.product_name,
	COUNT(sales.product_id) AS number_of_products
FROM
	products
JOIN
	sales ON sales.product_id = products.product_id
GROUP BY
	products.product_name
ORDER BY
	COUNT(sales.product_id) DESC

--Q4) Average Sales Amount per City
--	  What is the average sales amount per customer in each city?
SELECT
	city.city_name,
	customers.customer_name,
	AVG(sales.total) AS total_sales
FROM
	city
JOIN
	customers ON customers.city_id = city.city_id
JOIN
	sales ON sales.customer_id = customers.customer_id
GROUP BY
	city.city_name,
	customers.customer_name
ORDER BY
	3 DESC

--Q5) City Population and Coffee Consumers
-- Provide a list of cities along with their populations and estimated coffee consumers.
--Assume 25% of the population drink coffee
SELECT * FROM city
SELECT * FROM customers
SELECT * FROM products
SELECT * FROM sales

WITH city_table AS
(
	SELECT
		city.city_name,
		(city.population * 0.25) AS coffee_customers
	FROM
		city
),
customers_table AS
(
	SELECT
		city.city_name,
		COUNT(DISTINCT customers.customer_id) AS unique_customers
	FROM
		sales
	JOIN
		customers ON customers.customer_id = sales.customer_id
	JOIN
		city ON city.city_id = customers.city_id
	GROUP BY
		city.city_name
)
SELECT
	ct.city_name,
	ct.coffee_customers,
	cust.unique_customers
FROM
	city_table ct
JOIN
	customers_table cust ON cust.city_name = ct.city_name;

--Q6) Top Selling Products by City
-- What are the top 3 selling products in each city based on sales volume?
SELECT *
FROM
(
	SELECT
		city.city_name,
		products.product_name,
		count(sales.sale_id) AS total_orders,
		RANK() OVER(PARTITION BY city.city_name ORDER BY COUNT(sales.sale_id) DESC) AS Rank
	FROM
		city
	JOIN
		customers ON customers.city_id = city.city_id
	JOIN
		sales ON sales.customer_id = customers.customer_id
	JOIN
		products ON products.product_id = sales.product_id
	GROUP BY
		city.city_name,
		products.product_name
) as t1
WHERE Rank <= 3

--Q7) Customer Segmentation by City
-- How many unique customers are there in each city who have purchased coffee products?
SELECT
	city.city_name,
	COUNT(DISTINCT sales.customer_id) AS number_of_customers
FROM
	city
JOIN
	customers On customers.city_id = city.city_id
JOIN
	sales On sales.customer_id = customers.customer_id
JOIN
	products On products.product_id = sales.product_id
GROUP BY
	city.city_name
ORDER BY
	COUNT(DISTINCT sales.customer_id) DESC

--Q8) Average Sale vs Rent
-- Find each city and their average sale per customer and avg rent per customer

WITH avg_sales_table AS
(
	SELECT
		city.city_name,
		city.estimated_rent,
		COUNT(DISTINCT sales.customer_id) AS total_customers,
		SUM(sales.total)/COUNT(DISTINCT sales.customer_id) AS avg_sales_per_customer
	FROM
		city
	JOIN
		customers ON customers.city_id = city.city_id
	JOIN
		sales ON sales.customer_id = customers.customer_id
	GROUP BY
		city.city_name,
		city.estimated_rent
)
SELECT
	city_name,
	estimated_rent,
	total_customers,
	avg_sales_per_customer,
	estimated_rent/total_customers AS avg_rent
FROM
	avg_sales_table
ORDER BY
	4 DESC

--Q9) Monthly Sales Growth
-- Sales growth rate: Calculate the percentage growth (or decline) in sales over different time periods (monthly) by each city.
WITH month_sales AS
(
SELECT
	city.city_name,
	YEAR(sale_date) AS year,
	MONTH(sales.sale_date) AS month,
	SUM(sales.total) AS total_sales,
	LAG(SUM(sales.total),1) OVER(PARTITION BY city.city_name ORDER BY YEAR(sale_date),MONTH(sales.sale_date)) AS last_month_sales
FROM
	city
JOIN
	customers ON customers.city_id = city.city_id
JOIN
	sales ON sales.customer_id = customers.customer_id
GROUP BY
	city.city_name,
	YEAR(sale_date),
	MONTH(sales.sale_date)
)
SELECT
	city_name,
	year,
	month,
	total_sales,
	last_month_sales,
	ROUND(((total_sales - last_month_sales) * 100.0) / NULLIF(last_month_sales, 0), 2) AS ratio
FROM
	month_sales




