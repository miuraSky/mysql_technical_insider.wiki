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
-- 性能底，子查询涉及到分组则应该把分组结果提出到派生表中
SELECT * FROM order a
WHERE DATE_FORMAT(a.gmt_create, '%Y%m%d') =
   (SELECT DATE_FORMAT(MAX(gmt_create), '%Y%m%d') 
    FROM order b
    WHERE a.employee_id = b.employee_id 
    GROUP BY employee_id 
    );
````

````
-- 分组查询使用派生表
SELECT a.id, a.custom_id, a.employee_id, DATE_FORMAT(b.order_date, '%Y-%m-%d')
FROM order_form a, 
     (SELECT employee_id, MAX(gmt_create) order_date FROM order_form GROUP BY employee_id) b
WHERE a.employee_id = b.employee_id 
  AND DATE_FORMAT(a.gmt_create, '%Y%%m%d') = DATE_FORMAT(b.order_date, '%Y%m%d');
````

> 每个员工最大日期订单日期的最后的订单
       
## 总结
  1. 其实，不管是mysql，或者postgreSQL，更甚至于oracle，笛卡尔积运算、索引查询都是差不多的，它们之间差别对于开发人员而言，就是SQL优
     化、函数功能、支持特性等等。例如：分页、嵌套查询、子查询、派生表、临时表，不同的数据库有不同的优势，一般而言是越贵的数据库越好用。
  2. 也就是说，SQL最靠谱的优化方案就是通过笛卡尔积和索引解决。各种奇淫技巧只适用于特殊的数据库，而且很狭隘。
  3. 精熟于业务，依靠索引和笛卡尔积，适当的使用分页和子查询才是SQL的关键