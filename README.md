# \# Capstone 3: EmporiUm Northeast Sales Analysis

# 

# \## Overview

##### A Power BI report on EmporiUm's in-store and online sales in the

##### Northeast region (Maryland, Massachusetts, New Jersey, Maine), 2022-2025.

# 

# \## Report Pages

##### \- \*\*Sales Overview:\*\* monthly trend, sales by category, share by state, year filter

##### \- \*\*Top Books:\*\* top 10 general books with authors, and top 10 authors

# 

# \## Key Insights

##### \- Sales grew about 71% from 2024 ($7.5M) to 2025 ($12.8M). The peak month was December in 2024 and October in 2025.

##### \- Maryland led in 2024, but Massachusetts took over in 2025 with $4.6M, mainly because its online sales grew more than four times.

##### \- Technology \& Accessories had the highest sales in both years: $5.2M in 2024 and $8.7M in 2025.

##### \- Harry Potter and the Sorcerer's Stone is the top-selling book ($16.4K), but Suzanne Collins is the top author ($26.7K) because all three of her Hunger Games books sell well.

# \## Data Preparation

##### \- Combined store and online sales into one table (463,094 rows)

##### \- Took missing categories from the Products table

##### \- Standardized state names and matched authors to book titles

# 

# \## Data Model

##### The Sales table connects to Products, Store Locations, Regions and Calendar.

##### 

##### !\[Data model](data\_model.png)





# \## Assumptions

##### \- Online sales are counted by ship-to state

##### \- Repeated online rows were kept because there is no order ID

# 

# \## Video

##### 

##### \[Watch my Capstone 3 video](capstone3\_video.mp4)

##### \- Correction: at 4:05, Massachusetts online sales in 2025 were $2.5 million.



# \## Tools

##### Power BI Desktop, Power Query, DAX, GitHub

