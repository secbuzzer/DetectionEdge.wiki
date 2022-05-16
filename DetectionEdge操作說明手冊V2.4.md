# 安裝前準備說明：

硬體配備需求依不同目的而有所差異，可參照[DetectionEdge 硬體規格建議](https://github.com/secbuzzer/DetectionEdge/wiki/DetectionEdge-%E7%A1%AC%E9%AB%94%E8%A6%8F%E6%A0%BC%E5%BB%BA%E8%AD%B0)進行適合自己的評估，若僅測試基本功能，可以使用最小規格(小於100Mbps)進行驗證，若在較大的場域中測試，則硬體依場域需求或流量大小而有所變更。

## 1. 適用作業系統：[Ubuntu 18.04.live-server-amd64](https://releases.ubuntu.com/18.04/ubuntu-18.04.6-live-server-amd64.iso)

## 2. 環境確認項目：

- 確認OS是否有支援SSH，未支援者可執行以下指令進行安裝。

```bash
sudo apt-get install openssh-server
```

- 確認時間/時區是否正確 (請設置台灣時區)

```bash
sudo timedatectl set-timezone Asia/Taipei
```

## 3. 下載安裝包：

至連結下載DetectionEdge安裝包，並使用慣用的傳輸工具將檔案傳輸至Ubuntu OS當中，例如：Linux SCP指令、FTP軟體。

- 安裝包下載連結: [DetectionEdge](https://secbuzzerai-my.sharepoint.com/:u:/g/personal/etienne33_cyfoundry_com/EX5lZr941r9LgMpbsV2v5_0BzKc8hz_26qpHEEXo21BbkA?e=rC95Ks)

此處以scp指令作為範例：(為示意圖，若檔案有版本號請再自行調整指令。)

![scp_file.png](https://github.com/etiennechu/edge-images/blob/master/scp_file.png)

## 4. 查看網卡資訊：

請執行以下指令查看網卡名稱，並記住裝置對應的網卡名稱(Interface)，後續需於組態檔中設置。

```bash
ifconfig
```

![ifconfig.png](https://github.com/etiennechu/edge-images/blob/master/ifconfig.png)

## 5. 流量確認：

確認欲受監控的鏡像流量接已有正確導入至Edge主機中，可透過tcpdump及vnstat檢測是否已完成導入鏡像。

- tcpdump工具：檢查封包內容來源及目的，是否符合導入鏡像流量網段。

```bash
sudo tcpdump -i <網卡名稱> -nn
```

![tcpdump_nic.png](https://github.com/etiennechu/edge-images/blob/master/tcpdump_nic.png)

- vnstat工具：檢查網卡流量大小，是否符合導入鏡像流量大小。

```bash
sudo apt-get install vnstat
```

```bash
sudo vnstat -i <網卡名稱> -l
```

![vnstat_nic.png](https://github.com/etiennechu/edge-images/blob/master/vnstat_nic.png)

## 6. 外部連線測試：

確認與ESM雲端平台連線是否接通，若場域中有防火牆防護，則需要開放下列網域或位址：

- 網域名稱：

1. api.esm.secbuzzer.co port 80 and 443
2. api.hub.secbuzzer.co port 80 and 443
3. api.esm.secbuzzer.ai poer 80 and 443
4. host-monitor.secbuzzer.co port 30051
5. host-monitor.secbuzzer.ai port 30051

# 執行安裝說明：

## 1. 提升帳號權限：

進入Ubuntu中，因安裝過程需使用```root```權限，請先進行帳號的切換。

```bash
sudo su
```

![sudo_su.png](https://github.com/etiennechu/edge-images/blob/master/sudo_su.png)

## 2. 解壓縮安裝包：

將離線安裝包進行解壓縮，指令如下：

```bash
tar Jxvf DetectionEdgeVX.X.X.tar.xz (X.X.X代表版本號)
```

![tar_xz.png](https://github.com/etiennechu/edge-images/blob/master/tar_xz.png)

## 3. 移動至opt/目錄下：

將整個解壓縮出來之detectionEdge目錄，移至 opt 目錄下。

```bash
mv detectionEdge /opt/.
```

![mv_file.png](https://github.com/etiennechu/edge-images/blob/master/mv_file.png)

## 4. 移動至detectionEdge目錄

移動到detectionEdge目錄，並檢視當前目錄檔案是否都有存在。

```bash
cd /opt/detetionEdge/
```
```bash
ls
```

![cd_ls.png](https://github.com/etiennechu/edge-images/blob/master/cd_ls.png)

## 4. 設定env設定檔：

編輯使用者設定檔(detectionEdge.env)：

![env_file.png](https://github.com/etiennechu/edge-images/blob/master/env_file.png)

下方會說明個欄位填寫教學：

### 4.1 Logs Folder

元件服務日誌存取目錄位置，預設會存取於與執行軟體相同目錄下。

### 4.2 Database

- DB_MEM

收容資料庫使用記憶體上限，預設值為1024m(個人測試時適用)，基本配置原則為總記憶體一半，但最大值為31g。

註：記憶體單位建議用小寫，例如：```m```、```g```。

- DB_VOLUME_PATH

資料庫存取位置。

### 4.3 Detection

- DET_IF_NAME

填寫欲監控的網卡名稱，如有多張網卡以逗號區隔，例：eth0,eth1。

- DET_HOME_NET

設定監控的IP或網段，每個IP、網段可使用逗號區隔，支援的格式與範例如下：

```bash
DET_HOME_NET=10.0.0.1,192.168.0.1/24,172.16.1.1/24
```

### 4.4 ESM

### 4.5 開發測試環境

用來標識開發版與正式版之參數，目前此參數只會出現在開發版，如果要連線正式版的話請移去此參數

```bash
DEV_MODE=True
```

## 5. 執行安裝腳本：

## 6. 執行DetectionEdge：

## 7. 驗證功能是否正常：

## 8. 錯誤排除：














