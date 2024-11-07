# Git Commit好處與規範

## 寫好Git Commit的好處

### 增強程式碼可讀性和可維護性

- **清晰描述變更的目的**：一個好的 commit message 能幫助未來的開發者（包括自己）快速理解這次修改的目的，不必逐行檢查程式碼。
- **方便回顧和追溯歷史**：當需要了解程式碼變更歷史或追溯某個功能的演變時，清晰的 commit message 會提供有用的上下文，使得歷史記錄更具可讀性。

### 2. 提高協作效率

- **便於團隊成員理解變更內容**：好的 commit message 讓其他開發者能迅速理解每次變更的重點，減少了溝通成本，便於協作開發。
- **便於 Pull Request 的審核**：在審核 Pull Request 時，清晰的 commit message 能幫助審核者快速了解變更的背景和原因，提升審核效率。

### 3. 簡化 Debug 和錯誤追溯

- **快速定位問題**：當出現錯誤或 bug 時，可以根據 commit message 快速找到問題所在的 commit，有助於加快問題的調試和解決。
- **幫助理解回退操作**：若發現某個功能需要回退，清楚的 commit message 可以幫助決定回退哪些 commit 以及為什麼回退，避免對項目造成不必要的影響。

### 4. 保持一致性和專業性

- **增強團隊規範**：統一的 commit message 格式和內容要求能幫助團隊養成良好的開發習慣，提高項目的整體可維護性。

## 如何寫好Git Commit

- 不應該一次 Commit 所有變更，所有變更應該有獨立的 Commit ， Commit 訊息才能跟變動的程式碼有所關聯。
  
- 要說明原因而不僅是描述變更，每次 Commit 都是對改變的程式碼做出說明，說明為什麼以及是什麼。這樣的 Commit Message 能讓閱讀者更快進入狀況。
  
- 如果可能的話，每次Commit都加上Issue編號，方便進行追蹤。
  
- 遵循一致的格式
  

## Git Commit 規範

```git
feat: 會員註冊功能

因應新需求實作會員註冊功能：
 新會員可在系統上註冊帳號，並經由郵件驗證確保安全性。
 註冊完成後，會員需驗證郵箱才能啟用帳號，防止惡意註冊。

調整項目：
1. AccountController.cs，新增會員註冊 API

issue #1
```

### 格式說明

- **Header**：`<type>(<scope>): <subject>`
  
  - 如`feat: 會員註冊功能`
- **Body**：
  
  - 對本次 Commit 的詳細描述，可以分成多行，每一行不要有過多字元。
  - 說明程式碼變動的項目與原因，還有與先前行為的對比。
- **Footer**：
  
  - 註明相關任務編號如 `issue #1`

### Type

- feat: 新增/修改功能 (feature)。
- fix: 修補 bug (bug fix)。
- docs: 文件 (documentation)。
- style: 格式 (不影響程式碼運行的變動 white-space, formatting, missing semi colons, etc)。
- refactor: 重構 (既不是新增功能，也不是修補 bug 的程式碼變動)。
- perf: 改善效能 (A code change that improves performance)。
- test: 增加測試 (when adding missing tests)。
- chore: 建構程序或輔助工具的變動 (maintain)。
- revert: 撤銷回覆先前的 commit 例如：revert: type(scope): subject (回覆版本：xxxx)。

## 參考

[Git Commit Message 這樣寫會更好，替專案引入規範與範例](https://wadehuanglearning.blogspot.com/2019/05/commit-commit-commit-why-what-commit.html)