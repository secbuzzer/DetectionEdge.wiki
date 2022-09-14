# 資料初始化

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

## 5. 執行clean_data.sh腳本

```bash
./clean_data.sh
```

![clean_data](https://github.com/etiennechu/edge-img/blob/master/detectionEdgev241/clean_data.png)

## 6.運行服務(回上層目錄)

```bash
./control_edge.sh -u
```

![container_up](https://github.com/etiennechu/edge-img/raw/master/detectionEdgev241/container_up.png)

