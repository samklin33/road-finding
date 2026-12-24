# 找路 (road-finding)

臺灣道路記憶遊戲：給你一個路名，在沒有標字的地圖上點出它在哪。

玩：https://samklin33.github.io/road-finding/

- 規格：[SPEC.md](SPEC.md)
- 開發：`cd web && npm ci && npm run dev`
- 道路資料：OpenStreetMap 貢獻者，由 `scripts/build_roads.py` 從 Overpass 產生
