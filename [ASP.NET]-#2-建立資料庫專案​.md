本篇重點：
* 建立資料庫專案 & 連線
* 網頁應用程式布局
* 四種預存程序

# 建立資料庫專案 & 連線
STEP 1：方案 (右鍵) --> 加入 --> 新增專案 --> SQL Server 資料庫專案 --> 名稱：DB_xxx。<br/><br/>
![螢幕擷取畫面 2023-07-11 141600](https://github.com/antqtech/KM/assets/106640769/402f04d8-1985-4a22-880a-6bb4e17594f2)
![螢幕擷取畫面 2023-07-11 141618](https://github.com/antqtech/KM/assets/106640769/a423028a-aedc-4664-8eed-60b33aaac886)
![螢幕擷取畫面 2023-07-11 141640](https://github.com/antqtech/KM/assets/106640769/8ee07318-9aa3-4c4c-aa3c-bfa72b622515)<br/><br/>

STEP 2：DB_xxx (右鍵) --> 屬性 --> 目標平台：SQL Server 2019 (選擇安裝的版本) --> 資料庫設定 --> Chinese_Taiwan_Stroke_CI_AS。<br/><br/>
![螢幕擷取畫面 2023-07-11 141915](https://github.com/antqtech/KM/assets/106640769/22571de9-1368-423e-9af9-7a0025f13e92)
![螢幕擷取畫面 2023-07-11 141932](https://github.com/antqtech/KM/assets/106640769/0caae7f0-5895-4f44-ab7f-9ba73fb9bc3a)
![螢幕擷取畫面 2023-07-11 142324](https://github.com/antqtech/KM/assets/106640769/7283d372-b023-4739-bffa-20d55bcbcd97)<br/><br/>

STEP 3：SQLCLR --> 目標 Framwork (選擇與 WEB 專案相同的版本) --> 語言：Visual Basic。<br/><br/>
![螢幕擷取畫面 2023-07-11 143918](https://github.com/antqtech/KM/assets/106640769/bb5af2cd-d754-4b82-ae10-81cb015ea6e5)<br/><br/>

STEP 4：偵錯 --> 編輯 --> 瀏覽 --> 輸入伺服器名稱 --> 輸入使用者名稱、密碼 --> 選擇資料庫 --> 測試連接。<br/><br/>

![螢幕擷取畫面 2023-07-11 144136](https://github.com/antqtech/KM/assets/106640769/24a6c86e-4111-4a0e-925c-e5c18fcbd39d)
![螢幕擷取畫面 2023-07-11 144643](https://github.com/antqtech/KM/assets/106640769/04562ba5-2e55-44d7-b8f4-70378c31db16)
![螢幕擷取畫面 2023-07-11 144558](https://github.com/antqtech/KM/assets/106640769/854937d5-9aee-4d73-9b04-a51dca9115cd)<br/>
可以中斷資料庫連線，查看伺服器名稱。<br/><br/>
![螢幕擷取畫面 2023-07-11 144739](https://github.com/antqtech/KM/assets/106640769/de203364-27e9-4525-9cbf-650d12b80ff1)<br/>
若連接成功，會彈出成功的視窗。<br/>

# 網頁應用程式布局

STEP 1：將 ClassDB.vb、ClassBaseDB.vb 兩個檔案直接加進 WEB 資料夾。<br/><br/>
![螢幕擷取畫面 2023-07-11 152304](https://github.com/antqtech/KM/assets/106640769/24625bec-9b16-4a70-a5eb-ae3bdb5a1dd6)

STEP 2：WEB 專案 (右鍵) --> 加入 --> 現有項目 --> 點擊加入剛剛的兩個檔案。<br/><br/>
![螢幕擷取畫面 2023-07-11 152400](https://github.com/antqtech/KM/assets/106640769/28786706-db04-4d65-8875-bf27a9d3b55c)
![螢幕擷取畫面 2023-07-11 152415](https://github.com/antqtech/KM/assets/106640769/7a2c2b60-f608-4edf-a798-bcc98cb95920)

STEP 3：修改編輯紀錄<br/><br/>
打開 ClassBaseDB／ClassDB--> 修改專案名稱、姓名、版本、日期 。<br/><br/>
![螢幕擷取畫面 2023-07-11 153305](https://github.com/antqtech/KM/assets/106640769/bd665cc7-c824-47cf-883b-66beb2e26d4e)

STEP 4：設定資料庫連線字串<br/><br/>
打開 Web.config --> 在 `<configuration>` 下一行貼上程式碼 --> 修改資料 (name=DB_xxx、Server=伺服器名稱、Database=資料庫名稱、uid=使用者、pwd=使用者密碼)。
```
 <connectionStrings>
 <add name="DB_Test" connectionString="Server=xxx;Database=xxx;uid=xxx;pwd=xxx;" providerName="System.Data.SqlClient"/>
 </connectionStrings>
```
![螢幕擷取畫面 2023-07-11 155620](https://github.com/antqtech/KM/assets/106640769/568250a6-e411-4b0d-abb5-45f51d0f5d68)

![螢幕擷取畫面 2023-07-11 161442](https://github.com/antqtech/KM/assets/106640769/1582f398-b4c0-4fb4-87fd-3535918c7469)

STEP 5：ClassDB 的 `Me.initDB("DB_xxx")` 設定成跟 Web.config 中的 name 相同。

![螢幕擷取畫面 2023-07-11 163821](https://github.com/antqtech/KM/assets/106640769/ecb7c85c-563c-48ba-a47d-62c9b8118021)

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
