# 逻辑查询
  分解了11小结，搞了11个虚拟表，太多，看不下去。不过呢，我整理了一下，大概就是3-3原则
  1. 生成待处理集
     - 单表FROM
     - (INNER|LEFT|RIGHT)JOIN的笛卡儿积操作
     - FROM table t1, table t2, table t3... 简单粗暴的笛卡儿积，使用场景：学生成绩分级，student和grade必须全关联

***

![交集](https://www.w3schools.com/sql/img_innerjoin.gif)
![交集和左表全集](https://www.w3schools.com/sql/img_leftjoin.gif)
![交集和右表全集](https://www.w3schools.com/sql/img_rightjoin.gif)
![全集](https://www.w3schools.com/sql/img_fulljoin.gif)

***

  2. 过滤集合
     - WHERE
     - ON 
     - GROUP BY和HAVING
  3. 整理结果集
     - DISTINCT
     - ORDER BY
       ```` 
         -- 根据状态任意排序
         SELECT 
             t.*,
             CASE t.status
               WHEN '待检查' THEN '1'
               WHEN '已损坏' THEN '2'
               WHEN '检查完成' THEN '3'
               ELSE '4' 
             END AS ord_status
         FROM 
             table t  
         ORDER BY t.ord_status
       ````
     - LIMIT
# 物理查询
  - 大家都是玩索引的，后面详聊