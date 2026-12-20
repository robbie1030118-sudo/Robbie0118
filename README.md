# 極速跑車旅

免費、不用下載的 3D 瀏覽器賽車遊戲。開 Hypercar 原型賽車，在照真實地圖與地形重建的賽道上，跟 11 位對手比快速賽、排位賽和耐力賽。

**直接玩：** https://robbie1030118-sudo.github.io/Robbie0118/

## 內容

- 6 條賽道：Le Mans 薩爾特賽道、紐柏林北環、加泰隆尼亞、史匹柏格賽道，以及原創的北嶺高原與灣岸港灣
- 60 多台自創車款，可買車、升級、換塗裝、轉輪盤抽車
- 排位段位、隨機天氣、進站換胎與修車

## 操作

| 按鍵 | 功能 |
|---|---|
| ↑ / W | 油門 |
| ↓ / S | 煞車 |
| ← → / A D | 轉向（轉向時按空白鍵甩尾） |
| P | 進站 |
| T | 選輪胎 |
| C | 切換視角 |
| L | 閃燈 |

手機可以用畫面下方的按鈕。進度存在瀏覽器的 localStorage。

## 檔案

整個遊戲就是一個 `index.html`，3D 引擎 [three.js](https://threejs.org/) 從 jsDelivr CDN 載入。

## 資料來源

- 賽道路線：© [OpenStreetMap](https://www.openstreetmap.org/copyright) 貢獻者，ODbL 授權
- 地形高度：AWS Terrain Tiles
- 車廠、車款與車手名字皆為虛構
