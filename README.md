# 台灣中醫師口碑地圖 — Threads 真實評語整理

一個 GitHub Pages 靜態網站，整理 Threads 上台灣網友真實推薦的中醫師／診所。
每筆資料的電話與地址均對照診所官網或健保醫療機構公開資料核實，並附 Threads 原始來源連結。

> 本站只整理公開口碑資訊，不構成醫療建議，亦不保證療效。就診前請先電話確認門診與排班。

## 目前收錄（2026-11-28，共 15 間）

| 縣市 | 診所 | 醫師 | Threads 推薦重點 |
|---|---|---|---|
| 台北市 | 翰鳴堂中醫診所 | 周宗翰 | 把脈、針灸厲害，粉藥調理見效 |
| 台北市 | 晉暘中醫診所 | 林晉宸 | 睡眠、經痛改善 |
| 新北市林口 | 元康中醫診所 | 黃醫師 | 針灸見效，人好但要排隊 |
| 新竹縣湖口 | 仁安中醫診所 | 周德勝 | 80+歲老醫師把脈精準，每日限掛50人 |
| 台中市 | 翰醫堂崇德中醫診所 | 黃宇群 | 多帖重複點名，調理／腸胃 |
| 台中市 | 常榮中醫診所 | 陳建鈞 | 慢性蕁麻疹帖點名推薦 |
| 高雄市 | 陽明馬光中醫診所 | 林美秀 | 婦科調理、把脈察覺焦慮 |
| 高雄市鳳山 | 鳳林至和中醫診所 | 至和團隊 | 兒少成長、家庭照護 |

| 桃園市中壢 | 澄美中醫診所 | 團隊 | 失眠、自律神經調理 |
| 新竹縣竹北 | 誠璞中醫診所 | 團隊 | 客製水藥調理 |
| 台中市 | 一心中醫診所 | 廖宏哲 | 醫術口碑（公會現登記院所） |
| 高雄市鼓山 | 華藏中醫診所 | — | 看了快15年，天生鼻過敏看好 |
| 台南市 | 大同全仁中醫診所 | 周金江 | 手麻傷科，專業有效 |
| 台南市安平 | 德鈺堂中醫診所 | 團隊 | 網友親身實測分享 |
| 台南市北區 | 美娜中醫診所 | 呂美娜 | 備孕調理推薦 |

## 發佈到 GitHub Pages（3 步）

1. 在 GitHub 新建一個 public repository，例如 `taiwan-tcm-threads`
2. 上傳本資料夾的 `index.html`（和本 README）到 repo 根目錄：
   ```bash
   git init && git add . && git commit -m "init"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/taiwan-tcm-threads.git
   git push -u origin main
   ```
3. Repo → Settings → Pages → Source 選 `Deploy from a branch` → `main` / `(root)` → Save
   幾分鐘後網站會在 `https://<你的帳號>.github.io/taiwan-tcm-threads/` 上線。

## 新增一筆資料

編輯 `index.html` 入面 `DATA` 陣列，加一筆物件即可（city / clinic / doctor / spec / quote / phone / address / site / source）。
入選原則：Threads 有具體個人經驗、非診所自家宣傳、聯絡方式可公開核實。
