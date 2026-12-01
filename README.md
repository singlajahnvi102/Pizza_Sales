# Pizza Sales Analysis | MySQL + Python

## Project Overview

In this project, I analysed one year of pizza sales data (January to December 2015) to understand the restaurant's sales performance, popular products, customer buying behaviour, busy hours, and ingredient requirements.

I worked on this project as a data analyst and treated the restaurant owner as my client. My main goal was to understand the business problems and find useful insights that could help the owner make better business decisions.

I used **MySQL** to write SQL queries and **Python** (Pandas, Matplotlib and Seaborn) in Jupyter Notebook for further analysis and visualisation.

I answered **19 business questions divided into 5 major business problems.**

## 1. Project Summary

| Metric | Value |
|---|---:|
| Total Revenue | 817,860.05 |
| Total Orders | 21,350 |
| Total Pizzas Sold | 49,574 |
| Average Order Value (AOV) | 38.31 |
| Average Pizzas per Order | 2.32 |

## 2. How I Worked on This Project

I followed these steps to complete the project:

1. **Understanding the business requirements:** First, I asked an AI assistant to act as a restaurant owner and provide business problems and questions that a data analyst should solve. I used those questions as the requirements for my project.

2. **Database creation:** I created four tables in MySQL and imported the given CSV files into the database.

3. **SQL analysis:** I wrote SQL queries to answer all 19 business questions and extract useful information from the database.

4. **Python analysis:** I connected MySQL with Python using `mysql-connector`, created DataFrames using Pandas, and prepared charts using Matplotlib and Seaborn.

5. **Debugging and learning:** Whenever I faced an error in SQL or Python, I used AI to understand the problem and find the correct solution. I also wrote the business insights in my own words and used AI to improve my English.

**Prompt 1: Client (stakeholder) prompt**

I am a data analyst working on a pizza restaurant's sales data from 2015. Act as the owner of the restaurant (the stakeholder). I have four tables: orders (order_id, date, time), order_details (order_details_id, order_id, pizza_id, quantity), pizzas (pizza_id, pizza_type_id, size, price) and pizza_types (pizza_type_id, name, category, ingredients). Tell me the business problems you want solved, and give me the important questions I should answer using MySQL and Python (Jupyter Notebook). Group the questions by business problem, and start with the easy ones and end with the harder ones.

**Prompt 2: Debugging prompt**

I am a data analyst using MySQL and Python (mysql-connector, pandas) in a Jupyter Notebook. Debug my SQL query and Python code. Here is my code and the error message: [paste code and error]. Explain what is wrong in simple words, then give me the corrected code.
## 3. Business Problems and Questions

I divided the project into five business problems:

| No. | Business Problem | Questions |
|---|---|---|
| 1 | Revenue and Sales Performance | Q1–Q4 |
| 2 | Product Strategy | Q5–Q9 |
| 3 | Time Patterns and Operations | Q10–Q13 |
| 4 | Customer Buying Behaviour | Q14–Q17 |
| 5 | Ingredients and Inventory Management | Q18–Q19 |

## 4. Dataset and Database Structure

**Dataset Source:** Pizza Place Sales – Maven Analytics Data Playground

The dataset contains one year of sales information, from 1 January 2015 to 31 December 2015.

I worked with four tables:

| Table Name | Rows | Description |
|---|---:|---|
| orders | 21,350 | Contains order date and time |
| order_details | 48,620 | Contains pizza quantity and order details |
| pizzas | 96 | Contains pizza size and price |
| pizza_types | 32 | Contains pizza names, categories and ingredients |

### Table Relationships

- `orders` is connected to `order_details` using `order_id`.
- `order_details` is connected to `pizzas` using `pizza_id`.
- `pizzas` is connected to `pizza_types` using `pizza_type_id`.

**Revenue Calculation:**

Revenue = Quantity × Pizza Price

In SQL, I used:

