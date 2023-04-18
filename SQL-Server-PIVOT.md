# SQL Server PIVOT
select Customer, 
case when coalesce([jan-21],0)<0 then concat('(',coalesce([jan-21],0),'$)') else concat(coalesce([jan-21],0),'$') end  [jan-21],
case when coalesce([feb-21],0)<0 then concat('(',coalesce([feb-21],0)*-1,'$)') else concat(coalesce([feb-21],0),'$') end [feb-21] ,
concat(coalesce([Mar-21],0),'$') [Mar-21] ,
concat(coalesce([Apr-21],0),'$') [Apr-21]	,
concat(coalesce([May-21],0),'$')	[May-21],
concat(coalesce([Jun-21],0),'$') [Jun-21]	,
concat(coalesce([Jul-21],0),'$')[Jul-21],
concat(coalesce([Aug-21],0),'$') [Aug-21]	,
concat(coalesce([Sep-21],0),'$') [Sep-21],	
concat(coalesce([Oct-21],0),'$') [Oct-21],	
concat(coalesce([Nov-21],0),'$') [Nov-21],
concat(coalesce([Dec-21],0),'$') [Dec-21],
concat(
coalesce([jan-21],0)+
coalesce([feb-21],0)+
coalesce([Mar-21],0)+
coalesce([Apr-21],0)+
coalesce([May-21],0)+
coalesce([Jun-21],0)+
coalesce([Jul-21],0)+
coalesce([Aug-21],0)+
coalesce([Sep-21],0)+
coalesce([Oct-21],0)+
coalesce([Nov-21],0)+
coalesce([Dec-21],0),'$') Total
from 
(select format(sales_date,'MMM-yy') Date,
customer_id Customer,
cast (replace(amount,'$','') as int) Amountx
from sales_data) as t1
pivot
(
sum(amountx)
for Date 
in  ([jan-21] ,[feb-21],[Mar-21] ,[Apr-21]	,[May-21]	,[Jun-21]	,[Jul-21],	[Aug-21]	,[Sep-21],	[Oct-21],	[Nov-21],	[Dec-21])
) y
union 
select Customer, 
concat(coalesce([jan-21],0),'$') [jan-21],
concat(coalesce([feb-21],0),'$') [feb-21] ,
concat(coalesce([Mar-21],0),'$') [Mar-21] ,
concat(coalesce([Apr-21],0),'$') [Apr-21]	,
concat(coalesce([May-21],0),'$')	[May-21],
concat(coalesce([Jun-21],0),'$') [Jun-21]	,
concat(coalesce([Jul-21],0),'$')[Jul-21],
concat(coalesce([Aug-21],0),'$') [Aug-21]	,
concat(coalesce([Sep-21],0),'$') [Sep-21],	
concat(coalesce([Oct-21],0),'$') [Oct-21],	
concat(coalesce([Nov-21],0),'$') [Nov-21],
concat(coalesce([Dec-21],0),'$') [Dec-21], NULL Total
from 
(select format(sales_date,'MMM-yy') Date,
'Total' as Customer,
cast (replace(amount,'$','') as int) Amountx
from sales_data) as t1
pivot
(
sum(amountx)
for Date 
in  ([jan-21] ,[feb-21],[Mar-21] ,[Apr-21]	,[May-21]	,[Jun-21]	,[Jul-21],	[Aug-21]	,[Sep-21],	[Oct-21],	[Nov-21],	[Dec-21])
) y

[Rows to Column in SQL.pdf](https://github.com/RajeshYaramadi/My-Learnings/files/11265816/Rows.to.Column.in.SQL.pdf)
![image](https://user-images.githubusercontent.com/66559457/232889677-a9131437-d4fe-40e5-b5d7-278e3cbfff82.png)
