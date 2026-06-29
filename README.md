# 團體點餐系統 GitHub Pages 版

這個資料夾可以直接部署到 GitHub Pages。

## 部署方式

1. 到 GitHub 建立新的 repository。
2. 上傳本資料夾內的所有檔案到 repository 根目錄：
   - `index.html`
   - `.nojekyll`
   - `README.md`
3. 到 repository 的 `Settings` -> `Pages`。
4. `Build and deployment` 選擇：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. 儲存後等待 GitHub Pages 產生網址。

## 功能

- Gemini AI 辨識圖片菜單
- 店家分頁
- 常用人員保存
- 課室分組：第一課、第二課、第三課，也可新增課室
- 餐點備註：少飯、不飯
- 點餐金額統計
- 清空點餐但保留人員與菜單
- 列印每位人員的空白點餐單
- 輸出 PDF 明細

## 重要提醒

這是純前端版本，Gemini API Key 會儲存在瀏覽器 `localStorage`。請勿把這個網站公開給不信任的人使用，也不要在共用電腦保存 API Key。
