本篇重點：
* 日期格式的轉換
* 時間區間計算
* Calendar 用法介紹

# 日期格式的轉換

1. 轉換為短日期格式 (MM/dd/yyyy)：
```
Dim dateValue As DateTime = DateTime.Now
Dim shortDate As String = dateValue.ToString("MM/dd/yyyy")
```

<br/>

2. 轉換為長日期格式 (dddd, MMMM d, yyyy)：
```
Dim dateValue As DateTime = DateTime.Now
Dim longDate As String = dateValue.ToString("dddd, MMMM d, yyyy")
```

<br/>

3. 轉換為自訂格式 (yyyy-MM-dd HH:mm:ss)：
```
Dim dateValue As DateTime = DateTime.Now
Dim customFormat As String = dateValue.ToString("yyyy-MM-dd HH:mm:ss")
```

<br/>

4. 轉換為時間 (HH:mm:ss)：
```
Dim dateValue As DateTime = DateTime.Now
Dim timeOnly As String = dateValue.ToString("HH:mm:ss")
```

<br/>

5. 轉換為簡寫日期格式 (M/d/yy)：
```
Dim dateValue As DateTime = DateTime.Now
Dim shortDateFormat As String = dateValue.ToString("M/d/yy")
```

<br/>

> 還有另一個更快速的方法，直接用 `Today.ToString("yyyyMMdd")`，也可以轉換成日期格式。

# 時間區間計算

