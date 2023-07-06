本篇重點：
* 常用控制項介紹(下)
* if 迴圈的用法

# 常用控制項介紹(下)

### Checkbox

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