本篇重點
* RadioButtonList
* CheckBoxList
* ListBox
* 後端事件


# RadioButtonList
此控制項用於顯示一組選項，並且是單選。在 HTML 中，每個單選按鈕都有相同的 GroupName 屬性，可以確保在同一組中只能選擇其中一個項目。

### 前端程式
```
<asp:RadioButtonList ID="RBTNL" runat="server">
    <asp:ListItem Text="選項1" Value="1" GroupName="1"></asp:ListItem>
    <asp:ListItem Text="選項2" Value="2" GroupName="1"></asp:ListItem>
    <asp:ListItem Text="選項3" Value="3" GroupName="1"></asp:ListItem>
</asp:RadioButtonList>
```
![RBTNL](https://github.com/antqtech/KM/assets/106640769/5d1b17b9-be64-41b3-a49f-ef6a54941811)
<br/>

# CheckBoxList
此控制項用於顯示一組選項，並且是複選。用戶可以勾選單個或多個選項。

### 前端程式
```
<asp:CheckBoxList ID="CBXL" runat="server">
    <asp:ListItem Text="選項A" Value="A" GroupName="2"></asp:ListItem>
    <asp:ListItem Text="選項B" Value="B" GroupName="2"></asp:ListItem>
    <asp:ListItem Text="選項C" Value="C" GroupName="2"></asp:ListItem>
</asp:CheckBoxList>
```
![CBXL](https://github.com/antqtech/KM/assets/106640769/b6089974-47c8-4ccd-9c76-735b98b65767)
<br/>

# ListBox
ListBox 也用於顯示一組選項，但比較不同的是，他是一個下拉式清單，可以選擇其中一個選項。

### 前端程式
```
<asp:ListBox ID="LBX" runat="server">
    <asp:ListItem Text="選項 X" Value="X"></asp:ListItem>
    <asp:ListItem Text="選項 Y" Value="Y"></asp:ListItem>
    <asp:ListItem Text="選項 Z" Value="Z"></asp:ListItem>
</asp:ListBox
```
![LBX](https://github.com/antqtech/KM/assets/106640769/435b6ad1-00e8-4dad-b3d6-689bf30239a3)
<br/>

# 後端事件
點選控制向，然後在屬性窗格中找到事件列表（通常以閃電圖示顯示）。在事件列表中選擇適當的事件（例如 SelectedIndexChanged），接著點擊旁邊的下拉箭頭，選擇現有的Function或創建新的Function來處理事件。

### 範例程式碼 (VB.NET)
```
Protected Sub RBTNL_SelectedIndexChanged(sender As Object, e As EventArgs) Handles RBTNL.SelectedIndexChanged
    ' 在這裡處理 RadioButtonList 的選擇
    Dim selectedValue As String = RBTNL.SelectedValue
    ' 根據選擇的值進行後續處理
End Sub

Protected Sub CBXL_SelectedIndexChanged(sender As Object, e As EventArgs) Handles CBXL.SelectedIndexChanged
    ' 在這裡處理 CheckBoxList 的選擇
    If item.Selected Then
            Dim selectedValue As String = item.Value
            ' 根據選擇的值進行後續處理
     End If
End Sub

Protected Sub LBX_SelectedIndexChanged(sender As Object, e As EventArgs) Handles LBX.SelectedIndexChanged
    ' 在這裡處理 ListBox 的選擇
    Dim selectedValue As String = LBX.SelectedValue
    ' 根據選擇的值進行後續處理
End Sub

```