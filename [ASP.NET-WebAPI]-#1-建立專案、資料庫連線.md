本篇重點
* 建立專案
* 資料庫連線

# 建立專案
STEP1：建立API專案 <br/>
![螢幕擷取畫面 2023-08-14 160746](https://github.com/antqtech/KM/assets/106640769/a1ff4a03-778a-4fec-8b22-ee8e020de1e1) <br/>

新增控制器：Controller按右鍵-->加入-->控制器-->TestController.cs. <br/>

![螢幕擷取畫面 2023-08-14 162636](https://github.com/antqtech/KM/assets/106640769/232ba590-74dd-4b58-b31e-8ca05b3ac6e5) <br/>

![螢幕擷取畫面 2023-08-14 162648](https://github.com/antqtech/KM/assets/106640769/f4ae90c4-64be-4722-91bd-ade2eb502b37) <br/>

![螢幕擷取畫面 2023-08-17 102334](https://github.com/antqtech/KM/assets/106640769/720720ad-2f50-487b-8ad9-54526d3378ed)<br/>
名稱要以controller.cs結尾。 <br/>

STEP2：安裝 Nuget 套件。 <br/>
```
Microsoft.EntityFrameworkCore
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.Tools
```
![螢幕擷取畫面 2023-08-17 103257](https://github.com/antqtech/KM/assets/106640769/4b00f424-52ef-45b8-ae12-cc6c7214fe00) <br/>
![螢幕擷取畫面 2023-08-17 103337](https://github.com/antqtech/KM/assets/106640769/5885f6cc-61c1-4da1-be09-f174e872897e) <br/>


# 資料庫連線

STEP1：專案右鍵-->加入-->新增資料夾-->命名：Models。 <br/>
![螢幕擷取畫面 2023-08-14 163156](https://github.com/antqtech/KM/assets/106640769/27cd9ff3-bb1c-46c3-94bf-e137fd1c25a2) <br/>

STEP2：加入ResData.cs、ClassBaseDB.cs、DBData.cs，並修改裡面的名稱。連結：[ASP.NET/API相關程式碼](https://github.com/antqtech/KM/tree/main/ASP.NET/API%E7%9B%B8%E9%97%9C%E7%A8%8B%E5%BC%8F%E7%A2%BC) <br/>
Models 右鍵 --> 加入 -->現有項目。 <br/>


![螢幕擷取畫面 2023-08-17 105733](https://github.com/antqtech/KM/assets/106640769/7fc1aa17-8031-4cdb-88f1-417585fecb04) <br/>

![螢幕擷取畫面 2023-08-17 105741](https://github.com/antqtech/KM/assets/106640769/9dd38e50-d727-424d-b738-07d18065ea61) <br/>

> ResData.cs 用來定義回傳給前端的值; ClassBaseDB.cs、DBData.cs 則是用來定義從資料庫撈出來的資料型態。 <br/>

STEP3：在Program.cs檔案中新增一行程式碼。 <br/>
```
builder.Services.AddDbContext<TestDbConext>(cnn => cnn.UseSqlServer(builder.Configuration.GetConnectionString("sqlconnect")));
```

![螢幕擷取畫面 2023-08-17 111900](https://github.com/antqtech/KM/assets/106640769/cff522ee-049f-45fb-8523-417abc3da885)

STEP4：在 asppsettings.json 中新增連線字串，修改資料庫帳號密碼。 <br/>
```
 "ConnectionStrings": {
    "sqlconnect": "Server=localhost;Database=Woodball;uid=xxxxxx;pwd=xxxxxx;Trusted_Connection=True;TrustServerCertificate=true;MultipleActiveResultSets=true;"
  },
```

![螢幕擷取畫面 2023-08-17 112215](https://github.com/antqtech/KM/assets/106640769/a73a8da5-e78b-4af6-9695-5aed40e02bfa)

STEP5：在方案底下加入資料庫專案。方案(右鍵)-->加入-->新增專案。 <br/>

![螢幕擷取畫面 2023-08-18 101847](https://github.com/antqtech/KM/assets/106640769/5897631a-9b98-4188-b11c-d3bac0bf5d08)

其餘設定屬性的步驟請參考：[[ASP.NET] #3 建立資料庫專案](https://github.com/antqtech/KM/wiki/%5BASP.NET%5D-%233-%E5%BB%BA%E7%AB%8B%E8%B3%87%E6%96%99%E5%BA%AB%E5%B0%88%E6%A1%88%E2%80%8B)