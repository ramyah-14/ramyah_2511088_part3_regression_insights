# Regression Model Equations

## Dependent Variable
The dependent variable for all regression models is:

**monthly_sales**

---

# Simple Regression Models

## Model 1: Marketing Spend Simple Regression

Equation:

monthly_sales = β0 + β1(marketing_spend) + ε

Fitted equation:

monthly_sales = β0 + 2.0519(marketing_spend) + ε

R² = 0.1574

Interpretation:
A 1-unit increase in marketing spend is associated with an estimated increase of 2.0519 units in monthly sales.

---

## Model 2: Footfall Simple Regression

Equation:

monthly_sales = β0 + β1(footfall) + ε

Fitted equation:

monthly_sales = β0 + 35.6415(footfall) + ε

R² = 0.7348

Interpretation:
Higher customer footfall is strongly associated with higher monthly sales.

---

## Model 3: Discount Percentage Simple Regression

Equation:

monthly_sales = β0 + β1(avg_discount_pct) + ε

Fitted equation:

monthly_sales = β0 - 114707.6607(avg_discount_pct) + ε

R² = 0.0057

Interpretation:
Discount percentage alone explains very little variation in sales in this dataset.

---

# Multiple Regression Model

The final multiple regression model includes:

- marketing_spend
- footfall
- avg_discount_pct
- inventory_availability_pct
- customer_rating
- region dummy variable

General equation:

monthly_sales = β0 + β1(marketing_spend) + β2(footfall) + β3(avg_discount_pct) + β4(inventory_availability_pct) + β5(customer_rating) + β6(region_North) + ε

Fitted equation:

monthly_sales = 114313.52
+ 1.1831(marketing_spend)
+ 33.9089(footfall)
- 53630.99(avg_discount_pct)
+ 2670.85(inventory_availability_pct)
+ 11600.91(customer_rating)
+ 3197.99(region_North)
+ ε

---

# Dummy Variable Explanation

Region was converted into dummy variables.

Reference category:

South region

Created dummy:

region_North:
1 = North region
0 = Other regions

The reference category is represented by the intercept.

---

# Residual Calculation

Predicted sales:

ŷ = β0 + β1X1 + β2X2 + ... + βnXn

Residual:

Residual = Actual monthly_sales - Predicted monthly_sales

---

# Final Model Selected

The multiple regression model was selected because it includes multiple business drivers and provides higher business usefulness than individual simple regression models.

The model explains sales variation using customer traffic, marketing investment, inventory availability, customer rating and regional differences.
