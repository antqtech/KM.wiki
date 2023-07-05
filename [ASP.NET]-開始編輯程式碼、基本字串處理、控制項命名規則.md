本篇重點： 
* .aspx / .aspx.vb 介紹 
* 字串處理 
* 控制項命名規則

# .aspx / .aspx.vb 介紹

建立好 Web Form 後，如果是選擇 vb 語法裡面會包含.aspx 檔以及 .aspx.vb 檔。 


> .aspx：可以解釋成網頁的前台，透過 HTML 和可拉式控制項來布局和調整網頁外觀。 .aspx 檔案中所有控制項都可以在對應的 .aspx.vb 中使用。 

> .aspx.vb：網頁的後台，與對應的.aspx 關聯的程式碼檔案，負責處理伺服器端的事件和邏輯。此檔案中程式碼可以與 .aspx 檔案中的控制項互動，實現動態網頁的功能。 



總結來說，.aspx 檔案用於定義網頁外觀，而.aspx.vb 檔案則是處理背後的事件和邏輯。這兩個檔案一起工作，使 ASP.NET Web 應用程式能夠具備動態和互動的功能。 

--

接著帶大家認識一下 .aspx 及 .aspx.vb 編輯的地方~~~~~ 

在頁面中直接點表單 (Test1.aspx)，把程式碼改成這串：
`<div> hello world! </div>`
 接著點中間上方綠色箭頭的編譯按鈕，就可以看見剛剛打的字出現在網頁上 

![螢幕擷取畫面 (16)](https://github.com/antqtech/KM/assets/106640769/325c8624-6ecd-4697-8b98-da9caff857db)

這就是透過.aspx 檔案輸出內容的方式。一般會在這裡拉完控制項之後，進到.aspx.vb頁面去寫程式碼。 

接下來在 Test1.aspx 點滑鼠右鍵打開檢視程式碼，就會看到後端的編輯頁面了。 

![螢幕擷取畫面 (18)](https://github.com/antqtech/KM/assets/106640769/a99b8e4d-5cd6-40a5-8d12-a176072e18f3)

 
# 字串處理 

以下會用 vb 語法來說明幾種基本的字串處理： 

1.字串宣告：可以使用 Dim 來宣告字串變數

`Dim str As String = "Hello World" `