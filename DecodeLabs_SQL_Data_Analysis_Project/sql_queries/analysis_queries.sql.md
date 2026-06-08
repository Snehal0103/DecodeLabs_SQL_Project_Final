**QUERY 1 — VIEW COMPLETE DATASET**

Understand dataset structure.



**SELECT \* FROM orders;**





QUERY 2 — TOTAL NUMBER OF ORDERS

Business order volume analysis.



**SELECT COUNT(\*) AS Total\_Orders**

**FROM orders;**



**QUERY 3 — TOTAL REVENUE**

Company revenue analysis.



**SELECT SUM(TotalPrice) AS Total\_Revenue**

**FROM orders;**



QUERY 4 — AVERAGE ORDER VALUE

Customer spending behavior.



**SELECT AVG(TotalPrice) AS Average\_Order\_Value**

**FROM orders;**



**QUERY 5 — TOP SELLING PRODUCTS** ⭐

Find best performing products.



**SELECT Product,**

**COUNT(Product) AS Total\_Orders**

**FROM orders**

**GROUP BY Product**

**ORDER BY Total\_Orders DESC**

**LIMIT 10;**





**QUERY 6 — HIGHEST REVENUE PRODUCTS ⭐**

Revenue contribution analysis.



**SELECT Product,**

**SUM(TotalPrice) AS Revenue**

**FROM orders**

**GROUP BY Product**

**ORDER BY Revenue DESC**

**LIMIT 10;**



**QUERY 7 — PAYMENT METHOD ANALYSIS ⭐**

Customer payment preferences.



**SELECT PaymentMethod,**

**COUNT(\*) AS Total\_Transactions**

**FROM orders**

**GROUP BY PaymentMethod**

**ORDER BY Total\_Transactions DESC;**



**QUERY 8 — ORDER STATUS ANALYSIS ⭐**

Business operations analysis.



**SELECT OrderStatus,**

**COUNT(\*) AS Total**

**FROM orders**

**GROUP BY OrderStatus;**



**QUERY 9 — HIGH VALUE ORDERS ⭐**

Premium customer analysis.



**SELECT \***

**FROM orders**

**WHERE TotalPrice > 2000;**



**QUERY 10 — SORT ORDERS BY REVENUE** ⭐

Find biggest transactions.



**SELECT \***

**FROM orders**

**ORDER BY TotalPrice DESC;**



