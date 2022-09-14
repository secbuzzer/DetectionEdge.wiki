# 解除安裝說明

## 1. 切換管理者控制權限

進入Ubuntu中，因解除安裝過程需使用root權限，請先進行帳號的切換。

```bash
sudo su
```

![sudo_su.png](https://raw.githubusercontent.com/etiennechu/edge-img/master/detectionEdgev241/sudo_su.png)

## 2. 移至detectionEdge目錄

移動到detectionEdge目錄，並檢視當前目錄檔案是否都有存在。

```bash
cd /opt/detetionEdge/ && ls -l
```

![cd_ls.png](https://github.com/etiennechu/edge-img/raw/master/detectionEdgev241/cd_ls.png)


## 3. 關閉運行中元件服務

```bash
./control_edge.sh -d
```

![container_down.png](https://github.com/etiennechu/edge-img/blob/master/detectionEdgev241/container_down.png)

## 4. 移至script目錄

移動至script目錄

```bash
cd /opt/detectionEdge/script/
```

![script_folder.png](https://github.com/etiennechu/edge-img/raw/master/detectionEdgev241/script_folder.png)

## 5. 執行remove_host控制本

執行remove_host控制腳本，看見 Success 訊息即表示解除安裝完畢。

```bash
./remove_host.sh
```
![remove_host.png](https://github.com/etiennechu/edge-img/blob/master/detectionEdgev241/remove_host.png)

## 6. 完成解除安裝

執行檢查指令檢查docker運作狀態，可發現套件已被移除，即表示解除安裝完成。

```bash
docker images
```
![docker_img.png](https://github.com/etiennechu/edge-img/blob/master/detectionEdgev241/docker_img.png)

若無需端點日誌備份(事件日誌已會於雲端進行備份)，刪除detectionEdge目錄後即可。

