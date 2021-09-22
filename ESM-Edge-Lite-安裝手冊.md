# ESM Edge Lite佈署說明
## 注意事項
1. 需先完成 [**SecBuzzerESM**](https://esm.secbuzzer.co/) 平台註冊，並記錄下平台上顯示的 **API_KEY** 以及 **單位代碼**。
2. 由於SecBuzzerESM是以非侵入是的監控網路上的行為，因此需確認預部署場域環境之網通設備是否擁有Port Mirroring功能，可透過該設備的負責廠商詢問或至網路上用設備型號查詢使用手冊。
3. 如對有問題可聯絡SecBuzzer團隊(聯絡信箱:nancylu@iii.org.tw、vickylai@iii.org.tw)。

## ESM Edge Lite 
_**務必確認收到的組件，是否有任何缺失及遺漏**_<br>
![pi_install1](https://github.com/etiennechu/images/blob/master/pi_install1.png)
1. ESM edge Lite 主機 1台 (詳細規格可參照[Edge硬體規格建議](https://github.com/secbuzzer/DetectionEdge/wiki/Edge%E7%A1%AC%E9%AB%94%E8%A6%8F%E6%A0%BC%E5%BB%BA%E8%AD%B0)中之輕量化版本主機硬體規格說明)
2. USB 3.0 Gigabit Ethernet Adapter 1個
3. USB Type-C充電器 15.3W 1個

## ESM edge Lite 主機說明
![pi_install2](https://github.com/etiennechu/images/blob/master/pi_install2.png)
1. USB Type-C 電源插孔(無數據傳輸) 數量1
2. Micro HDMI插孔 數量2
3. 3.5mm 音源孔 數量1
4. USB2.0 插孔 數量2
5. USB3.0 插孔 數量2
6. Gigabit Ethernet數量1

## 安裝操作說明
### 步驟一
- 將USB 3.0 Gigabit Ethernet Adapter插入樹梅派主機USB3.0插孔
![pi_install3](https://github.com/etiennechu/images/blob/master/pi_install3.png)
### 步驟二
- USB 3.0 Gigabit Ethernet Adapter -> 收Mirror流量網卡
- 樹梅派主機Gigabit Ethernet -> 網路連線網卡
- 如下圖，將Port mirror網路線(黑線)接至收Mirror流量網卡;另一條(藍線)為傳輸資料至雲端插入網路連線網卡端口。
![pi_install4](https://github.com/etiennechu/images/blob/master/pi_install4.png)
### 步驟三、插上樹梅派主機電源，主機會紅燈閃爍
![pi_install5](https://github.com/etiennechu/images/blob/master/pi_install5.png)
### 步驟四、檢查樹梅派主機Gigabit Ethernet及USB 3.0 Gigabit Ethernet Adapter是否有綠燈閃爍(若有表示已經連通)
![pi_install6](https://github.com/etiennechu/images/blob/master/pi_install6.png)
![pi_install7](https://github.com/etiennechu/images/blob/master/pi_install7.png)
### 步驟五、確認上訴步驟運行完畢等待約5分鐘，並登入 [**SecbuzzerESM**](https://esm.secbuzzer.co/) 平台，查看主機監控是否有收到資料
![pi_install8](https://github.com/etiennechu/images/blob/master/pi_install8.png)

