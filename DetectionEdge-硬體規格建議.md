# DetectionEdge 系統硬體規格級距說明

## 標準版本主機硬體規格建議
分級標準為導入偵測流量瞬間最大多寡。
### 小於100Mbps 

```同規格標準之上皆可```

|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|Intel(R)Core(TM) i5-5200U CPU @ 2.20GHZ|
|2.    |Memory	|8GB LPDDR4|
|3.    |Disk	|128GB 固態硬碟、500TB SAS 硬碟|
|4.    |網路卡	|INTEL 1G 網路介面*2|

***

### 100-500Mbps	

```同規格標準之上皆可```

|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|Intel(R)Core(TM) i7-3520M CPU @ 2.90GHZ|
|2.    |Memory	|16GB LPDDR4|
|3.    |Disk	|128GB 固態硬碟、1TB SAS 硬碟|
|4.    |網路卡	|INTEL 1G 網路介面*2|

***

### 500Mbps-1Gbps

```同規格標準之上皆可```
		
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|INTEL XEON E-2288G|
|2.    |Memory	|32GB (2x16GB) DDR4 UDIMM ECC|
|3.    |Disk	|256GB 固態硬碟、2TB SAS 硬碟|
|4.    |網路卡	|INTEL 1G 網路介面*3|

***

### 1Gbps-5Gbps

```同規格標準之上皆可```

|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|INTEL XEON SILVER 4215*2|
|2.    |Memory	|64GB (4x16GB) DDR4 UDIMM ECC|
|3.    |Disk	|256GB 固態硬碟*2、2TB SAS 硬碟*2|
|4.    |網路卡	|INTEL 1G 網路介面*1, INTEL 10G 網路介面*1 or 2|

***

### 5Gbps-10Gbps

```同規格標準之上皆可```

|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|INTEL XEON GOLD 5317*2|
|2.    |Memory	|128GB (4x32GB) DDR4 UDIMM ECC|
|3.    |Disk	|256GB 固態硬碟*2、3TB SAS 硬碟*2|
|4.    |網路卡	|INTEL 1G 網路介面*1, INTEL 10G 網路介面*2|

***

## 輕量開發測試主機硬體規格建議(測試中)
1. 分級標準為導入偵測流量瞬間最大多寡。<br>
2. 可應用輕量化架構，以Rasberry PI 4 model為範例。

```同規格標準之上皆可```

|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|BCM2711B0 64位元 4Core 1.5GHz|
|2.    |Memory	|8GB LPDDR4 SDRAM|
|3.    |Disk	|64GB|
|4.    |網路卡	|1.Gigabit Ethernet(外網傳輸接收資料)<br>2.Pipe USB 3.0(流量導入接收)|

對硬體規格上有任何問題歡迎聯絡SecBuzzer團隊(客服信箱：support@cyfoundry.com)