# 乌鱼丸 活動分析站

Project SEKAI 嗚喵、明日もまた会え 活動 — 乌鱼丸 玩家全程分數分析儀表板。

## 部署到 Vercel

### 方法一：Vercel CLI（推薦）

```bash
npm i -g vercel
cd wuyuwan-vercel
vercel
```

按照提示完成部署，完成後會取得 `https://xxx.vercel.app` 網址。

### 方法二：GitHub + Vercel 自動部署

1. 在 GitHub 建立新 repo，上傳此資料夾內容
2. 前往 [vercel.com](https://vercel.com)，選 **New Project**
3. Import 你的 GitHub repo
4. Framework Preset 選 **Other**
5. Build & Output Settings：
   - Build Command：留空
   - Output Directory：`public`
6. 點 **Deploy**

## 本機預覽

```bash
npx serve public
```

開啟 http://localhost:3000 預覽。

## 功能

- 總覽：KPI、分數走勢、各時段平均增量熱力圖
- 分數曲線：按排名上色的完整曲線
- 增量分析：柱狀圖 + 6期移動均線 + 速度分佈
- 階段解析：14個活動階段、停止時段分析
- 完整資料表：151筆紀錄含移動均線欄位
