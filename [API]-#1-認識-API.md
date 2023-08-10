本篇重點：

* API 的概念

* 認識 REST API

# 什麼是 API？
先看這部介紹的影片（看完後點上一頁回來）

[![IMAGE ALT TEXT](http://img.youtube.com/vi/zvKadd9Cflc/0.jpg)](https://www.youtube.com/embed/zvKadd9Cflc)

來源：[什麼是 API？](https://youtu.be/zvKadd9Cflc)

# API 的概念
API (Application Programming Interface) 是「應用程式介面」，定義多個軟體之間的互動及呼叫或請求。

簡單來說，API 就像傳遞要求的郵差，是串接兩端裝置或應用程式的橋樑。使用 API 能大幅減少開發成本，以AB兩端的資料拋接，一端提供資料輸入、另一端依據資料回傳結果，讓兩方技術人員「不必了解對方的技術與邏輯」，讓程式設計更便利。

![API](https://github.com/jackie12728/jackie12728.github.io/blob/main/API.png)
# 認識 REST API
Representational State Transfer (REST) 是一種用於設計網路應用程式之間通信的架構風格。它是一種基於簡單的網路協議，通常使用 HTTP 協議，在客戶端和伺服器之間進行數據傳輸。

REST API（RESTful API）是基於 REST 架構風格設計的應用程式介面。它允許不同應用程式之間的通信和數據交換，無論這些應用程式是在同一個伺服器上還是分佈在不同的伺服器上。REST API 的基本思想是將伺服器上的資源（例如數據庫中的記錄或檔案）映射到唯一的 URL，並使用不同的 HTTP 方法（GET、POST、PUT、DELETE等）對這些資源進行操作。

REST API 的關鍵特點包括：

1. 資源: 在 REST API 中，所有的數據和功能都被視為資源，每個資源都有一個唯一的 URL 來表示。

2. 無狀態性: 這意味著每個請求都應該包含所有必要的信息，伺服器不應該保留客戶端的狀態。這有助於簡化伺服器的設計。

3. 統一介面: REST API 使用統一的 HTTP 方法（GET、POST、PUT、DELETE 等）來執行操作，使通信過程更加直觀和一致。

4. 可緩存性: 伺服器可以指定哪些請求或回應可以被緩存，以提高效率和性能。

5. 客戶端-伺服器分離: 客戶端和伺服器可以獨立地發展和修改，只要遵循相同的介面協議。

6. 層次結構: REST API 可以使用層次結構來組織資源，使其更容易理解和導航。

REST API 通常返回數據格式，如 JSON 或 XML ，這些格式易於解析和處理。