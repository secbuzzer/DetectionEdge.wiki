# ESM EDGE LITE佈署說明
## 事前準備
1. 需先行完成 [**SecbuzzerESM**](https://esm.secbuzzer.co/) 平台帳號註冊，並請提供 **API_KEY** 以及 **單位代碼**。
2. 目前為單來源鏡像流量偵測惡意行為模式，需先確認欲監控網段下鏡像流量皆已準備，相關技術關鍵字收尋為：port mirror，如遇上無法克服之技術問題，請聯絡 Secbuzzer 技術人員。
3. 若佈署場域有特殊需求，請先與 Secbuzzer 技術人員商議，已提供 **API_KEY** 以及 **單位代碼**，需等待一周工作時間。

## ESM edge Lite 內容物
_**勞煩確認收到時，是否有任何缺失及遺漏**_<br>
![pi_install1](https://github.com/etiennechu/images/blob/master/pi_install1.png)
1. 樹梅派主機-1台 (其規格可參照[Edge硬體規格建議](https://github.com/secbuzzer/DetectionEdge/wiki/Edge%E7%A1%AC%E9%AB%94%E8%A6%8F%E6%A0%BC%E5%BB%BA%E8%AD%B0)中-輕便版本主機硬體規格說明(樹梅派)的說明)
2. Pipe USB 3.0 千兆有線網路卡-1個
3. 樹莓派 15.3W USB-C 電源供應器-1個
4. 樹莓派 15.3W USB-C 電源供應器的盒子
## ESM edge Lite 主機說明
![pi_install2](https://github.com/etiennechu/images/blob/master/pi_install2.png)
1. USB-C 電源插孔 X1
2. micro HDMI插孔 X2
3. 3.5mm 音源孔 X1
4. USB2.0 插孔 X2
5. USB3.0 插孔 X2
6. Gigabit Ethernet X1

## 安裝操作說明
### 步驟一、將Pipe USB 3.0 千兆有線網路卡插入樹梅派主機USB3.0插孔
![pi_install3](https://github.com/etiennechu/images/blob/master/pi_install3.png)
### 步驟二、將導入流量網路線插Pipe USB 3.0 千兆有線網路卡，對外連線SecBuzzer插樹梅派主機Gigabit Ethernet
![pi_install4](https://github.com/etiennechu/images/blob/master/pi_install4.png)
### 步驟三、插上樹梅派主機電源，主機會紅燈閃爍
![pi_install5](https://github.com/etiennechu/images/blob/master/pi_install5.png)
### 步驟四、檢查樹梅派主機Gigabit Ethernet及Pipe USB 3.0 千兆有線網路卡是否有綠燈閃爍(若有表示已經連通)
![pi_install6](https://github.com/etiennechu/images/blob/master/pi_install6.png)
![pi_install7](https://github.com/etiennechu/images/blob/master/pi_install7.png)
### 步驟五、稍後等待約莫5分鐘，聯絡 Secbuzzer 技術人員同步更新資料，並登入 [**SecbuzzerESM**](https://esm.secbuzzer.co/) 平台，查看主機監控是否有收到資料
