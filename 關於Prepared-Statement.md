http://www.codedata.com.tw/database/mysql-tutorial-12-prepared-statement/
與View不同，View是做一個假table，實際上還是跟直接下指令查詢沒兩樣，
Prepared Statement是把一個複雜的查詢直接寫好一個自定義的指令存下來，底層會把這些操作可以執行的部分先執行好，
我下次只要呼叫那個指令，他就會直接跑剩下的部分，我把變數帶進去就好了，這樣可以加快查詢速度

設變數
SET @par_a = '123'

查詢變數
SELECT @par_a

設定加查詢
SELECT @par_a := '456'

定義Prepared Statement > 設定變數 > 執行Prepared Statement
PREPARE show_andy from 'SELECT * FROM userinfo WHERE Name = ?' 
SET @andy_name = 'Andy'
EXECUTE show_andy USING @andy_name

刪除
DEALLOCATE PREPARE show_andy
or
DROP PREPARE show_andy

這是綁使用者的，所以登出就會被清掉了
