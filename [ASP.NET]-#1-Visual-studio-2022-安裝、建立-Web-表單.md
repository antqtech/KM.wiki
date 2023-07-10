本篇重點： 
* ASP.NET Web Form 介紹 
* 安裝步驟教學 
* 建立 Web 表單 

# ASP.NET Web Form 介紹 
ASP.NET 是一個免費的開發工具，由微軟在 .NET Framework 框架中所提供。ASP.NET 的應用範圍非常廣泛，它可以用於開發各種不同類型的 Web 應用程式。

ASP.NET 並非一種程式語言，實際上是一個開發平台，但他能夠支持 c#、python、javascript、vb　等，大家可以選擇自己習慣的程式語言來開發。而 Web Form 是 ASP.NET Ｗeb 應用程式架構的一部分，提供數百個可拖拉的控制項、伺服器事件等來建置動態網站。在伺服器上編譯和執行後，由伺服器生成 Html 顯示為網頁，副檔名為 .aspx。

雖然微軟已經停止更新 WebForm 了，但還是有許多中小型企業在用 Web Form 建網站，過去十幾年累積下來的網站也需要進行維護，所以 WebForm 並不全然被淘汰掉，也因為他簡單學習，所以大家還是可以先從 WebForm 練練手！ 

本篇筆記會一步步教大家如何安裝 Visual Studio，並建置 Web 表單 ~~~

# 安裝步驟教學 

【步驟1】 

進到官網點選下載 Visual Studio 2022 Community (只有社群版是免費的！)。 

官方網站：https://visualstudio.microsoft.com/ 
![Untitled](https://github.com/antqtech/KM/assets/106640769/9de43593-7af3-4252-a477-1accf56724eb)

【步驟2】 

執行安裝程式並按照提示進行安裝。在這一步驟中勾選「ASP.NET 與網頁程式開發」與「.NET桌面開發」。因為在 2022 版本中沒有 Web 應用程式，所以要在左邊的欄位中，選擇「.NET Framework專案與項目範本」、「其他專案範本」，保留舊版的框架。接著點右下角的安裝。 

![Untitled (4)](https://github.com/antqtech/KM/assets/106640769/325db675-89af-4fb0-940b-0de31f96141b)

# 建立 Web 表單 

【步驟1】 

建立新的專案 -- > ASP.NET Web 應用程式 (.NET Framework) --> 命名 (WEB_Test) --> 空白。 

![Untitled (6)](https://github.com/antqtech/KM/assets/106640769/9369674d-f755-4735-98b4-b62d1cc7c81a)
![Untitled (5)](https://github.com/antqtech/KM/assets/106640769/2d8d5cff-0944-4b53-996c-362e164c2d20)
![Untitled (7)](https://github.com/antqtech/KM/assets/106640769/701a07eb-f161-4589-b7db-59e0eb529e4d)

【步驟2】 

在方案總管(WEB_Test)按滑鼠右鍵-->加入-->新增項目-->Web表單-->命名 (Test1.aspx)。 

![Untitled (9)](https://github.com/antqtech/KM/assets/106640769/f33dc0e0-37fb-4196-ae8f-0ed3c9ca5faf)
![Untitled (10)](https://github.com/antqtech/KM/assets/106640769/4f5312f8-e374-4796-a4fb-7a3ecb9ab56e)
![Untitled (11)](https://github.com/antqtech/KM/assets/106640769/e4db0fbb-d593-4a50-b45e-0000f46342d5)

【小提醒】

盡量不要以中文命名，以免有些伺服器無法辨識而讀不到網頁。
在命名時建議以英文、數字、及限定的符號 ( _ 底線)組成。

都執行完成後，就代表建好 Web 表單了~~