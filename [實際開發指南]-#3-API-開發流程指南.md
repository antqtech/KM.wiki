# API 開發流程指南

過程中可以適時與夥伴討論、提問。

1. 從規劃完的 API 中，決定要先開發哪個 API，比如註冊 API

2. API 基本上有幾種：
   
   1. 把前端傳來的資料存進資料庫
   
   2. 把資料從資料庫撈出來傳給前端
   
   3. 上述兩個同時發生
   
   4. 某些額外的運算
   - 註冊 API 屬於把前端傳來的資料存進資料庫，如果要做到註冊後馬上幫會員登入，就可能同時要把資料從資料庫撈出來給前端

3. 確定 API 需要做到哪些事情，已註冊為例。
   
   1. 接收前端傳來的資料
   
   2. 將前端傳來的資料透過預存程序存到資料庫
   
   3. 把登入資訊傳給前端(可能不需要)

4. 編寫預存程序
   
   - 因為撰寫之前已經確認了資料表的設計，如果不知從何開始就從編寫預存程序開始，可參見下一篇文章 [預存程序編寫](https://github.com/antqtech/KM/wiki/%5B%E5%AF%A6%E9%9A%9B%E9%96%8B%E7%99%BC%E6%8C%87%E5%8D%97%5D-%234-%E9%A0%90%E5%AD%98%E7%A8%8B%E5%BA%8F%E7%B7%A8%E5%AF%AB%E6%8C%87%E5%8D%97)。
   
   ```sql
   -- =============================================
   -- Author: 王小明
   -- Create date: 2024/11/04
   -- Description: 會員註冊，新增一筆會員資料至會員資料表。
   -- =============================================
   CREATE PROCEDURE usp_Add_AMember1
       (
           @MemberName     NVARCHAR(40),
           @CompanyName    NVARCHAR(100),
           @CompanyEmail   VARCHAR(50),
           @CompanyAddress NVARCHAR(100),
           @CompanyISDCode VARCHAR(20),
           @CompanyPhone   VARCHAR(15),
           @MemberPassword VARCHAR(60)
       )
   AS
   BEGIN
       INSERT INTO Members (
           MemberName, CompanyName, CompanyEmail, CompanyAddress, CompanyISDCode, 
           CompanyPhone, MemberPassword
       )
       VALUES (
           @MemberName, @CompanyName, @CompanyEmail, @CompanyAddress, @CompanyISDCode, 
           @CompanyPhone, @MemberPassword
       );
   END
   GO
   /*
   GRANT EXEC ON usp_Add_AMember1 TO PUBLIC
   
   GO
   */
   ```

5. 定義Required Data
   
   1. Models中有一個ReqData.cs，用來定義從前端接收的資料的Model
   
   2. 編寫接收資料的model
   
   ```csharp
       public class ReqRegister // 前面通常是Req後面沒有規定
       {
           // 通常對應預存程序要傳入的參數
           // VARCHAR等等通常直接使用string
           public string MemberName { get; set; } 
           public string CompanyName { get; set; }
           public string CompanyEmail { get; set; }
           public string CompanyAddress { get; set; }
           public string CompanyISDCode { get; set; }
           public string CompanyPhone { get; set; }
           public string MemberPassword { get;set; }
       }
   ```

6. 定義Response Data
   
   1. Models中有一個ResData.cs，用來定義從後端傳送給前端的資料的Model
   
   2. 編寫回應資料的model
   
   ```csharp
   public class ResData // 前面通常是Res後面沒有規定
   {
       public string State { get; set; } // 通常會有State
       public string Msg { get; set; } // 通常會是某個物件，或某個List
   }
   ```

7. 定義DB Data
   
   1. Models中有一個DBData.cs，當你編寫的預存程序作用是撈取資料時，需要定義撈回來的資料的Model。
   
   2. 編寫DBData
      
      ```csharp
      [Keyless] // 當撈回的資料不包含鍵時使用
      public class Member1 // 命名目前沒有嚴格規定，習慣由1開始命名
      {
          [Key] // 當撈回的資料包含鍵時使用
          public string MemberID { get; set; }
          public string Name { get; set; }
          public string Password { get; set; }
          public int Gender { get; set; }
          public int AccountStatus { get; set; }
          [NotMapped] // 當想要定義不被映射的額外屬性時使用
          public string Photo { get; set; }
      }
      ```
      
      - **NotMapped**：簡單來說就是你撈回來的東西沒有Photo，你想自己定義時使用。
        
        ```csharp
        // 查詢使用者照片
        var folderPath = System.IO.Path.Combine(_env.ContentRootPath, "Photo/MemberPhoto");
        member1.Photo = UtilityFunction.GetPhotoPath(MID, folderPath);
        ```

8. 定義ClassBaseDB
   
   1. Models中有一個ClassBaseDB.cs，當你寫完DBData時，需要定義它。
   
   2. 編寫ClassBaseDB
      
      ```csharp
      public virtual DbSet<Member1> Member1 { get; set; }
      ```
   
   3. **多主鍵配置**：當你的資料表為複合主鍵時，為了避免EF Core將所有資料視為同筆資料，需要定義多主鍵配置。
      
      ```csharp
      // 多主鍵配置(防止EF Core將類似資料視為同筆資料)
      protected override void OnModelCreating(ModelBuilder modelBuilder)
      {
          modelBuilder.Entity<ActivityEquipmentSize1>()
              .HasKey(e => new { e.AEquipID, e.SizeID });
          modelBuilder.Entity<EquipmentSize1>()
              .HasKey(e => new { e.EquipID, e.SizeID });
          modelBuilder.Entity<PartnerSetting1>()
                          .HasKey(e => new { e.PID, e.PartnerID });
          modelBuilder.Entity<CartPartner1>()
                          .HasKey(e => new { e.CartID, e.CartPartnerID });
          // 其他配置
      }
      ```

9. 實際撰寫 API
   
   ```csharp
   // 下面這個用於指定此API的swagger文件位於哪個檔案，以及實際路徑。
   /// <include file='Docs/DashboardAPIDocs.xml' path='doc/members/member[@name="會員註冊"]/*'/>
   [HttpPost("Register")]              // Endpoint
   [Produces("application/json")]      // Json格式
   [ProducesResponseType(StatusCodes.Status200OK)]     // 回應type定義，200 OK 400 BadRequest
   // 函式名稱通常是 Endpoint 名稱
   public ActionResult Register([FromBody] ReqRegister ReqRegister) // Required Data
   {
       // 新增範例
       // 定義SqlParameter
       var AddMemberPara = new SqlParameter[]
       {
           new ("@MemberName", ReqRegister.MemberName),
           new ("@CompanyName", ReqRegister.CompanyName),
           new ("@CompanyEmail", ReqRegister.CompanyEmail),
           new ("@CompanyAddress", ReqRegister.CompanyAddress),
           new ("@CompanyISDCode", ReqRegister.CompanyISDCode),
           new ("@CompanyPhone", ReqRegister.CompanyPhone),
           new ("@MemberPassword", ReqRegister.MemberPassword),
       };
   
       // 執行Sql指令
       _dbcontext.Database.ExecuteSqlRaw(
           "EXEC usp_Add_AMember1 @MemberName, @CompanyName, @CompanyEmail, @CompanyAddress, @CompanyISDCode, @CompanyPhone, @MemberPassword",
           AddMemberPara
       );
   
       // 查詢範例
       var SelMemberPara = new SqlParameter[]
       {
           new SqlParameter("@MID", MID),            
       };
   
       // 只搜一個的範例
       Member1 member1 = _dbcontext.Member1.FromSqlRaw("EXEC usp_Sel_SMember1 @MID", SelMemberPara).ToList().Single();
   
       // 搜一個以上的範例
       List<Member1> Member1 = _dbcontext.Member1.FromSqlRaw("EXEC usp_Sel_SMember1 @MID", SelMemberPara).ToList();
   
       // 使用responset產生OK回應
       return _response.GenerateOkResponse("註冊成功！");
   
       // 或者自己定義 Response Data
       var ResData = new List<ResData>
       {
           new ResData {State=Constants.SuccessResponseCode, Msg="註冊成功！"}
       };
       return Ok(ResData);
   }
   ```
