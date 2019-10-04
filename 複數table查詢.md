http://www.codedata.com.tw/database/mysql-tutorial-5-join-union/

FROM table1, table2
or
FROM table1 INNER JOIN table2 ON/USING 條件
inner 可省略
or
FROM table1 LEFT/RIGHT OUTER JOIN table2 ON/USING 條件
OUTER一樣可以省略，有LEFT/RIGHT會被視為OUTER，沒有會被視為INNER
---------------------------------------------------------------------------

UNION 
把兩個以上的搜尋結果並在一起
SELECT ename, salary, hiredate from cmdev.emp WHERE salary < 2000 
UNION 
SELECT ename, salary, hiredate from cmdev.emp WHERE hiredate > '1982-1-1';
就是找 1982/1/1 以後才被雇用的人，或者是薪水小於2000的人
UNION有幾個條件要注意，
1.所有的搜尋結果return欄位數要一樣，不能第一個return兩欄，第二個return 三欄
2.雖然欄位數要一樣，但是可以搜尋不同欄位沒差，他就只是後面的搜尋結果並到前面的搜尋結果底下，然後return的欄位是以第一個為主，
  所以可以寫成這樣:
SELECT ename, salary, hiredate from cmdev.emp WHERE salary < 2000 
UNION 
SELECT job, ename, comm from cmdev.emp;
但這樣寫沒意義啊，亂搞QQ
---------------------------------------------------------------------------