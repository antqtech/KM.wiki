本篇重點：
* 常用控制項介紹(下)
* if 迴圈的用法

# 常用控制項介紹(下)

### CheckBox

* 前端寫法： 
```
<asp:CheckBox ID="OptionCBX1" runat="server" /> 
<asp:CheckBox ID="OptionCBX2" runat="server" /> 
```

* 後端寫法： 需搭配 if 迴圈 
```
If OptionCBX1.Checked Then 
    ' 選中了Option 1，會發生的結果寫在這裡
End If 

If OptionCBX2.Checked Then 
    ' 選中了Option 2，會發生的結果寫在這裡 
End If 
```
### RadioButton

* 前端寫法： 
```
<asp:RadioButton ID="YesRBTN" runat="server" /> 
<asp:RadioButton ID="NoRBTN " runat="server" /> 
```
 
* 後端寫法： 需搭配if迴圈 
```
If YesRBTN.Checked Then 
    ' 選中了Yes 
Elseif NoRBTN.Checked Then 
   ' 選中了No 
Else 
　 ' 兩個都沒有選 
End If
``` 
> 小叮嚀：CheckBox 是多選、RadioButton是單選 ~~

### DropDownList

* 前端寫法： 
```
<asp:DropDownList ID="NumDDL" runat="server"> 
         <asp:ListItem Value="1">一號</asp:ListItem> 
         <asp:ListItem Value="2">二號</asp:ListItem> 
         <asp:ListItem Value="3">三號</asp:ListItem> 
         <asp:ListItem Value="4">四號</asp:ListItem> 
</asp:DropDownList> 
```

一開始拉進來的控制項長這樣：`<asp:DropDownList ID="DropDownList1" runat="server"></asp:DropDownList>` ，沒有中間的資料，把滑鼠移到開頭的底下會出現箭頭，點開後選擇「編輯項目」，可以在裡面輸入值。

![螢幕擷取畫面 2023-07-06 182651](https://github.com/antqtech/KM/assets/106640769/eb7cfa55-88b5-4fd7-a366-bba6df402742)

![螢幕擷取畫面 2023-07-06 183055](https://github.com/antqtech/KM/assets/106640769/d1d81637-ce46-4209-8784-ea39c991347c)


按左下角「加入」，接著輸入「Text」、「Value」(Text 是選項名稱、Value 是伺服器用來取值)，每一個選項都按照上面的步驟輸入，最後按確定就完成了。
