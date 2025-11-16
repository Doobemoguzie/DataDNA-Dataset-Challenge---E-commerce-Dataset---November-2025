# 📊 E-Commerce Analytics Dashboard  
### **DataDNA Challenge – November 2025 (Onyx Data)**  
### **By *Doobem***  

🔗 **LinkedIn:** [Doobem Oguzie](https://www.linkedin.com/in/prosper-oguzie-54a706336)  
📧 **Email:** Prosperoguzie379@gmail.com  
💻 **GitHub:** [Doobemoguzie](https://github.com/Doobemoguzie)  

---

## 📝 Overview  

This project was created for the **Onyx Data DNA Challenge – November 2025**, focusing on analyzing an international e-commerce dataset from a global software retailer.  

The goal was to build a **clean, insight-driven Power BI dashboard** that addresses business questions around:

- Sales trends  
- Customer loyalty and retention  
- Product and subscription plan performance  
- Discount effectiveness  
- Pricing behavior across countries  
- Refund patterns  

The final solution is a **4-page Power BI dashboard** built with a professional layout, dynamic measures, and clear storytelling.

---

## 📂 Data Source  

The dataset is provided by **Onyx Data** as part of the **DataDNA November 2025 challenge**.  
It contains four sheets:

| Sheet | Description |
|-------|-------------|
| **Events** | Transaction-level sales data (revenue, price, channel, type, refunds, discounts) |
| **Products** | Product master list (category, plan type, subscription cycle, vendor) |
| **Customers** | Customer demographics (region, country, age band, acquisition channel) |
| **DataDictionary** | Definitions and explanations of all columns |

**Dataset summary:**  
- **48,000+ order events**  
- **4,000 customers**  
- **101 products**  
- **10 countries**  
- **Time period:** Apr 2024 → Oct 2025  

---

## 🎯 Objectives  

This dashboard answers the following business questions:

### 🔹 **Sales Performance**
- How do total sales change by month?  
- Which channels generate the most revenue?

### 🔹 **Customer Loyalty**
- Which channels bring the most repeat (loyal) customers?  
- What percentage of sales comes from loyal customers?  
- How long does it take for a customer to make a second purchase?

### 🔹 **Products & Plans**
- Which products and plans sell the most?  
- Which products are most popular among loyal customers?  
- Do annual plans bring higher revenue per customer than monthly plans?

### 🔹 **Discounts & Refunds**
- Which discount codes are used most?  
- Do discounts increase repeat purchase rates?  
- Where do refunds occur most (by country or channel)?  
- What are the common reasons for customer refunds?

---

## 🧮 Some Key DAX Measures  

```DAX
Total Revenue = SUM(Events[net_revenue_usd])

Average Selling Price = 
AVERAGE(Events[unit_price_local])

Loyal Customer = 
CALCULATE(DISTINCTCOUNT(Events[customer_id]),FILTER(Events,[Customer Orders] > 10))

Refund Count = 
CALCULATE(COUNTROWS(Events),
Events[is_refunded] = TRUE())

Days to 2nd Purchase = 
VAR Cust = SELECTEDVALUE(Events[customer_id])
VAR FirstPurchase = 
    CALCULATE(
        MIN(Events[event_date]),
        Events[customer_id] = Cust
    )
VAR SecondPurchase =
    CALCULATE(
        MINX(
            FILTER(
                ALL(Events),
                Events[customer_id] = Cust && 
                Events[event_date] > FirstPurchase),Events[event_date]))
RETURN
IF(ISBLANK(SecondPurchase),BLANK(),
DATEDIFF(FirstPurchase, SecondPurchase,DAY))

```

# 📄 Dashboard Pages Overview  
A summary of the analysis and insights included in the Power BI dashboard for the Onyx Data DNA Challenge (Nov 2025).

---

## 1️⃣ **Sales Overview**

- **Total Revenue**  
- **Average Selling Price**  
- **Total Customers**  
- **Monthly Revenue Trend**  
- **Revenue by Channel**  
- **Average Selling Price (ASP) by Country**  

---

## 2️⃣ **Customer Loyalty & Retention**

- **Loyal Customer Percentage**  
- **Loyal Revenue Percentage**  
- **Repeat Customers by Channel**  
- **Days Between First and Second Purchase**  
- **Retention Insights**

---

## 3️⃣ **Products & Plans Performance**

- **Top-Selling Products**  
- **Sales by Product Category**  
- **Revenue from Monthly vs Annual Plans**  
- **Loyalty by Product**  

---

## 4️⃣ **Discounts & Refunds**

- **Most Used Discount Codes**  
- **Revenue from Discounted Orders**  
- **Discount Impact on Repeat Behavior**  
- **Refund Rate by Product and Channel**

---

# 🔍 Key Findings

### ⭐ **Sales**
- Website is the top revenue channel, contributing nearly half of total revenue.  
- Sales grow steadily across the dataset period due to subscription renewals.

### ⭐ **Loyalty**
- Most customers made multiple purchases, showing strong retention.  
- Direct Sales and Website channels produce the most loyal customers.

### ⭐ **Products & Plans**
- Annual subscription plans generate higher revenue per customer than monthly plans.  
- Productivity and Collaboration products dominate overall revenue.

### ⭐ **Discounts & Refunds**
- Several discount codes strongly boost repeat purchases.  
- Refunds are concentrated in specific regions, indicating pricing or expectation misalignment.

---

# 🖼️ Dashboard Page and Data Model Previews



- 📌**Sales Summary** ![Page 1: Sales Overview](/E-Commerce%20Dashboard%20Visuals/Sales%20Summary.PNG)  
- 📌**Customer Summary** ![Page 2: Customer Loyalty & Retention](/E-Commerce%20Dashboard%20Visuals/Customer%20Summary.PNG)
- 📌**Product Summary** ![Page 3: Products & Plans Performance](/E-Commerce%20Dashboard%20Visuals/Product%20Summary.PNG) 
- 📌**Discount and Refund Summary** ![Page 4: Promotions, Pricing & Refunds](/E-Commerce%20Dashboard%20Visuals/Discount%20and%20Refund%20Summary.PNG)

- 📌**Data Model** ![Data Model](/E-Commerce%20Dashboard%20Visuals/Data%20Model.PNG)
---

# 📂 Power BI Report Access

🔶 *[Download PBIX File from GitHub](/Power%20Bi%20Dashboard%20Representation.pbix)*

---

# ✅ Conclusion

This Power BI dashboard provides a comprehensive view of:

- Revenue drivers  
- Customer loyalty patterns  
- Product and plan performance  
- Pricing behaviors  
- Promotion effectiveness  

It equips stakeholders with insights to:

- Improve customer retention  
- Strengthen channel performance  
- Optimize pricing and discounts  
- Reduce refund rates  
- Increase revenue through high-performing plans and products  

This project represents my contribution to the **Onyx Data DNA Challenge (Nov 2025)** and demonstrates my ability to analyze real-world datasets and convert them into meaningful business insights.

---

