# Detection Edge Lite佈署說明
## 注意事項
1. 需先完成 [**SecBuzzer**](https://esm.secbuzzer.co/) 平台註冊，並記錄下平台上顯示的 **API_KEY** 以及 **單位代碼**。  
2. 由於SecBuzzer是以非侵入是的監控網路上的行為，因此需確認預部署場域環境之網通設備是否擁有Port Mirroring功能，可詢問該設備的負責廠商或至網路上用設備型號查詢使用手冊確認。  
3. Detection Edge Lite會透過SecBuzzer平台進行分析、監控、規則部署與更新處理，因此需要一條額外可提供網際網路傳輸之線路。
4. 如對操作、架構、運作、建議上有任何問題歡迎聯絡SecBuzzer團隊(信箱:nancylu@iii.org.tw、vickylai@iii.org.tw)。  

## Detection Edge Lite套件說明
_**務必確認收到的組件，是否有任何缺失及遺漏**_  
![pi_install1](https://github.com/etiennechu/images/blob/master/pi_install1.png)
|編號|名稱|數量|備註|
|----|---|---|-------|
|套件1|Detection Edge Lite主機|1| 詳細規格可參照[Edge硬體規格建議](https://github.com/secbuzzer/DetectionEdge/wiki/Edge%E7%A1%AC%E9%AB%94%E8%A6%8F%E6%A0%BC%E5%BB%BA%E8%AD%B0)中之輕量化版本|
|套件2|Gigabit Ethernet Adapter| 1|規格USB 3.0 Type-A|
|套件3|Type-C充電器|1|USB Type-C 15.3W|

## Detection Edge Lite主機說明
![pi_install9](https://github.com/etiennechu/images/blob/master/pi_install9.png)
| 編號 | 名稱                | 數量 | 備註                  |
| ---- | ------------------- | ---- | --------------------- |
| 主機孔位1  | USB Type-C  | 1    | 電源輸入5V 3A 15W     |
| 主機孔位2  | Micro HDMI      | 2    | 用於螢幕顯示(非必要)  |
| 主機孔位3  | 3.5mm         | 1    | 用於音源輸出(非必要)  |
| 主機孔位4  | USB 2.0         | 2    | 連接外部設備(非必要)  |
| 主機孔位5  | USB 3.0         | 2    | 連接Mirror網卡(1-3)   |
| 主機孔位6  | Gigabit Ethernet    | 1    | SecBuzzer平台連線使用 |

## 安裝操作說明
### 步驟一、接上Mirror網卡
- 將套件2(Gigabit Ethernet Adapter)插入主機孔位5(Detection Edge Lite主機USB 3.0)
![pi_install3](https://github.com/etiennechu/images/blob/master/pi_install3.png)
### 步驟二、網路線連接配置
- 場域設定之Mirror線路連接至套件2(Gigabit Ethernet Adapter)
- 場域一般網路連線線路(需有DHCP)連接至主機孔位6(Gigabit Ethernet)
- _**場域一般網路連線線路需要有DHCP**_  
![pi_install11](https://github.com/etiennechu/images/blob/master/pi_install11.png)
### 步驟三、接上電源啟動
- 套件3(Type-C充電器)接上插座通電後接至主機孔位1(USB Type-C)
- 檢查位於主機孔位1(USB Type-C)左側紅燈是否閃爍或常亮
![pi_install5](https://github.com/etiennechu/images/blob/master/pi_install5.png)
### 步驟四、主機運行狀態確認
- 確認套件2(Gigabit Ethernet Adapter)連接Mirror線路處是否有燈號頻繁閃爍
- 確認主機孔位6(Gigabit Ethernet)連接一般網路連線是否有常亮燈號且不定期會閃爍
![pi_install6](https://github.com/etiennechu/images/blob/master/pi_install6.png)
- USB 3.0 Gigabit Ethernet Adapter
![pi_install10](https://github.com/etiennechu/images/blob/master/pi_install10.png)
### 步驟五、SecBuzzer平台上確認資訊
- 上訴步驟運行完畢等待約5分鐘後，即可登入 [**SecbuzzerESM**](https://esm.secbuzzer.co/) 平台，查看主機監控是否有正常資料讀取成功
![pi_install12](https://github.com/etiennechu/images/blob/master/pi_install12.png)

