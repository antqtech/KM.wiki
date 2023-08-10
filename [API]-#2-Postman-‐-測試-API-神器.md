本篇重點：

* Postman 介紹

* 請求方法 - GET 和 POST 差異

* 取得回傳資料
# Postman 介紹
Postman 是一款用於測試和開發 API 的流行工具，它提供了直觀的用戶界面，讓開發者能夠輕鬆地創建、發送和測試 API 請求，並查看請求的回應。Postman 幫助開發人員在不同的開發階段中進行 API 的測試、調試和驗證，從而提高開發效率並確保 API 的正確運作。

以下是一些 Postman 的主要功能和特點：

1. 請求創建和測試: 使用 Postman，您可以輕鬆地創建各種類型的 API 請求，如 GET、POST、PUT、DELETE 等。您可以設定請求標頭、參數、主體和其他相關信息，然後立即發送請求以測試 API 的回應。

2. 腳本和自動化: Postman 允許您使用 JavaScript 編寫腳本，可以在請求之間共享數據、執行驗證、自動化工作流程等。這對於模擬複雜的使用情境或自動化測試非常有用。

3. 環境和變數: 您可以在 Postman 中創建環境，然後定義變數，這些變數可以在不同的請求之間共享，使得在不同的環境中進行測試更加便捷。
# 安裝
官方網站：[https://www.postman.com/downloads/](https://www.postman.com/downloads/)

![Download Postman](https://github.com/jackie12728/jackie12728.github.io/blob/main/Download%20Postman.png)
# 開始測試 API
* Create new collection，取名為 Test（可以自訂）

![Create new collection](https://github.com/jackie12728/jackie12728.github.io/blob/main/Create%20new%20collection.png)

* 點選想要測試的 API

![選取API](https://github.com/jackie12728/jackie12728.github.io/blob/main/%E9%81%B8%E5%8F%96API.png)

## 請求方法 - GET 和 POST 差異
![請求](https://github.com/jackie12728/jackie12728.github.io/blob/main/%E8%AB%8B%E6%B1%82.png)

由於上一篇有詳細介紹過，這裡說明常用的 GET 和 POST 的差異：

|  | 參數傳遞位置 | 參數量限制 | 安全性 |
| :---: | --- | --- | --- |
| **GET** | 參數會用字串附加在 URL 的末尾 | 參數較少，受限於 URL 長度 | 參數顯示在 URL 上，容易被竊取 |
| **POST** | 參數包含在請求內 | 參數較多，因為存放在請求中，不受 URL 長度限制 | 參數不會在 URL 上，較為安全 |
## 取得回傳資料
* 這裡選擇 POST，按下 Send 送出，並取得回傳的數據

![send](https://github.com/jackie12728/jackie12728.github.io/blob/main/send.png)

* Params 是要傳出去的參數

![params](https://github.com/jackie12728/jackie12728.github.io/blob/main/params.png)

* Body 是回應的資料

![body](https://github.com/jackie12728/jackie12728.github.io/blob/main/body.png)

* Status 狀態碼，表示 API 回應狀況，常見如下

1. 200 | 成功取得回應

2. 400 | 請求參數錯誤 (檢查輸入的參數，是否符合 API 規定）

3. 401 | 未認證 (未登入認證，但 API 有請求需要登入）

4. 404 | 請求的資源不存在 （新手常見是，URL 打錯）

5. 500 | 內部 Server 出錯 （可能是 Server 掛掉了）