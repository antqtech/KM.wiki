本篇重點： 
* 控制項命名規則 
* 常用控制項介紹(上)：Label、TextBox、Button
* 小練習~~~

# 控制項命名規則

在 ASP.NET Web Forms 中，有許多控制項可以用來建立互動式的網頁表單，以下先列出幾個常用的： 

1. TextBox（文字方塊）：接收使用者的文字輸入。
2. Button（按鈕）：觸發後端程式碼的事件處理。
3. Label（標籤）：在網頁上顯示文字或資訊。
4. DropDownList（下拉式清單）：提供好幾個選項給使用者選擇。 
5. RadioButton（單選按鈕）：提供多選中的單一選擇。 
6. CheckBox（核取方塊）：提供多選中的多個選擇。 
7. GridView（資料表格）：顯示資料的表格。 
8. FileUpload（檔案上傳）：可以上傳檔案至伺服器。 
9. Calendar（行事曆）：選擇日期或顯示日期資訊。 

一般我們在命名時，會根據控制項的用途，搭配它的縮寫、數字組合起來。例如： 

TextBox--> TBX， 輸入姓名的 Textbox --> NameTBX <br/>
Button --> BTN，確認的 Button --> YesBTN <br/>
Label --> LB，顯示年齡的Label --> AgeLB

如果有兩個以上那就 NameTBX1、NameTBX2，以此類推 ~~~~~

# 常用控制項介紹(上) 

### Label

打開前端頁面，點擊上方的「檢視」--> 「工具箱」、「屬性視窗」，可以自行擺放進任一位置，有這兩個東西我們才可以使用控制項。 

![螢幕擷取畫面 (21)](https://github.com/antqtech/KM/assets/106640769/b6881b65-dbc8-46d5-a5fc-6aa59956a3a2)

接著在工具箱中點開「標準」--> 找到「Label」--> 滑鼠左鍵將它拖拉到右邊的頁面裡面 。

![螢幕擷取畫面 (20)](https://github.com/antqtech/KM/assets/106640769/21694dd1-74ad-450c-8dee-90345acd6b77)

* 前端寫法：<br/>
```
<asp:Label ID="TestLB" runat="server" Text="Label"></asp:Label>   
```
ID 就是這個控制項的名稱， runat="server" 表示它能夠在伺服器上處理。<br/>
可以透過屬性視窗去修改控制項的外觀 (Font-size、style …...)、行為 (Enable、Visible …...)等。

* 後端寫法：<br/>
```
Dim str As String = "Hello World！" 
TestLB.Text = str   'Label 名稱.text= 要輸出的內容 
```

***

### TextBox
* 前端寫法：<br/>
```
<asp:TextBox ID="TestTBX" runat="server"></asp:TextBox>  
```

* 後端寫法：<br/>
```
Dim str As String = "Hello World！" 
TestTBX.Text = str   'TextBox 名稱.text= 要輸出的內容 
```
一般而言，TextBox 通常用來接收使用者輸入的內容，這時候就不會事先帶入值給它。

***

### Button
* 前端寫法：<br/>
```
<asp:Button ID="TestBTN" runat="server" Text="Button" />
```

* 後端寫法：使用 OnClick 事件來處理按鈕的點擊事件。<br/>
```
Protected Sub TestBTNSubmit_Click(sender As Object, e As EventArgs) Handles TestBTN.Click
    ' 在這裡處理按鈕的點擊事件
End Sub
```

# 小練習

