# 独立子查询
> 查询每个美国员工至少处理过一次订单的客户
1. 订单表中存储了所需数据
2. 需要员工列表
3. 对客户分组操作
   
````
SELECT 
  custom_id
FROM order
WHERE 
    empolyee_id IN (SELECT 
                      id 
                    FROM employee 
                    WHERE 
                        county = 'USA'
                    )
GROUP BY custom_id
HAVING COUNT(DISTINCT employee_id) = (SELECT 
                                        COUNT(id) 
                                      FROM employee 
                                      WHERE 
                                         county = 'USA'
                                      ) 
````

> 每月最后实际订单日期的所有订单
1. 一张订单表足矣
2. 每月最后订单日期独立成一个子查询

````
SELECT 
  * 
FROM order
WHERE 
  DATE_FORMAT(create_time, '%Y%m') IN (SELECT 
                                         MAX(create_time, '%Y%m')
                                       FROM order
                                       GROUP BY 
                                         DATE_FORMAT(create_time, '%Y%m')
                                      )
````
 
> 每个员工最大日期订单日期的订单