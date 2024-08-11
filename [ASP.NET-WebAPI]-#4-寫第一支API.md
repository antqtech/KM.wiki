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

> 如果有參數傳進來，就會放在SelTest()括號中。

# 範例演示
現在直接透過小範例跟大家介紹。這是一支查詢球場資料的API。 <br/>

STEP1：首先在MSSQL中建立一張球場資料表，欄位有：FID(編號)、FName(名稱)、FIntroduce(介紹)、Fairways(道數)、FType(類型)、TID(球隊編號)。 <br/>

![螢幕擷取畫面 2023-08-18 100900](https://github.com/antqtech/KM/assets/106640769/b5e13cd4-4545-437a-8549-fabd26358499)

STEP2：接著將預存程序加入到資料庫專案中。 <br/>

加入的方式請參考這篇文章：
[[ASP.NET] #4 SQL預存程序連線方法](https://github.com/antqtech/KM/wiki/%5BASP.NET%5D-%234-SQL%E9%A0%90%E5%AD%98%E7%A8%8B%E5%BA%8F%E9%80%A3%E7%B7%9A%E6%96%B9%E6%B3%95)

![螢幕擷取畫面 2023-08-18 105132](https://github.com/antqtech/KM/assets/106640769/4f275991-70c6-4194-900b-6a5398efd11b)

將指令改寫為以下範例，並將檔名改成 usp_Sel_SField.sql。 <br/>

```
CREATE Procedure usp_Sel_SField

AS
SELECT FName, FID, FType FROM Field
GO
```
> 從 Field 中查出 FName, FID, FType。

![螢幕擷取畫面 2023-08-18 113626](https://github.com/antqtech/KM/assets/106640769/cbf7962e-7ec6-4dd7-881e-cac41e350c12)

STEP3：完成後到 DBData.cs、ClassBaseDB.cs 中去定義資料型態。 <br/>

ClassBaseDB.cs ：
```
public virtual DbSet<Field> Field { get; set; }
```
宣告一個清單<Field>，把從資料庫撈出來的資料丟進清單中。
 
![螢幕擷取畫面 2023-08-18 114629](https://github.com/antqtech/KM/assets/106640769/e8b7a534-57a3-4bb6-849b-2a2d8c16e837)　<br/>

DBData.cs：
```
public class Field
 {
   [Key]
   public string FID { get; set; }
   public string FName { get; set; }
   public int FType { get; set; }
  }
```
在清單<Field>裡面，再去宣告撈出來的資料型態。從資料庫查出了幾個欄位，就要定義幾個參數。

![螢幕擷取畫面 2023-08-18 114146](https://github.com/antqtech/KM/assets/106640769/d63f4cf8-5b51-4a15-9e98-2dc9e60dbb72)　<br/>

> 紅色方框中的名稱是相互對應的。

STEP4：在 ResData.cs 定義回傳給前端的值。 <br/>
```
 public class ResData  //回傳一般訊息
 {
     public string State { get; set; }
     public string Msg { get; set; }
 }

 public class Res_Field  //回傳球場資訊
 {
     public string State { get; set; }
     public List<Field> Data { get; set; }
 }
```
> ResData：包含兩個回傳值 State (Ok/Err)、Msg (訊息)。<br/>
Res_Field：包含兩個回傳值 State (Ok/Err)、Data (球場的資訊)。 <br/>
要注意 Data 的型態是清單，可以將從資料庫撈出來的資料丟進清單中回傳給前端。


![螢幕擷取畫面 2023-08-18 135354](https://github.com/antqtech/KM/assets/106640769/be39272c-9af3-479f-9e2c-b5d195c360e3)

STEP5：撰寫後端程式。 <br/>
```
//執行預存程序，並將資料丟進<Field>中
List<Field> FieldData = _dbcontext.Field.FromSqlRaw("EXEC usp_Sel_SField").ToList();

//若有查出資料，執行以下程式
if (FieldData.Count != 0) 
{
   //宣告回傳欄位的清單
   List<Res_Field> Res; 
   Res = new List<Res_Field>{
   new Res_Field {State="OK",Data=FieldData}
   };
   return Ok(Res);
}
else //若沒有查出資料，執行以下程式
{
   //宣告回傳欄位的清單
   List<ResData> Res; 
   Res = new List<ResData>{
   new ResData {State="Err",Msg="查無球場資料！"}
   };
   return NotFound(Res);
};
```
![螢幕擷取畫面 2023-08-18 143823](https://github.com/antqtech/KM/assets/106640769/ae08fc3d-bb05-4125-8f18-15f7544516c7)

STEP6：最後一步就是按執行。
按完後會出現底下的畫面，讓開發人員能夠做測試，而實際上的API是沒有介面的。 <br/>

![螢幕擷取畫面 2023-08-18 144301](https://github.com/antqtech/KM/assets/106640769/cd2d981b-7231-4676-a853-67f3bfb50ba5)

點開「Try it out」。<br/>

![螢幕擷取畫面 2023-08-18 144310](https://github.com/antqtech/KM/assets/106640769/76811c01-7269-4d87-a75a-a93ca978c4a2)

點開「Excute」。<br/>
> 這支API沒有傳任何參數進去，所以顯示'No parameters'。如果碰到需要傳參數的話，在'Parameters'底下會有欄位可以輸入。

***

成功執行後回傳的值會長這樣：<br/>

![螢幕擷取畫面 2023-08-18 144810](https://github.com/antqtech/KM/assets/106640769/7bd448b2-8593-4431-8f0a-1200fdf0ec34)
