本篇重點：
* 四種預存程序
* 


# 四種預存程序

接下來就可以開始在專案中下指令。 <br/><br/>
DB_xxx (右鍵) --> 加入 --> 現有項目 --> 現有的SQL檔案。
> 【補充】命名規則<br/>
[新增] usp_Add_Axxx；[修改] usp_Upd_Uxxx；[刪除] usp_Del_Dxxx；[查詢] usp_Sel_Sxxx <br/><br/>

基本上，指令與另一篇文章中

1. 新增語法
```
CREATE Procedure usp_Add_Axxx (名稱)
	(
        @欄位1 資料型態,
        @欄位2 資料型態,
        @欄位3 資料型態,
	)
AS
INSERT INTO 資料表 (欄位1,欄位2,欄位3,欄位4,欄位5) VALUES (@欄位1,@欄位2,@欄位3,數值,數值)
GO
```
> 欄位 1、2、3 設定為參數，所以在 VALUES() 中要加上 @，才能夠抓取值；欄位 4、5 則是直接代入數值即可。
2. 修改語法
```
CREATE Procedure usp_Upd_Uxxx (名稱)
　　　　(
　　　　@欄位1 資料型態,
　　　　@欄位2 資料型態
　　　　)
AS
UPDATE 資料表 SET 欄位1=@欄位1 WHERE 欄位2=@欄位2
GO
```
3. 刪除語法
```
CREATE Procedure usp_Del_Dxxx (名稱)
　　　　(
　　　　@欄位 資料型態
　　　　)
AS
DELECT FROM 資料表 WHERE 欄位 = @欄位 (條件)
GO
```
4. 查詢語法
```
CREATE Procedure usp_Sel_Sxxx (名稱)
　　　　(
　　　　@欄位1 資料型態,
　　　　@欄位2 資料型態
　　　　)
AS
SELECT * FROM 資料表 WHERE 欄位1 = @欄位1,欄位2 = @欄位2(條件) 
GO
```