```sql
SUM(order_details.quantity * pizzas.price)
```

## 5. Business Analysis and Key Findings

### Problem 1: Revenue and Sales Performance

**Objective:** To understand the overall performance of the restaurant and identify changes in sales over time.

**Q1. What are the total revenue, total orders, pizzas sold and average order value?**

**Finding:**
- Total revenue was 817,860.05.
- The restaurant received 21,350 orders.
- A total of 49,574 pizzas were sold.
- The average order value was 38.31.

**Recommendation:** The restaurant can increase its average order value by introducing combo offers, add-ons and special deals.

**Q2. How does revenue change every month?**

**Finding:**

Monthly revenue remained almost stable throughout the year, ranging from around 64K to 72.5K. July had the highest revenue, while September and October had the lowest revenue.

**Recommendation:** The restaurant can introduce special offers during September and October to improve sales.

**Q3. What is the month-over-month revenue growth rate?**

**Finding:**

Monthly growth was not consistent. Sometimes revenue increased and sometimes it decreased. December recorded the highest decline of 8.09%.

**Recommendation:** The restaurant can introduce special Christmas and New Year offers to improve December sales.

**Q4. How does cumulative revenue grow throughout the year?**

**Finding:**

Revenue increased throughout the year. It started at 69,793.30 in January and reached 817,860.05 by December.

**Recommendation:** The owner can set monthly revenue targets of around 68K and compare actual revenue with the targets.

### Problem 2: Product Strategy

**Objective:** To identify the best-selling and lowest-performing pizzas and understand which products need more attention.

**Q5. Which are the top 5 and bottom 5 pizzas based on revenue?**

**Finding:**

The top 5 pizzas were:

1. Thai Chicken – 43,434
2. Barbecue Chicken – 42,768
3. California Chicken – 41,410
4. Classic Deluxe – 38,181
5. Spicy Italian – 34,831

The bottom 5 pizzas were:

1. Spinach Pesto – 15,596
2. Mediterranean – 15,361
3. Spinach Supreme – 15,278
4. Green Garden – 13,956
5. Brie Carre – 11,589

The top 5 pizzas contributed around 24.5% of total revenue, while the bottom 5 contributed only 8.8%.

I also noticed that three of the top five pizzas belonged to the chicken category.

**Recommendation:** The restaurant should promote the top-performing pizzas through special combos and offers. Before removing low-performing pizzas, the owner should also check their monthly performance.

**Q6. Which pizza category generates the highest revenue?**

**Finding:**

The four categories (Classic, Veggie, Supreme and Chicken) generated almost equal revenue. There was only around a 1% difference between them.

**Recommendation:** The restaurant should maintain all four categories because no category is performing significantly worse than the others.

**Q7. Which pizza size is the most popular?**

**Finding:**

Large pizzas were the most popular, followed by Medium and Small. XL and XXL sizes had very low sales. These two sizes were available only for The Greek Pizza.

**Recommendation:** The restaurant should focus more on Large and Medium pizzas. Before removing XL and XXL, the owner should consider that these sizes are available for only one pizza.

**Q8. Does the 80/20 Pareto rule apply to pizza revenue?**

**Finding:**

I found that the Pareto rule does not apply to this dataset.

The top 20% of pizzas (6 out of 32) generated only around 26% of total revenue. It took 22 pizzas, or around 69% of the menu, to generate 80% of revenue.

**Recommendation:** Revenue is distributed across most of the menu, so the owner should not remove pizzas based only on this analysis. The last 10 pizzas should be checked more carefully.

**Q9. Which pizzas are regularly among the worst performers every month?**

**Finding:**

- Brie Carre was among the three worst-performing pizzas in 11 out of 12 months.
- Green Garden appeared in the bottom three in 6 months.
- Calabrese and Mediterranean appeared in the bottom three in 4 months each.

Together, these four pizzas contribute around 6.9% of total revenue, which is approximately 56,000.

