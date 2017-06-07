## OQS Reports

OQS comes with a standard reporting solution that integrates straight into SQL Server Management Studio and allows you to query, visualize, and analyze the data inside OQS.

Here is a screenshot of the integrated OQS report: 
![](https://github.com/OpenQueryStore/OpenQueryStore/blob/master/Images/OQS_Report.PNG)

Let's go through the report starting at the top left:
* The donut chart display the top 10 queries that have been executed in the last hour based on the average elapsed time of the query.
* The bar chart next to it shows the top 10 queries in the last hour based on the amount of executions. 
* The line chart returns the amount of unique query executions in the last hour. Compared to the bar chart on the left, this graph does not return a total amount of executions but rather the amount of unique, distinct, queries that have been executed.
* The last chart on the top row is the Execution Plan Diversity tree map. This chart shows the amount of different types of execution plans in the last hour. If you mouse-over one of the blocks a popup will tell you what type of plan the count represents (for instance: Ad-hoc or Proc).

