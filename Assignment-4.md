## James Sharma
## May 3, 2024
## Data Management, Maintenance, And Reporting
## Assignment 4

# Introduction 

For this module, we explored the more advanced approaches to Tableau. First, we developed the relationship between the tables. Then, we were asked to create three layers: physical, logical, and relational. Furthermore, we investigated moving averages, table functions, such as Index(), First(), and Rank(). Moreover, I developed a level of detail expression examining the deaths to confirmed cases in a fixed country on a fixed date. I concluded that, although the visuals are incredibly striking, the query and download time were too long. 
Tableau’s Table Functions

## Index and First
Index assigns the number of the row in a specific column and counts downward, while the First() function assigns a number across rows. 
 
![Picture1](https://github.com/jimsharma206/BIDD330_Spring2024/assets/118120798/8f8230a9-3e2d-4dc0-8370-ac676b4aa8bf)

## Rank
The image below is the built-in rank function. It is ranking each row (county/ Admin Region 2) by confirmed cases. We use either “asc” or “desc” or go from least to most, or most to least. 

 
![Picture2](https://github.com/jimsharma206/BIDD330_Spring2024/assets/118120798/ea574924-1f26-4a00-907b-cc44e50bdaee)


## Tableau Level of Detail 
I created a measurement that compares the sum of deaths to sum of confirmed cases at a fixed country on a fixed date. 
 
![Picture3](https://github.com/jimsharma206/BIDD330_Spring2024/assets/118120798/ac56723f-3c49-488d-a6fb-67baf3c7788a)


## Tableau Makes Beautiful Visualizations
Undoubtedly, Tableau makes picturesque visualizations with incredible detail. I found Tableau rather easy to use. I especially liked the maps. In the below image, we have used states/ “Admin Region 1” as the rows, and death change as a percent of the total as the column. We used county to add detail. 
 
![Picture4](https://github.com/jimsharma206/BIDD330_Spring2024/assets/118120798/3fbd4b05-53ac-4d99-b041-f774c9d85af0)

## Transform Within Tableau
When we imported the longitude and latitude to excel, they were strings. However, we can use the Makepoint function to transform them into floats so we can use them for geographic points. 
 
![Picture5](https://github.com/jimsharma206/BIDD330_Spring2024/assets/118120798/dd537ddd-7f22-4eb3-8f96-1dae51a52e45)



## Tableau Is Not Worth It
Tableau is not worth using because query times are too long, downloading extracts are too long, and having to use multiple layers was frustrating. I probably spent most of the last week waiting for queries to execute or for extracts to download. For me, it removes the fun out of investigating data. 

![Picture6](https://github.com/jimsharma206/BIDD330_Spring2024/assets/118120798/a019a399-7449-4d9b-a63a-65f357fc9c15)


![Picture7](https://github.com/jimsharma206/BIDD330_Spring2024/assets/118120798/814022f1-5e13-473c-b659-f6a0947004db)

 
 
# Conclusion
In this module, I delved into advanced Tableau techniques. Initially, I established relationships between tables. Subsequently, I was tasked with creating three layers: physical, logical, and relational. Additionally, I explored concepts like moving averages and table functions such as Index(), First(), and Rank(). Moreover, I crafted a level of detail expression to analyze the mortality rate by examining deaths relative to confirmed cases within a fixed country on a fixed date. However, despite the visually striking results, I encountered challenges with lengthy query and download times.
