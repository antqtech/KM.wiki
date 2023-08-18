本篇重點
* 環境布局
* 建立Function
* 小範例

# 環境布局

STEP1：在controller頁面中，加上路徑宣告，代表這支API的網址路徑。 <br/>
```
 [Route("api/Test")]
 [ApiController]
```

同時導入模型：
```
using API_Test.Models;
using Execute_storedProcedure_DotnetCore.Models;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.OpenApi.Expressions;
using System.Collections.Generic;
using Microsoft.EntityFrameworkCore;
using Microsoft.Data.SqlClient;
```
![螢幕擷取畫面 2023-08-17 154849](https://github.com/antqtech/KM/assets/106640769/4360ad9b-82db-44e7-9c14-5280fc28bf7f)


STEP2：加入以下程式碼。　<br//>
```
// ClassBaseDB
private readonly TestDbConext _dbcontext;
public TestController(TestDbConext dbConext)
 {
   _dbcontext = dbConext;
 }
```
![螢幕擷取畫面 2023-08-17 154944](https://github.com/antqtech/KM/assets/106640769/222e521f-201d-42cf-834a-af9cec632652)


# 建立Function
以下是範例架構，我們會在Fuction最前方加上錯誤控制。<br/>
'SelTest'是該支API路徑的宣告，到時候的網址會呈現 api/Test/SelTest。<br/>
```
[HttpPost("SelTest")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public ActionResult SelTest()
{
  //事件程式碼
return Ok();
}
```
![螢幕擷取畫面 2023-08-17 155009](https://github.com/antqtech/KM/assets/106640769/8c6586b5-953e-489b-b7b0-230e197fd378)

# 範例演示
現在直接透過小範例跟大家介紹。

首先在MSSQL中建立一張球場資料表，欄位有：FID(編號)、FName(名稱)、FIntroduce(介紹)、Fairways(道數)、FType(類型)、TID(球隊編號)。 <br/>

![螢幕擷取畫面 2023-08-18 100900](https://github.com/antqtech/KM/assets/106640769/b5e13cd4-4545-437a-8549-fabd26358499)

接著將預存程序加入