**Recommendation:** The restaurant should consider removing Brie Carre first. Green Garden also needs attention, while Calabrese and Mediterranean can be monitored for some more time before making a final decision.

### Problem 3: Time Patterns and Operations

**Objective:** To identify the busiest and slowest hours and days so that the restaurant can manage staff and stock properly.

**Q10. What are the busiest hours of the day?**

**Finding:**

I found two major busy periods:

- Lunch: 12 PM to 1 PM (2,520 and 2,455 orders).
- Dinner: 5 PM to 6 PM (2,336 and 2,399 orders).

Evening was the busiest period, followed closely by afternoon.

**Recommendation:** The restaurant should arrange more staff and maintain sufficient stock during lunch and dinner hours.

**Q11. Which day of the week receives the most orders?**

**Finding:**

Friday was the busiest day, with around 3,500 orders, while Sunday had the lowest number of orders, with around 2,600.

Weekdays had an average of 3,114 orders per day, compared to 2,891 orders on weekends.

**Recommendation:** The restaurant should arrange additional staff and stock on Thursday and Friday. It can also introduce family offers on Sundays.

**Q12. How do orders vary by hour and day of the week?**

**Finding:**

I used a heatmap to understand the relationship between order time and weekdays.

The busiest time was Thursday at 1 PM, with 438 orders.

Weekday lunch hours were much busier than weekend lunch hours. Friday and Saturday also received a good number of orders during late evening hours.

**Recommendation:** The restaurant should focus on staffing during weekday lunch hours and dinner time. It should also maintain sufficient kitchen staff until 9 PM on Fridays and Saturdays.

**Q13. What are the slowest hours, and can offers help increase orders?**

**Finding:**

Hours 9, 10 and 23 had very few orders throughout the year (1, 8 and 28 orders respectively).

Among the regular operating hours, 10 PM was the slowest hour, followed by 9 PM. There was also a drop in orders around 2 PM and 3 PM.

**Recommendation:** The restaurant can introduce combo offers during 2 PM to 3 PM and 9 PM to 10 PM. It can also consider opening at 11 AM and closing by 10 PM to avoid unnecessary staff costs during very quiet hours.

### Problem 4: Customer Buying Behaviour

**Objective:** To understand how many pizzas customers usually order and which pizzas they prefer to buy together.

**Q14. What is the average number of pizzas per order?**

**Finding:**

On average, customers ordered 2.32 pizzas per order.

**Recommendation:** Since customers already order more than one pizza on average, the restaurant can introduce multi-pizza combo offers.

**Q15. How many pizzas do customers usually order in one order?**

**Finding:**

- 38% of orders contained only one pizza.
- 28.8% contained two pizzas.
- 33.2% contained three or more pizzas.

This means around 62% of orders contained two or more pizzas.

**Recommendation:** The restaurant can target customers who order only one pizza by offering a discounted second pizza or additional items like drinks and sides. It can also introduce family packs for larger orders.

**Q16. Which pizzas are most frequently ordered together?**

**Finding:**

The most frequently ordered combinations were:

1. Hawaiian and Thai Chicken – 270 orders.
2. Barbecue Chicken and Pepperoni – 269 orders.
3. Hawaiian and Pepperoni – 259 orders.

I noticed that Hawaiian and Pepperoni appeared in many combinations because they are popular choices among customers.

**Recommendation:** The restaurant can create combo offers using these popular pizza combinations.

**Q17. What are the highest-value orders and what do they contain?**

**Finding:**

The highest order value was 444.20 for order 18845, which contained 28 pizzas.

The second-highest order was 417.15 and contained 25 pizzas.

The top two orders were around 11 times higher than the average order value.

These orders contained a large number of pizzas and different varieties, which may indicate group or party orders.

**Recommendation:** The restaurant can introduce special party packs and bulk discounts for customers placing large orders. It can also accept advance orders for group events.

