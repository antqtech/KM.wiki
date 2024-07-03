# Swagger 教學

## Program.cs

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    // Authorization
    options.AddSecurityDefinition("SeeGo",
    new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.ApiKey,
        Scheme = "SeeGo",
        BearerFormat = "JWT",
        In = ParameterLocation.Header,
        Description = "JWT Authorization"
    });

    options.AddSecurityRequirement(
        new OpenApiSecurityRequirement
        {
            {
                new OpenApiSecurityScheme
                {
                    Reference = new OpenApiReference
                    {
                    Type = ReferenceType.SecurityScheme,
                    Id = "SeeGo"
                    }
                },
                new string[] {}
            }
        });

    // 版本資訊
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Version = "v1",
        Title = "SeeGo API",
        Description = "An ASP.NET Core Web API for SeeGo",

    });

    // using System.Reflection;
    var xmlFilename = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    options.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, xmlFilename));
});
```

找到builder.Services.AddEndpointsApiExplorer();

然後加上上面的程式碼

`builder.Services.AddSwaggerGe`裡面一定要加上

```csharp
var xmlFilename = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
options.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, xmlFilename));
```

然後在下面一堆app.的地方要加上

```csharp
            // Configure the HTTP request pipeline.
            //if (app.Environment.IsDevelopment())
            //{
            //    app.UseSwagger();
            //    app.UseSwaggerUI();
            //}

            app.UseSwagger();
            app.UseSwaggerUI();
```

註解的部分是在開發環境的時候用的

## 專案檔

在專案檔點右鍵編輯專案檔

```csharp
<PropertyGroup>
  <TargetFramework>net6.0</TargetFramework>
  <Nullable>enable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <NoWarn>$(NoWarn);1591</NoWarn>
</PropertyGroup>
```

在裡面加上

```csharp
<GenerateDocumentationFile>true</GenerateDocumentationFile>
<NoWarn>$(NoWarn);1591</NoWarn>
```

## XML

在專案底下新增Docs資料夾
在資料夾裡創一個類似XXXAPIDocs.xml的檔案

裡面放以下這樣的結構

```xml
<doc>
    <members>
        <member name="Login">

        </member>

        <member name="Auth">

        </member>
    </members>
</doc>
```

接著就可以開始編寫
比如這樣

```xml
<member name="Login">
    <summary>
        會員登入的API
    </summary>
    <param name="ReqLogin">
        包含會員帳號(電子信箱)和密碼的登入請求，格式如下：
        <para>
            <c>mid   [string]</c> - 會員帳號(電子信箱)
        </para>
        <para>
            <c>mPwd  [string]</c> - 會員的密碼
        </para>
        <remarks>
            <para>Sample Request:</para>
            <para>POST /Account/Login</para>
            <para>{</para>
            <para>    "mid": "test@gmail.com",</para>
            <para>    "mPwd": "test123"</para>
            <para>}</para>
        </remarks>
    </param>
    <returns>返回包含身份驗證信息的登入回應。</returns>
    <response code="200">
        回傳:
        <para>
            <c>state  [string]</c> - 狀態
        </para>
        <para>
            <c>msg    [string]</c> - JWT
        </para>
        <para>
            <c>mid    [string]</c> - 會員的帳號(電子信箱)
        </para>
        <para>
            <c>mName  [string]</c> - 會員的名稱
        </para>
        <para>
            <c>photo  [string]</c> - 照片
        </para>
        <para>
            <c>pAuth  [int]</c> - 會員的權限代碼
        </para>
        <remarks>
            <para>Sample Status200 Responses:</para>
            <para>{</para>
            <para>    "state": "OK",</para>
            <para>    "msg": "eyJhbGciOiJodHRwOi8vd3d3LnczLm9yZy8yMDAxLzA0L3htbGRzaWctbW9yZSNobWFjLXNoYTUxMiIsInR5cCI6IkpXVCJ9.eyJVc2VySWQiOiJ0ZXN0QGdtYWlsLmNvbSIsIlVzZXJOYW1lIjoiVGVzdCIsIlBBdXRoIjoiMSIsImV4cCI6MTcxOTk5NzY3Nn0._kSKcbce5_axL2t6N5DoK5eNvKfS_t4-C4OGO0kiFH1rIvZ1haHMxAeT8v8qZ6Ys2y3idzQhBdz-sO7177bDhA",</para>
            <para>    "mid": "test@gmail.com",</para>
            <para>    "mName": "Test",</para>
            <para>    "photo": null,</para>
            <para>    "pAuth": 1</para>
            <para>}</para>
        </remarks>
    </response>
    <response code="400">
        回傳:
        <para>
            <c>state  [string]</c> - 錯誤狀態碼
        </para>
        <para>
            <c>msg    [string]</c> - 與狀態碼對應之訊息
        </para>
        <remarks>
            <para>Sample Status400 Responses:</para>
            <para>{</para>
            <para>    "state": "Err1",</para>
            <para>    "msg": "請先註冊帳號！"</para>
            <para>}</para>
            <para>{</para>
            <para>    "state": "Err2",</para>
            <para>    "msg": "密碼輸入錯誤！"</para>
            <para>}</para>
        </remarks>
    </response>
</member>
```

## XXXController.cs

可以使用以下方式連結到XML文件

```csharp
        /// <include file='Docs/AccountAPIDocs.xml' path='doc/members/member[@name="Login"]/*'/>
        [HttpPost("Login")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
```

file裡面放XML檔案路徑

path則是依據XML檔案的結構，name的名稱是對應的。

`<member name="Login">`

`path='doc/members/member[@name="Login"]/*'`

## 參考

[[[開始使用 Swashbuckle 及 ASP.NET Core | Microsoft Learn](https://learn.microsoft.com/zh-tw/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-8.0&tabs=visual-studio)](https://learn.microsoft.com/zh-tw/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-8.0&tabs=visual-studio)](https://learn.microsoft.com/zh-tw/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-8.0&tabs=visual-studio)

[[[簡介 - Training | Microsoft Learn](https://learn.microsoft.com/zh-tw/training/modules/improve-api-developer-experience-with-swagger/1-introduction)](https://learn.microsoft.com/zh-tw/training/modules/improve-api-developer-experience-with-swagger/1-introduction)](https://learn.microsoft.com/zh-tw/training/modules/improve-api-developer-experience-with-swagger/1-introduction)

[[[XML 文件 - F# | Microsoft Learn](https://learn.microsoft.com/zh-tw/dotnet/fsharp/language-reference/xml-documentation)](https://learn.microsoft.com/zh-tw/dotnet/fsharp/language-reference/xml-documentation)](https://learn.microsoft.com/zh-tw/dotnet/fsharp/language-reference/xml-documentation)