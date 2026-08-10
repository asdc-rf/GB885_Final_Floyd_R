# GB885_Final_Floyd_R
Repository containing the colab notebook among other deliverables for the completion of the GB 885 final project, containing the information for RUSH sportswear

The notebook imports the products, retailer, and sales csv files, and merges them together based on the primary and foreign keys

The data was cleaned, adjusting the variables to be the correct data types (Units sold changed to integer, not object)

Checked for traditional and non traditional null values, one retailer with an ID of 999999999 also had quite a few other values missing, so that entire entry was removed, as little could be effectively gained from its prescence

No numeric outliers were detected

Some entries misspelled outlet as ootlet, so that was corrected

An entry with price per unit of 99999 was dropped, as it could not be reasonably determined what value it should have been

A total cost column (units sold times price per unit) in dollars was added

A column for the gender was added

Business Questions Answered:
  What product category had the highest sales in 2021
    Men's Street Footwear	28203256.0
  What state had the highest sales of women's products in 2021
    Maine	2176301.0
  What state had the highest sales of men's products in 2021
    Delaware	2334300.0
  What retailer purchased the most units in 2021
    Foot Locker	1096890.0
  What retailer purchased the most units in 2020
    Amazon	317930.0

Additional Business Questions
  What month saw the highest total sales
    July 12839719.0
  Units sold
    August 262586.0
  What sales method generated the most total sales
    Online 46942252.0
  Units sold
    Online	983961.0
