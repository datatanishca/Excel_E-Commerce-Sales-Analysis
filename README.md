# Excel_E-Commerce-Sales-Analysis
In this project, I used Excel to study online sales from Amazon, Flipkart and Myntra for an E-Commerce company.

The goal was to find out how much was sold, how well the product pages worked and whether the ads were worth the money.

The data
Table	What it holds
Amazon, Flipkart and Myntra sales	Daily views or clicks, add to cart, units and sales
SKU Master	Matches each website's product ID to one common SKU ID
Ads Report	Money spent on ads and sales that came from ads

Cleaning the data
Fixed the dates in the Flipkart data.
Removed duplicate rows from the Flipkart data.
Removed extra spaces in the Myntra data.
Removed commas from the Myntra impressions so Excel reads them as numbers.
Handling GST

GST here is 12%. Amazon and Flipkart sales included GST, but Myntra sales did not. To compare them fairly, I divided Amazon and Flipkart sales by 1.12.

