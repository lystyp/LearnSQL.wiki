資料來源
http://www.codedata.com.tw/database/mysql-tutorial-basic-query/
------------------------------------------------------------------------------------
SQL五大資料格式
value(int, float), string, boolean, date, NULL
* * *
 
可以select不同資料庫的表格(cmdev資料庫的emp表格)
SELECT ename FROM cmdev.emp;
* * * 

可以把秀出來的欄位用字定義的名字
SELECT ename as new_name FROM cmdev.emp;
* * * 

大於、小於的條件不是只有數字，日期也可以
SELECT * FROM cmdev.emp WHERE hiredate > '1982-01-01';
* * * 

特殊邏輯:BETWEEN, IN
SELECT * FROM cmdev.emp WHERE salary >= 1000 AND salary <= 2000;
會等同於
SELECT * FROM cmdev.emp WHERE salary BETWEEN 1000 AND 2000;

SELECT * FROM cmdev.emp WHERE job = 'MANAGER' or job = 'SALESMAN';
會等同於
SELECT * FROM cmdev.emp WHERE job in ('MANAGER', 'SALESMAN');
* * * 

檢查NULL不能用 = ，要用IS 或 IS NOT!!!!!
* * * 

LIKE用法
%：0到多個任何字元
_ ：一個任何字元
這直接看網站比較快
* * * 

排序
ORDER BY 
可以特定欄位由大到小、由小到大，可以多個欄位比較(第一欄同則看第二欄)，
* * * 

限定回傳的比數
LIMIT 10 
只回傳10筆
LIMIT 10 20
先跳過前十筆，再回傳11~30共20筆
* * * 
