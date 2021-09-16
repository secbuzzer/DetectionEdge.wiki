# ESM edge 系統硬體規格

## 標準版本主機硬體規格建議：

### 最低標準硬體配置規格(HPE ProLiant DL380 Gen9系列，含以上同級機種)
	
HPE ProLiant DL380 Gen9系列，含以上同級機種		
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|Intel Xeon E5-2640 v4 x 2 (4核以上)|
|2.    |Memory	|32 GB ~ 64GB  (至少32GB)|
|3.    |Disk	|6TB (含日誌收容)，若不含日誌收容建議 1T ~ 2T間|
|4.    |網路卡	|若需進行流量監控，則至少需要二個網路連線埠 (若網卡為單孔則需提供二張網卡，若為多孔則至少需要二個埠)|

### 高標準硬體配置規格(DELL PowerEdge R740 Server 系列 (或含以上同級機種))

DELL PowerEdge R740 Server 系列 (或含以上同級機種)		
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|Intel Xeon Gold 5215 2.5G, 10C/20T, 10.4GT/s, 13.75M Cache, Turbo, HT (85W) DDR4-2666 * 2 (8核以上)|
|2.    |Memory	|32GB RDIMM, 2933MT/s, Dual Rank * 6 (192G)：高流量場域，建議至少64G或128G以上|
|3.    |Disk	|4TB 7.2K RPM SATA 6Gbps 512n 3.5in Hot-plug Hard Drive * 4 (視需求調整)(16T) - 以一個Volume 為佳|
|4.    |網路卡	|若需進行流量監控，則至少需要二個網路連線埠 (若網卡為單孔則需提供二張網卡，若為多孔則至少需要二個埠)|

## 輕便版本主機硬體規格說明(樹梅派)

Rasberry PI 4 model B 規格
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|BCM2711B0 64位元 4核心 1.5GHz|
|2.    |Memory	|8GB LPDDR4 SDRAM|
|3.    |Disk	|64GB|
|4.    |網路卡	|Gigabit Ethernet(外網傳輸接收資料)
                 Pipe USB 3.0(流量導入接收)|