本篇重點：
* 迴圈是什麼
* if 迴圈練習

# 迴圈是什麼
在程式中，迴圈是一種結構，簡單來說就是可以用來反覆執行相同或類似的程式碼，以達到重複執行的目的。使用的時機可以包括：

1. 簡化程式碼：需要重複執行相同或類似的程式碼，可以使用迴圈來簡化。
2. 控制程式流程：例如在某個條件滿足之前重複執行程式碼，或在某個條件滿足後退出迴圈。
2. 處理集合中的元素：當需要迭代處理集合（如陣列、清單或資料庫結果集）中的每個元素時，可以使用迴圈來進到各個集合中並對每個元素執行相同的操作。

常見的迴圈結構包括：

- `For`迴圈：用於指定固定次數的迭代，根據初始值、終止條件和遞增/遞減值進行。
- `While`迴圈：在迴圈開始之前先評估條件，只有在條件為真時才執行迴圈內的程式碼。
- `Do-While`迴圈：在迴圈開始之前先執行一次程式碼，然後評估條件，只有在條件為真時才繼續執行迴圈內的程式碼。
- `For Each`迴圈：用於遍歷集合中的每個元素，不需要指定計數器或範圍。

總之，使用迴圈能夠提高程式的效率，減少重複出現的程式碼，並且提供更靈活的程式流程控制。<br/>
但是也需要注意迴圈中的退出條件並確保不會產生無窮迴圈，以免導致程式執行過程中的問題。

# if 迴圈練習

這篇會教大家寫 if 迴圈，學會基本的寫法後就可以自己做更多變化~~~~

### 基本語法：
```
If condition Then
    ' 如果條件為真，執行這裡的程式碼
ElseIf condition2 Then
    ' 如果條件2為真，執行這裡的程式碼
Else
    ' 如果以上條件都不滿足，執行這裡的程式碼
End If
```

### 使用範例
1. 基本的條件判斷
```
'宣告一個變數 5
Dim num As Integer = 5　　

If num > 10 Then 
    '如果這個變數 > 10，執行以下程式
    Label1.Text = "Number is greater than 10" 
Else
    '在不滿足以上條件的形況下，執行以下程式
    Label1.Text = "Number is less than or equal to 10"
End If
```
2. 多個條件判斷
```
'宣告一個變數 5
Dim num As Integer = 5

If num > 10 Then
    '如果這個變數 > 10，執行以下程式
    Label1.Text = "Number is greater than 10"
ElseIf num > 5 Then
    '在不滿足以上條件的形況下，如果這個變數 > 5，執行以下程式
    Label1.Text = "Number is greater than 5"
Else
    '在不滿足以上條件的形況下，執行以下程式
    Label1.Text = "Number is 5 or less"
End If
```
3. 巢狀的 if 迴圈
```
'宣告一個變數 7
Dim num As Integer = 7

If num > 5 Then
    If num < 10 Then
        Label1.Text = "Number is between 5 and 10"
    Else
        Label1.Text = "Number is greater than or equal to 10"
    End If
Else
    Label1.Text = "Number is less than or equal to 5"
End If

```
4. 使用邏輯運算符號
```
Dim num As Integer = 7

If num > 5 And num < 10 Then
    Label1.Text = "Number is between 5 and 10"
Else
    Label1.Text = "Number is not between 5 and 10"
End If
```