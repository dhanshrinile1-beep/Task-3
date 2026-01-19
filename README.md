SELECT BillingCountry, SUM(Total) AS total_sales
FROM Invoice
GROUP BY BillingCountry
ORDER BY total_sales DESC;
