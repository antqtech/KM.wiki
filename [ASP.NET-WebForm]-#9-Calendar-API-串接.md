本篇重點
* GCP操作
* .NET布局 

# Google Cloud Platform操作
連結：https://console.cloud.google.com/
<br/>
<br/>
STEP1: 建立新的專案。 <br/>

![螢幕擷取畫面 2023-08-10 093834](https://github.com/antqtech/KM/assets/106640769/baf95f60-6c37-4515-b6cd-9da1880eb57a)

STEP2：建立憑證 (OAuth用戶端ID)。 <br/>

![螢幕擷取畫面 2023-08-08 113100](https://github.com/antqtech/KM/assets/106640769/df9cfc6c-5b78-414e-bb01-192344fae0ad)<br/>

一步一步填寫資料。 <br/>

![螢幕擷取畫面 2023-08-08 112636](https://github.com/antqtech/KM/assets/106640769/421c16ce-4191-482f-a347-775938c29b9e) <br/>

![螢幕擷取畫面 2023-08-08 112641](https://github.com/antqtech/KM/assets/106640769/effe9dd9-f9b0-4700-b616-ec9400c12378) <br/>


STEP3：新增範圍 --> 將前三個打勾 --> 搜尋calendar api，將畫面上相同的選項打勾。 <br/>

![螢幕擷取畫面 2023-08-08 112906](https://github.com/antqtech/KM/assets/106640769/979f4986-630e-43ad-9bdc-f4e6720625b1)  <br/>

![螢幕擷取畫面 2023-08-08 112852](https://github.com/antqtech/KM/assets/106640769/f62fd1cc-6d3e-4fd7-b6e9-8cefb43bc97f) <br/>
![螢幕擷取畫面 2023-08-08 112837](https://github.com/antqtech/KM/assets/106640769/80487f22-277b-48b4-aa8e-59ef2a097976) <br/>

# .NET 布局
STEP1：先在 NuGet 套件管理器中搜尋並安裝"Google.Apis.Calendar.v3"。<br/>

![螢幕擷取畫面 2023-08-08 095607](https://github.com/antqtech/KM/assets/106640769/a67d9274-3f45-4ff4-8f73-58be025163bd)
<br/>

STEP2：在前端介面加上這串，並將網址換成自己日曆的公開網址。<br/>
```
<iframe src="https://calendar.google.com/calendar/embed?src=bbb105800%40gmail.com&ctz=Asia%2FTaipei" style="border: 0" width="800" height="600" frameborder="0" scrolling="no"></iframe>
```
點進申請gcp那支帳號的底下的日曆，可以新建一個或選擇現有的日曆來操作。 <br/>
接著找到「設定和共用」裡面的「公開網址」，複製後貼到前端程式碼中即可。 <br/>

![螢幕擷取畫面 2023-08-10 135854](https://github.com/antqtech/KM/assets/106640769/2200519c-47be-473f-a264-d5d468aaf921) <br/>

![螢幕擷取畫面 2023-08-10 140212](https://github.com/antqtech/KM/assets/106640769/f2bc0a5d-e58a-468b-8354-286f4029e600)
