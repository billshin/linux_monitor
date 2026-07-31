# linux Monitor

監控 ubuntu 主機狀況 ＆ docker內狀況

![alt text](images/image-7.png)

![alt text](images/image-8.png)

# 使用教學

啟動服務

```bash
docker-compose up -d
```

先確認 grafana 可以登入

![alt text](images/image-1.png)


查看兩個服務都有up

http://bill-ub:9090/targets

![alt text](images/image.png)

Connections
  ↓
Data sources
  ↓
Add data source

![alt text](images/image-2.png)

http://prometheus:9090

![alt text](images/image-3.png)


## 匯入 Ubuntu 主機 Dashboard

![alt text](images/image-4.png)

Dashboards
 ↓
New
 ↓
Import

1860

![alt text](images/image-5.png)


## 匯入 Docker Container Dashboard

import 

14282

![alt text](images/image-6.png)