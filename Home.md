# 2025-09-01
## eMaterial 新建工厂
### 首先需要和SAP组确认工厂别和产品线
### 数据库中增加组织 
> insert Department values(62,'TW_PLANT',0,0) 
> insert Department values(63,'TW-XZ',62,0)  
> insert Department values(64,'TIH1-ALL',63,1) 
> insert Department values(65,'TIH1',63,1)
### 根据User提供的人名，增加各个角色，注意TIH1-ALL，TIH1都需要增加