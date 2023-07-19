# ASP.NET中的樣式設計

文前閱讀[Asp.net中的 HTML 樣式](https://github.com/antqtech/KM/wiki/%5BASP.NET%5D-%232-Asp.net%E4%B8%AD%E7%9A%84-HTML-%E6%A8%A3%E5%BC%8F/_edit)

接下來我們要新增一份MASTER檔案，可以把他想成是公用組件，可以在ASPX檔案中引入，避免同樣的原件重複撰寫的問題。

![image](https://github.com/antqtech/KM/assets/89733416/9abc6bac-21cc-4e9f-86bd-3d8af1287166)

新增MASTER文件(也就是我們之後規劃要共用的部分)

![image](https://github.com/antqtech/KM/assets/89733416/78bc2002-2cbe-4a03-a17b-572d8d529761)

將名稱命名為Site.master，並在這邊的ID修正為你的檔案名稱，並加入html跟css樣式

<asp:ContentPlaceHolder ID="Site1" runat="server"></asp:ContentPlaceHolder>

![image](https://github.com/antqtech/KM/assets/89733416/e8725cfd-3c84-43d8-a7bb-ef3f3fe34669)

檔案be like

![image](https://github.com/antqtech/KM/assets/89733416/e8725cfd-3c84-43d8-a7bb-ef3f3fe34669)
![image](https://github.com/antqtech/KM/assets/89733416/84f6757a-fd55-4a3d-96a5-96f4f7f01303)


--------------------------------------------------------------------

接下來我們就要在其他aspx檔案中引入這隻檔案

![image](https://github.com/antqtech/KM/assets/89733416/7add4a65-e736-4f88-9bdc-b758c472eb16)

主要就是在第一欄的位置中加入MasterPageFile="~/Site1.Master"(要確定檔案路徑正確)，並在Content中加入ContentPlaceHolderID

<%@ Page Language="vb" AutoEventWireup="false" MasterPageFile="~/Site1.Master" CodeBehind="test.aspx.vb" Inherits="WebApplication1.test" %>

<asp:Content ID="Content1" ContentPlaceHolderID="Site1" runat="server">

這樣這邊就成功引入了

接著我們試著跑看看畫面能不能正常運作。

![image](https://github.com/antqtech/KM/assets/89733416/e018e4de-2b79-4ca2-aab5-cf9b811c21ff)


![image](https://github.com/antqtech/KM/assets/89733416/212e7db8-a6b9-44b2-9d55-14a3767ba8e1)


程式碼範例

連結：https://github.com/antqtech/KM/tree/main/ASP.NET/%E7%AF%84%E4%BE%8B%E7%A8%8B%E5%BC%8F%E7%A2%BC