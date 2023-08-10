在開始下指令以前，要先確定終端機有在正確的路徑位置

![image](https://github.com/antqtech/KM/assets/89733416/1c146c50-81e0-493e-9d81-4f0570318152)

接著下指令 npm install，用以下載專案中的所有套件

![image](https://github.com/antqtech/KM/assets/89733416/0d998f2d-1cb2-45e0-8fc3-c6f2228e6bac)

下載完後，應該會出現這個畫面(如果沒有下載node.js，請先參考[連結](https://github.com/antqtech/KM/wiki/%5BHTML%5D-%231-%E7%92%B0%E5%A2%83%E8%88%87%E5%A4%96%E6%8E%9B%E8%A8%AD%E5%AE%9A(Git%E3%80%81VsCode%E3%80%81Node.js))

![image](https://github.com/antqtech/KM/assets/89733416/5fa9ca6b-6e37-4cfc-b767-3e2508c8c791)

接著下指令 npm run dev，用以開啟本地port號，來測試前端頁面

![image](https://github.com/antqtech/KM/assets/89733416/1a36214a-1330-4921-a171-cabfb8e08093)

接著就可以在本地的3000 port來進行開發囉!

補充:

index.html->功能:根目錄，讓你app.vue渲染的內容渲染到id="app"的div上

![image](https://github.com/antqtech/KM/assets/89733416/b7c503a0-fe5e-4ba8-9b0d-fe9da03a0b06)


router page->功能:判斷路由應該渲染出哪一個component

![image](https://github.com/antqtech/KM/assets/89733416/0b203a4d-c9b0-4e3b-8cdb-51f9c7454d57)

app.vue->渲染的主要component，其中所撰寫的router-view，並會渲染出router page所寫的畫面

![image](https://github.com/antqtech/KM/assets/89733416/3f905cd9-65cd-4187-b0ba-7d547a9f54d5)
