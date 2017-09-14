## 独立子查询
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
-- mysql优化乏力，会进行多次分组，效率很低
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

````
-- 先分组再关联，避免多次分组
SELECT
  *
FROM order a
WHERE EXSIST (
              SELECT 
                *
              FROM (SELECT MAX(create_time) create_time FROM order GROUP BY DATE_FORMAT(create_time, '%Y%M')) b 
              WHERE DATE_FORMAT(a.create_time, '%Y%m') = DATE_FORMAT(b.create_time, '%Y%m');
             )

```` 

## 相关子查询
> 每个员工最大日期订单日期的订单
````
SELECT * FROM order a
WHERE EXSIST (SELECT 
                DATE_FORMAT(gmt_create, '%Y%m') max_date 
              FROM order b 
              GROUP BY employee_id 
              HAVING b.max_date = DATE_FORMAT(a.gmt_create, '%Y%m')
             );
````
