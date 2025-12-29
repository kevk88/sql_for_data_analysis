Resources for Chapter 2
SAMPLING examples

SELECT column_a,column_b
FROM table
LIMIT 1000
;


Histogram and frequency plot query examples (IE frequency of values in each field)
commonly shown as a bar chart where x is the name of the field and Y is the frequency or number of times a value displays for a specific field. Assumes each row represents one inventory unit or one occurrence of a fruit

SELECT fruit, count(*) as quantity
FROM fruit_inventory
GROUP BY 1
;

This query basically grabs all the values in a fruit field (column) within a table called fruit_inventory. It counts the number of times a specific fruit is listed in the fruit column and displays the results with a column labeled "fruit". 1 is shorthand for fruit.

distribution of ages across unique customers.
SELECT age, count(customer_id) as customers
FROM customers
GROUP BY 1
;
queries a table "customers" for age (column) and the count of each unique customer's specific age. and group the results by age. 

so 200 customers could be age 21 
or 500 customers are age 35


use a hypothetical table called orders. return the distribution of the number of orders per customer.
count the number of orders placed by each customer_id in the subquery
the outer query uses the number of orders as a category and counts the number of customers that have placed that many orders:

SELECT orders, count(*) as num_customers
FROM 
(
    SELECT customer_id, count(order_id) as orders
    FROM orders
    GROUP BY 1
)a
GROUP BY 1
;

The subquery produces one row per customer_id with orders = count(order_id) (how many orders that customer placed).

The outer query then groups by that orders number and counts how many customers fall into each bucket.

Final output: for each orders value (1, 2, 3, …), num_customers tells you how many customers placed that many orders.


Binning examples. binning is grouping data together into buckets, IE to get an idea of the number of customers who fall within a specified range or a bucket of users that fit a specified range. Great to use with CASE statements to limit the number of bins or buckets and how the bins are named

example: we want to offer discounted shipping and we want to know how many customers will be affected. Group order_amount into three buckets using a CASE statement:

SELECT case when order_amount <= 100 then 'up to 100'
when order_amount <= 500 them '100-500'
else '500+' end as amount_bin,
case when order_amount <= 100 then 'small'
when order_amount <= 500 then 'medium'
else 'large' end as amount_category,
count(customer_id) as customers
FROM orders
GROUP BY 1,2
;

so this query is doing a lot. but its not too complex. 
The first case statement is creating a new column as amount_bin.
amount_bin has three rows:
'up to 100'
'100-500'
'500+'
the second column is amount_category which basically just renames amount_bin into a more business friendly description
'small'
'medium'
'large'
the third column being created is customers column. Or the number of customers that fall into each bin or category. Notice the number of customers is grouped by amount_bin and amount_category. 

