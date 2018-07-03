              		   Programming with Big Data Lab Assignment – 2
Name: Aravind Sheri, Class ID – 18
Name: Dileep Durgam, Class ID – 03
Team-6

1.	Objective: Create a Hive table and load the data into the table from a CSV file and perform queries on the table.

a.	Table Creation and Loading Data:
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Zomato%20Table_Create_Load.PNG)
b.	Table Description:
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Table_Description.PNG)
c.	Loaded data in the table Zomato Table:
 
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Zomato%20Table_Data.PNG)
Query:1 – Group Count using count in Hive.
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Group_Count.PNG)
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Group_Count_Output.PNG)

Query:2 – Frequency of column value
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Frequency_BasedQuery.PNG)
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Frequency_BasedOutPut1.PNG)
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Frequency_BasedOutPut2.PNG)
Query:3 – Average cost and Ratings:

 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Res_Add_Ratings.PNG)
Query:4 – Split the string data of a certain column.

 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Locality_Split.PNG)
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Locality_Split_Output.PNG)
Query:5 – Features from the text
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/FeaturesFromTextQuery.PNG)
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/FeaturesFromTextQuery_Output.PNG)

Query:6- Statistics Query
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Statistics_Query.PNG)
Query:7- Saving the result in the result table
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/result_Table_Query.PNG)
 
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/result_Data.PNG)
Query:8 – Splitting the cuisines values
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Split.PNG)
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Split_Output.PNG)
 

Query:9 – Left Outer Join between Zomato Table and the result table.
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Left_Outer_Join_Query.PNG)
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Left_Outer_Join_Output.PNG)

Query:10 – Full Join
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Full_Join_Query.PNG)
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/Zomato/Full_Join_Output.PNG)

 


2.	Objective: Create a collection in Solr and perform the queries on the loaded data from a csv file.
Creation of the collection Super Heroes:
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/SuperHerosCreation.PNG)
Adding the column fields in the schema.xml file.
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/XML%20Fields.PNG)
Loading the CSV data into the table super_heros:
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/SuperHerosDataLoad.PNG)
 
Query:1- Get the data where publisher starts with DC and has any number of words after that.
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.DC.PNG)

Query:2 – Getting the data based on range of height
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.Height.PNG)

Query:3 – Publisher and Alignment of super heroes.
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.Alignment.PNG)

Query:4 – Boosting up the publisher by 2.
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.Boosting.PNG)
 
Query:5 – Publisher DC Comics
![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.DCComicsPublisher.PNG)
 
Query:6 – Proximity Search of publisher
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.Tilda.PNG)

Query:7 – Sorted Weight in descending order:
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.WeghtDesc.PNG)
Query:8 – Human OR Weight in a range
 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.HumanORWeight.PNG)

Query:9 – Getting the data using multiple AND statements.
 
![](https://github.com/sheriaravind/PBD-Spark_ICP-1/blob/master/Source/Screenshots/SuperHeros/2.MaleAndWeight.PNG)
Query:10-Nested AND and OR statements.

 ![](https://raw.githubusercontent.com/sheriaravind/PBD-Spark_ICP-1/master/Source/Screenshots/SuperHeros/2.AndOR.PNG)