### Problem 5: Ingredients and Inventory Management

**Objective:** To identify the most important ingredients and understand how much revenue could be affected if an ingredient runs out of stock.

**Q18. Which ingredients are used in the best-selling pizzas?**

**Finding:**

The ingredients appearing in the highest number of pizzas sold were:

- Garlic – 27,913 pizzas (around 56%).
- Tomatoes – 27,052 pizzas.
- Red Onions – 19,834 pizzas.

This analysis counts the number of pizzas containing an ingredient, not the actual quantity used.

**Recommendation:** The restaurant should maintain sufficient stock of garlic, tomatoes and red onions. It should also keep backup suppliers, especially for ingredients that spoil quickly.

**Q19. How much revenue could be affected if an important ingredient runs out?**

**Finding:**

I calculated the revenue generated by pizzas containing each ingredient.

- Garlic: 59.2% of revenue (around 484,000).
- Tomatoes: 57.2% of revenue (around 468,000).
- Red Onions: 41.5% of revenue (around 339,000).
- Red Peppers: 34.8% of revenue.

These percentages overlap because a single pizza can contain multiple ingredients. They represent the revenue associated with pizzas containing an ingredient, not the actual revenue loss if that ingredient becomes unavailable.

**Recommendation:** The restaurant should give special attention to garlic, tomatoes and red onions. It should check stock regularly, maintain safety stock and arrange backup suppliers.

## 6. Overall Business Recommendations

Based on my analysis, I would suggest the following actions to the restaurant owner:

1. **Increase average order value:** Introduce combo offers, add-ons and discounts on second pizzas to encourage customers to spend more.

2. **Improve staff planning:** Keep more staff available during lunch and dinner hours, especially on Thursday and Friday.

3. **Increase sales during slow hours:** Introduce special offers during afternoon and late evening hours. Family deals can also help improve Sunday sales.

4. **Review low-performing products:** Consider removing Brie Carre first and carefully monitor Green Garden, Calabrese and Mediterranean before making further menu changes.

5. **Maintain important ingredients:** Give priority to garlic, tomatoes and red onions because many pizzas depend on these ingredients.

## 7. Limitations of the Project

While working on this project, I also identified some limitations:

- The dataset contains only one year of sales data (2015), so I cannot confirm yearly seasonal trends.
- There is no cost or profit information, so I analysed revenue rather than actual profit.
- Ingredient analysis is based on whether an ingredient is present in a pizza, not how much of it is used.
- There are no customer IDs, so I could not analyse repeat customers or customer retention.

## 8. How to Run This Project

**Step 1:** Create the four tables in MySQL using the SQL table structure provided in this project.

**Step 2:** Import all four CSV files into the database.

**Step 3:** Install the required Python libraries.

```bash
pip install mysql-connector-python pandas matplotlib seaborn jupyter
```

**Step 4:** Connect MySQL with Python using the following code.

```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    user="your_user",
    password="your_password",
    database="your_database"
)

cursor = conn.cursor()
```

**Step 5:** Open the Jupyter Notebook and run the cells in the correct order.

*Note: Replace the connection details with your own MySQL credentials. Do not upload your actual database password to GitHub.*

## 9. Tools and Technologies

- MySQL – Database creation and SQL analysis.
- Python – Further data analysis.
- Pandas – Data manipulation and analysis.
- Matplotlib – Data visualisation.
- Seaborn – Statistical charts and visualisation.
- Jupyter Notebook – Writing and running Python code.

## 10. Dataset Credit

Dataset: Pizza Place Sales

Source: Maven Analytics Data Playground.

## 11. About Me

**Jahnvi Singla**

MBA (Business Analytics) | Aspiring Data Analyst

GitHub: [singlajahnvi102](https://github.com/singlajahnvi102)

I enjoy working with data, solving business problems and finding insights that can help organisations make better decisions.
