# Detection edge 系統硬體規格

## 標準版本主機硬體規格建議：

### 偵測流量瞬間最大小於500Mbps:	
可應用輕量化架構，以Rasberry PI 4 model為範例，同規格標準之上皆可。
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|BCM2711B0 64位元 4核心 1.5GHz|
|2.    |Memory	|8GB LPDDR4 SDRAM|
|3.    |Disk	|64GB|
|4.    |網路卡	|1.Gigabit Ethernet(外網傳輸接收資料)<br>2.Pipe USB 3.0(流量導入接收)|
|5.    |作業系統 |Ubuntu 20.04、Raspberry Pi OS(Buster)|

### 偵測流量瞬間最大小於1Gbps:
同規格標準之上皆可			
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|INTEL XEON E-2288G|
|2.    |Memory	|32GB (2x16GB) DDR4 UDIMM ECC|
|3.    |Disk	|256GB 固態硬碟、2TB SAS 硬碟|
|4.    |網路卡	|INTEL 1G 網路介面*3|
|5.    |作業系統 |Ubuntu 18.04、Ubuntu 20.04、CentOS 7、CentOS Stream|

### 偵測流量瞬間最大小於5Gbps:
同規格標準之上皆可		
		
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|INTEL XEON SILVER 4215*2|
|2.    |Memory	|64GB (4x16GB) DDR4 UDIMM ECC|
|3.    |Disk	|256GB 固態硬碟*2、2TB SAS 硬碟*2|
|4.    |網路卡	|INTEL 1G 網路介面*1, INTEL 10G 網路介面*1 or 2|
|5.    |作業系統 |Ubuntu 18.04、Ubuntu 20.04、CentOS 7、CentOS Stream|

### 偵測流量瞬間最大大於5Gbps:
同規格標準之上皆可		
		
|項次.  |品項	|規格|
|------|--------|---|
|1.    |CPU	|INTEL XEON GOLD 5317*2|
|2.    |Memory	|128GB (4x32GB) DDR4 UDIMM ECC|
|3.    |Disk	|256GB 固態硬碟*2、3TB SAS 硬碟*2|
|4.    |網路卡	|INTEL 1G 網路介面*1, INTEL 10G 網路介面*2|
|5.    |作業系統 |Ubuntu 18.04、Ubuntu 20.04、CentOS 7、CentOS Stream|

對硬體規格上有任何問題歡迎聯絡SecBuzzer團隊(佩婷 emilychen@cyfoundry.com)