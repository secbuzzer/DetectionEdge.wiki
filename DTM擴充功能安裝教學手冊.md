# **DTM擴充功能安裝教學手冊**
本教學手冊針對已有先行安裝ESM後，還想體驗DTM擴充功能的用戶，其詳情評估請先行詢問 SecBuzzer ESM 團隊
## 注意事項
1. 會透過跑腳本進行安裝DTM擴充功能，其中會安裝及更新某部分套件，須注意環境要能夠連線至Ubuntu Repository
2. 目前安裝所需檔案尚未公開，有此需求請聯絡 SecBuzzer ESM 團隊
3. 此腳本運行每個步驟成功會顯示綠色訊息，有錯誤告警會跳則紅色訊息，能以此作為基礎的判斷。
4. 請使用root身分執行腳本
## 安裝方法
1. 將 deployment.tgz 放入ESM edge主機，解壓縮後會得到DeployDTM.sh、dtm.tar.gz  
`tar -zxvf deployment.tgz`  
![dtm_install1](https://github.com/etiennechu/images/blob/master/dtm_install1.png)
2. 運行DeployDTM.sh腳本，須注意第一參數為監控的網卡名稱，第二參數為內網需過慮的網段．以防止內部傳輸作業誤報  
`./DeployDTM.sh　<網卡名稱> <HOME_NET>`
3. 完成
## 檢查方法
1. 能透過傻瓜檢查測試機制每日的凌晨及中午12點33分會發送測試訊息進行功能驗證
2. 手動驗證指令為:  
`docker exec -it dtm_checker sh`  
`cd image/`  
`sh suricata_checker.sh`  
![dtm_install3](https://github.com/etiennechu/images/blob/master/dtm_install3.png)
3. 完成後按下Ctrl+C與輸入exit退出Container Console介面，之後可於地端Elasticsearch或登入SecBuzzer ESM雲端平台查看測試地事件訊息  

其餘有任何相關問題麻煩請聯絡 SecBuzzerESM 團隊，謝謝
