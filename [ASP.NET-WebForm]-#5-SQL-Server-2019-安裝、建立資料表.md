本篇重點： 
* SQL Server 2019 安裝 
* 建立資料表 

# SQL Server 2019 安裝 

Visual Studio 搭配的資料庫通常會是 Microsoft SQL Server (簡稱 MSSQL / SQL Server)，因為他們都是 Microsoft 的產品，之間的整合度非常高。Microsoft 致力於提供一個完整的開發環境，Visual Studio 作為開發工具與 MSSQL Server 作為資料庫管理系統的結合，能夠提供開發者方便的一站式開發體驗。 

 
一般會根據需求和特定情況，選擇合適的資料庫管理系統。 以下簡單列出幾個常用的資料庫 ~~  <br/>
1. MySQL：MySQL 是一個開源的關聯式資料庫，被廣泛用於各種應用程式開發，特別是網路應用和網站。 
2. PostgreSQL：PostgreSQL 是一個開源的關聯式資料庫，具有許多進階功能，如多版本並發控制和地理資訊系統支援。 
3. Microsoft SQL Server：MSSQL 是一個由 Microsoft 提供的關聯式資料庫，廣泛用於 Windows 環境中的企業應用程式。 
4. Oracle Database：Oracle Database 是一個由 Oracle Corporation 開發的關聯式資料庫，是企業級應用程式的常用選擇。 
5. MongoDB：MongoDB 是一個開源的非關聯式資料庫，使用文件導向的資料模型，特別適合處理大量的非結構化數據。 
6. SQLite：SQLite 是一個輕量級的嵌入式關聯式資料庫，常用於移動應用程式和小型專案，它的資料庫以單一檔案形式存在。 

 
關於安裝 SQL Server 2019 的步驟， 可以參考以下的連結~~

參考影片：[(51) Windows Server 如何安裝 SQL Server 2019 免費開發版 - YouTube](https://www.youtube.com/watch?v=JRAFE6kUi_s) <br/>
參考文章：[Windows Server 如何安裝 SQL Server 2019 免費開發版 - iT 邦幫忙::一起幫忙解決難題，拯救 IT 人的一天 (ithome.com.tw)](https://ithelp.ithome.com.tw/articles/10282651#:~:text=%E5%AE%89%E8%A3%9D%20SQL%20Server%202019%201%20%E5%AE%89%E8%A3%9D%E9%A1%9E%E5%9E%8B%202%20%E6%96%B0%E5%A2%9E,4%20%E5%95%9F%E7%94%A8%20SQL%20Server%20Agent%20%E6%8E%92%E7%A8%8B%E6%9C%8D%E5%8B%99%205%20%E5%95%9F%E7%94%A8%E6%B7%B7%E5%90%88%E7%99%BB%E5%85%A5%E6%A8%A1%E5%BC%8F)

# 建立資料表
當安裝完 MSSQL 2019後，接下來要說明什麼是資料庫及資料表：

> 資料庫（DB）：資料庫是用來儲存和組織相關資料的容器。它可以包含多個資料表、視圖、索引、儲存程序等資料庫物件。<br/>
> 資料表（Table）：資料表是資料庫中用來儲存資料的一個基本結構，由列（Row）和欄（Column）組成。一個資料庫會有好幾張資料表，

