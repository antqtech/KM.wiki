當我們在Visual Studio 建出 一個ASP.NET Web Application 的時候， 會自動有Controllers 的 資料夾。 其餘其他的是我們自己做的資料夾。 
以下會解釋Controllers、Docs、EmailTemplate、Models、Services資料夾中的程式，分別如何運作

# 1. Controllers 資料夾
名字來源於 Control (控制)， Controllers (控制器) 是 Web API 的核心組件，負責處理 HTTP 請求並返回 HTTP 回應。每個控制器通常代表一組相關的 API 行為，例如處理與使用者相關的請求。一個Controllers 裡面會有很多個API。每個API對應一個 HTTP 動詞（如 GET、POST、PUT、DELETE）並處理具體的業務邏輯。控制器會根據路由和請求的內容，選擇對應的方法來處理請求，然後返回結果（通常為 JSON 格式）。

**常用命名**    
平常關於使用者賬號會做成一個Controllers, 名叫 AccountControllers. 
那其系統裡面的功能會在另外Controllers 檔案。 

**程式碼**
![controllers-part-1](https://github.com/user-attachments/assets/7ebc2178-b6b8-47ed-bbdc-3b47f905d362)
1. 使用多個外部套件和命名空間 
2. `namespace Stanec.Controllers` 用namespace 來組織程式碼    
`[Route("Account")]`這是一個屬性，意味著當客戶端發送請求到 http://<yourdomain>/Account 時，這個控制器會處理這些請求。
3. 通過建構函式(Constructor)將不同的服務(Service)和資源注入到 AccountController 中，以便控制器可以使用這些服務來處理帳戶相關的業務邏輯和操作
4. API 列表

了解更多Service 請參考 5. Services 資料夾

要寫出第一個API 請參考 [[ASP.NET WebAPI] #4 寫第一支API](https://github.com/antqtech/KM/wiki/%5BASP.NET-WebAPI%5D-%234-%E5%AF%AB%E7%AC%AC%E4%B8%80%E6%94%AFAPI)

<br/>

# 2. Docs 資料夾
這個資料夾通常用來存放專案的文件資料，如 API 的使用說明。\
目前會按照Controllers 有幾個， 那文件會有幾個。 每一隻API 會有各自的註解， 會有Request, Response 的 註解。 

![docs-part-1](https://github.com/user-attachments/assets/24765043-bc5e-454f-b054-b0eeb6b67c5a)

了解怎麼設定註解請參考 [[ASP.NET WebAPI] #5 Swagger UI如何在C#上使用](https://github.com/antqtech/KM/wiki/%5BASP.NET-WebAPI%5D-%235-Swagger-UI%E5%A6%82%E4%BD%95%E5%9C%A8C%23%E4%B8%8A%E4%BD%BF%E7%94%A8)

<br/>

# 3. EmailTemplate 資料夾
此資料夾通常存放郵件範本（如 HTML 或文本格式的郵件內容）。這些範本可以被應用程式用來動態生成郵件，例如註冊確認、密碼重設等。關於寄送Email 的程式不在這邊， 會在Service中被解釋。
![emailtemplate-part-1](https://github.com/user-attachments/assets/104164eb-682e-46f8-9a83-78f35631d607)
Code 會在寄送Email的時候被代替

<br/>

# 4. Models 資料夾
Models（模型）資料夾包含了應用程式使用的資料結構，這些結構通常反映了資料庫的結構或傳輸層的資料結構（DTO-Data Transfer Object）。
**常用檔案:** ClassBaseDB.cs、DBData.cs、ReqData.cs、ResData.cs

### A. ClassBaseDB.cs
宣告將從資料庫接收的資料
![model-part-1](https://github.com/user-attachments/assets/93f69aba-4b9f-4eb8-85a5-b38f03cd69f7)

Public virtual DbSet<User1> User { get; set; } 我们可以从数据库中获取 User1 数据。

<br/>

### B. DBData.cs
宣告新的資料格式， Request 與 Response 除外
![model-part-2](https://github.com/user-attachments/assets/1ace2b9f-68a5-47f4-b692-32eef8c5c8b9)


<br/>

### C. ReqData.cs
宣告Request(請求)的資料格式
![model-part-3](https://github.com/user-attachments/assets/89e66d76-3ec6-48a0-8a25-d8911fc141d8)

<br/>

### D. ResData.cs
宣告Response(回复)的資料格式
![model-part-4](https://github.com/user-attachments/assets/8d639cc2-d382-43bb-b936-ce6f91909634)

<br/>

# 5. Services 資料夾
Services 資料夾裡面主要有Interfaces 跟 Services. Services 主要提供一種抽象層，定義類別應該實現的行為，並提供靈活的、多態的設計，使代碼更加模塊化、可擴展和易於維護。
<br/>
 控制器通常會依賴服務來處理具體的業務邏輯，這種模式有助於將業務邏輯從控制器中分離出來，使控制器的程式碼更簡潔，易於測試。服務類別通常會被設計為依賴注入（Dependency Injection），以便在控制器或其他服務中輕鬆使用。

```
// ClassBaseDB
private readonly StanecDbContext _dbcontext;
private readonly IWebHostEnvironment _env;
private readonly IEncryption _aesCrypto;
private readonly IGmail _gmail;
private readonly IEmailTemplate _emailTemplate;
private readonly IJwtAuthUtil _jwtAuthUtil;
private readonly IJwtAuthFilter _jwtAuthFilter;

public AccountController(StanecDbContext dbcontext, IWebHostEnvironment env, IEncryption aesCrypto, IGmail gmail, IEmailTemplate emailTemplate, IJwtAuthFilter jwtAuthFilter, IJwtAuthUtil jwtAuthUtil)
{
    _dbcontext = dbcontext;
    _env = env;
    _aesCrypto = aesCrypto;
    _gmail = gmail;
    _emailTemplate = emailTemplate;
    _jwtAuthFilter = jwtAuthFilter;
    _jwtAuthUtil = jwtAuthUtil;
}
```
![services-part-1](https://github.com/user-attachments/assets/4cc3423b-fc53-49fc-8aa7-80d465dbc195)

這邊的程式是在做Dependency Injection, 把各個服務拿來Controllers 使用。 