## 游标的使用
  > 哪怕的最简单的SELECT查询模拟，游标的效率也会低半拍
  ````
  DROP PROCEDURE IF EXISTS CUR_TEMP
  DELIMITER $$
  CREATE PROCEDURE CUR_TEMP()
    BEGIN
      CREATE TEMPORARY TABLE tmp_tbl (
        id INT NOT NULL,
        name VARCHAR(32) NOT NULL,
        age TINYINT UNSIGNED NOT NULL
      );
      
      INSERT INTO tmp_tbl VALUES (1, 'TMB', 20), (2 , 'TBL', 31);
      SELECT * FROM tmp_tbl;
      SELECT * FROM area LIMIT 20;
      DROP TABLE tmp_tbl;
    END
  $$
  DELIMITER ;
  ````
  1. CALL CUR_TEMP();
  2. 上面的存储过程会返回两个SQL的查询结果，在Mysql的客户端没问题，但是应用程序怎么办？很麻烦！