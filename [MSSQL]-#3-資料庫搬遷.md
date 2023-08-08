* 卸載資料庫
* 附加資料庫
* 資料庫使用者對應指令

# 卸載資料庫
在搬遷資料庫之前，要先進行卸離的動作。

STEP1：選擇資料庫 --> 右鍵(工作) --> 卸離。<br/>
![螢幕擷取畫面 2023-08-04 170417](https://github.com/antqtech/KM/assets/106640769/c10da4b4-cb7a-4fe0-82e7-9f58a1bab631)<br/>
<br/>
STEP2：勾選「卸除連接」--> 確定。<br/>
![螢幕擷取畫面 2023-08-04 170429](https://github.com/antqtech/KM/assets/106640769/fcad7261-37f2-4164-aeb1-1bff6d4790f6)<br/>
<br/>
STEP3：在資料夾中找到資料庫檔案位置進行打包。<br/>
> 一般路徑會長這樣 :C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\DATA 
<br/>

# 附加資料庫
卸離完成且打包好資料庫之後，要再把它裝回去。

STEP1：資料庫按右鍵 --> 附加 -->加入。 <br/>
![螢幕擷取畫面 2023-08-04 170449](https://github.com/antqtech/KM/assets/106640769/197b3257-94f7-45fd-a59b-eb1e1d764aec)<br/>
<br/>
![螢幕擷取畫面 2023-08-04 170457](https://github.com/antqtech/KM/assets/106640769/06841a3c-874d-48c4-b56e-df363912f1bf)<br/>
<br/>
STEP2：依照路徑找到要加入的資料庫檔案 --> 確定。 <br/>

![螢幕擷取畫面 2023-08-04 170520](https://github.com/antqtech/KM/assets/106640769/a928c9c6-fd2e-4f99-bb81-e34a1cb346b2)

# 資料庫使用者對應指令
```
Use [資料庫名稱]
go
sp_change_users_login 'update_one', '使用者名稱', '使用者名稱'
```
![image](https://github.com/antqtech/KM/assets/106640769/5292c6b9-9c8c-41cf-aeef-5de55931738c)

> 補充：部署到伺服器連資料庫遇到問題的解決方案
https://www.itread01.com/article/1491793628.html