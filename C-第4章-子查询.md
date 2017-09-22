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
-- 性能低，子查询涉及到分组则应该把分组结果提出到派生表中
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

````
-- 嵌套子查询，查询效率: M * N * P
SELECT order_id, customer_id, employee_id, order_date, required_date
FROM orders A
WHERE order_date = (
    SELECT MAX(order_date) FROM orders B 
    WHERE A.employee_id = B.employee_id
      AND A.order_id = (SELECT MAX(order_id) FROM orders C WHERE A.employee_id = c.employee_id)
);
````       

````
-- 相关子查询, 查询效率: M * N + M * P
SELECT order_id, customer_id, employee_id, order_date, required_date
FROM orders A
WHERE order_date = (SELECT MAX(order_date) FROM orders B WHERE A.employee_id = B.employee_id)
  AND order_id = (SELECT MAX(order_id) FROM orders B WHERE A.employee_id = B.employee_id);
````

````
-- 派生表，笛卡尔积: M + N + P
SELECT C.order_id, A.customer_id, A.employee_id, B.order_date, A.required_date
FROM orders A,
     (SELECT employee_id, MAX(order_date) FROM orders GROUP BY employee_id) B,
     (SELECT employee_id, MAX(order_id) FROM orders GROUP BY employee_id) C
WHERE A.employee_id = B.employee_id,
      A.employee_id = C.employee_id,
      A.order_date = B.order_date,
      A.order_id = C.order_id
````

## EXISTS谓词
> 来自西班牙(Spain)且有过订单的消费者

````
SELECT customer_id, company_name
FROM customer A
WHERE EXISTS (SELECT * FROM order_form B WHERE A.customer_id = B.customer_id)
````
 ### EXISTS、NOT EXISTS和IN、NOT IN在逻辑判断的区别
   1. EXISTS和NOT EXISTS是返回TRUE、FALSE
   2. IN和NOT IN返回TRUE、FALSE、UNKNOWN(对NULL的任何逻辑毕竟都返回UNKNOWN)
 ### EXISTS、NOT EXISTS和IN、NOT IN对于输入列表中的NULL值逻辑操作
   1. IN与EXISTS相同: EXISTS返回TRUE、FALSE，IN返回TRUE、UNKNOWN。由于过滤器对UNKNOWN处理方式与FALSE相同，所以IN实际逻辑返回
      TRUE、FALSE
   2. NOT IN和NOT EXISTS不同：NOT EXISTS返回TRUE、FALSE，NOT IN返回UNKNOWN、FALSE。同理，NOT IN实际返回FALSE、FALSE。

   ````
   -- NULL与任何值比较都是返回UNKNOWN，而UNKNOWN在集合中的显示结果就是NULL
   SELECT NULL IN ('A', 'B', NULL) COL \G
   COL: NULL

   SELECT NULL NOT IN ('A', 'B', NULL) COL \G
   COL: NULL
  
   -- 当IN和NOT IN的结果集依赖于UNKNOWN时则返回NULL，否则返回1和0（分别代表TRUE和FALSE）
   SELECT 'C' IN ('A', 'B') COL \G
   COL: 0
   
   SELECT 'C' NOT IN ('A', 'B') COL \G
   COL: 1

   SELECT 'C' IN ('A', 'B', NULL) COL \G
   COL: NULL

   SELECT 'C' NOT IN ('A', 'B', NULL) COL \G
   COL: NULL
   ````
## 派生表
  作者没有特别提这部分内容，就是说FROM里面的一张虚拟表，就是派生表了

## 子查询可以解决的经典问题
  没看明白，倒是朦胧的感觉到id INT UNSIGNED AUTO_INCREMENT的作用。其实，我还是觉得没啥用。

## 总结
  1. 不管是mysql，或者postgreSQL，更甚至于oracle，笛卡尔积运算、索引查询都是差不多的，它们之间差别对于开发人员而言，就是SQL优
     化、函数功能、支持特性等等。例如：分页、嵌套查询、子查询、派生表、临时表，不同的数据库有不同的优势，一般而言是越贵的数据库越好用。
  2. SQL最靠谱的优化方案就是通过笛卡尔积和索引解决。各种奇淫技巧只适用于特殊的数据库，而且很狭隘。
  3. 精熟于业务，依靠索引和笛卡尔积，适当的使用分页和子查询才是SQL的关键