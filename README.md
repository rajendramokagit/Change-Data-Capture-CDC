CDC data flow
1. Source database
   
   Consider an SQL Server Employee table.
   Employee_ID	Name	Salary
   101	Raj	40000
   102	Kumar	50000
   103	John	60000
2. Capture changes
   
   Three operations happen:
   - INSERT: Employee 104 is added.
   - UPDATE: Employee 102 salary changes to 55000.
   - DELETE: Employee 103 is deleted.
   CDC captures these operations.
3. Azure Data Factory
   
   ADF pipeline extracts the CDC records and moves them into ADLS Gen2.
4. ADLS Gen2 – Bronze layer
   
   Raw CDC records are stored with operation type and timestamp.
   ID	Name	Salary	Operation
   104	David	45000	INSERT
   102	Kumar	55000	UPDATE
   103	John	60000	DELETE
5. Databricks – Silver layer
   
   PySpark reads the incoming CDC records, validates them, identifies the latest changes and applies the operations to the target Delta table.
6. Delta Lake – Gold layer
   
   The final employee table contains the latest business records and can be consumed by reporting applications.
7. Power BI
   
   Business users consume the latest employee information through dashboards and reports.




