# Detection Edge Lite佈署說明
## 注意事項
1. 需先完成 [**SecBuzzer**](https://esm.secbuzzer.co/) 平台註冊，並記錄下平台上顯示的 **API_KEY** 以及 **單位代碼**。  
2. 由於SecBuzzer是以非侵入是的監控網路上的行為，因此需確認預部署場域環境之網通設備是否擁有Port Mirroring功能，可詢問該設備的負責廠商或至網路上用設備型號查詢使用手冊確認。  
3. 如對操作、架構、運作、建議上有任何問題歡迎聯絡SecBuzzer團隊(信箱:nancylu@iii.org.tw、vickylai@iii.org.tw)。  

## Detection Edge Lite套件說明
_**務必確認收到的組件，是否有任何缺失及遺漏**_<br>
![pi_install1](https://github.com/etiennechu/images/blob/master/pi_install1.png)
|編號|品名|數量|備註說明|
|----|---|---|-------|
|1-1|Detection Edge Lite主機|1| 詳細規格可參照[Edge硬體規格建議](https://github.com/secbuzzer/DetectionEdge/wiki/Edge%E7%A1%AC%E9%AB%94%E8%A6%8F%E6%A0%BC%E5%BB%BA%E8%AD%B0)中之輕量化版本)|
|1-2|Gigabit Ethernet Adapter| 1|規格USB 3.0 Type-A|
|1-3|Type-C充電器|1|USB Type-C 15.3W|

## ESM edge Lite 主機插孔說明
![pi_install9](https://github.com/etiennechu/images/blob/master/pi_install9.png)
|編號|品名|數量|備註說明|
|----|---|---|-------|
|1|USB Type-C 電源插孔|1|無數據傳輸|
|2|Micro HDMI插孔|2||
|3|3.5mm 音源孔|1||
|4|USB2.0 插孔|2||
|5|USB3.0 插孔|2||
|6|Gigabit Ethernet|1||

## 安裝操作說明
### 步驟一、接上Mirror網卡
- 將USB 3.0 Gigabit Ethernet Adapter插入樹梅派主機USB3.0插孔
![pi_install3](https://github.com/etiennechu/images/blob/master/pi_install3.png)
### 步驟二、連接網路配置
- USB 3.0 Gigabit Ethernet Adapter -> 收Mirror流量網卡
- 樹梅派主機Gigabit Ethernet -> 網路連線網卡
- 如下圖，將Port mirror網路線(黑線)接至收Mirror流量網卡;另一條(藍線)為傳輸資料至雲端插入網路連線網卡端口。
![pi_install11](https://github.com/etiennechu/images/blob/master/pi_install11.png)
### 步驟三、接上電源啟動
主機會紅燈閃爍
![pi_install5](https://github.com/etiennechu/images/blob/master/pi_install5.png)
### 步驟四、主機狀態檢查
檢查樹梅派主機Gigabit Ethernet及USB 3.0 Gigabit Ethernet Adapter是否有綠燈閃爍(若有表示已經連通)
- 樹梅派主機Gigabit Ethernet
![pi_install6](https://github.com/etiennechu/images/blob/master/pi_install6.png)
- USB 3.0 Gigabit Ethernet Adapter
![pi_install10](https://github.com/etiennechu/images/blob/master/pi_install10.png)
### 步驟五、平台確認主機資訊
確認上訴步驟運行完畢等待約5分鐘，並登入 [**SecbuzzerESM**](https://esm.secbuzzer.co/) 平台，查看主機監控是否有收到資料
![pi_install12](https://github.com/etiennechu/images/blob/master/pi_install12.png)

