本篇重點：
* FileUpload​
* Excel

# FileUpload​
在 ASP.NET 中，我們可以透過 FileUpload 控制項來上傳檔案，並且顯示在 GridView 的欄位中。<br/><br/>

STEP 1：在畫面中插入一個Fileupload 和 Button 控制項。<br/>

![螢幕擷取畫面 2023-07-13 154249](https://github.com/antqtech/KM/assets/106640769/443eb6ae-9097-4ad6-beaf-a51fc9f14da1)
```
<div>
     <asp:FileUpload ID="FUPD" runat="server" /> <asp:Button ID="UploadBTN" runat="server" Text="Button" />
</div>
```
STEP 2：前置作業布局。<br/>
WEB 專案 (右鍵) --> 加入 --> 新資料夾 (File)。<br/>
![螢幕擷取畫面 2023-07-13 155010](https://github.com/antqtech/KM/assets/106640769/1fe75da9-f03d-48b1-8829-a911a33091d4)

在 Web.config 設定上傳檔案的



