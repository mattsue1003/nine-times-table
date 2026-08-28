# 九九乘法棋盤・邊玩邊學

抽一張題卡，找到答案的六角格放下棋子（或畫上記號），連成一線就贏。
手機、平板、電腦都能玩；也提供不需要 3C 的 A4 紙本版（棋盤＋100 張題卡＋玩法說明）。

![桌面版畫面](docs/screenshot-desktop.png)

## 線上試玩

啟用 GitHub Pages 後（見下方「部署」），網址會是：

```
https://<你的帳號>.github.io/<這個 repo 的名稱>/
```

## 這個資料夾裡有什麼

| 檔案 | 說明 |
|---|---|
| `index.html` | 線上版遊戲本體。單一檔案，不需要後端、不需要安裝，直接用瀏覽器開啟或部署到 GitHub Pages。 |
| `print.html` | 紙本版的網頁版本，開啟後按「列印／存成 PDF」即可，會自動輸出橫式棋盤＋直式題卡＋玩法說明，共 7 頁。 |
| `multiplication-board-print.pdf` | 已經印好的 A4 紙本版 PDF，可直接下載列印。`index.html` 頁尾的「下載紙本版」連結指向這個檔案。 |
| `docs/` | README 用的示意截圖，跟遊戲功能無關，可以刪除。 |

## 功能

- **一人練習**：可選乘法表範圍（例如只練 6〜9）、抽題卡或擲骰子、答案顯示／隱藏（進階模式）、限時挑戰，結束後列出錯題方便複習。
- **兩人對戰**：輪流抽題、答對放棋，3 子或 4 子連線獲勝（也可改成牌堆抽完比棋子數）。
- 響應式版面，手機、平板、桌機、橫向直向都測試過，不會有版面重疊或裁切。
- 支援鍵盤操作（Enter／空白鍵開始，S 跳過）與螢幕閱讀器基本標籤。
- 設定會存在瀏覽器 `localStorage`，重新整理後仍會記得上次的選擇。

## 部署到 GitHub Pages

1. 把整個資料夾（`index.html`、`print.html`、`multiplication-board-print.pdf`、`docs/`）上傳到一個新的 GitHub repo。
2. 到 repo 的 **Settings → Pages**，Source 選擇 `Deploy from a branch`，Branch 選 `main` 、資料夾選 `/ (root)`，儲存。
3. 等 1〜2 分鐘，網址會出現在同一頁最上方，格式是 `https://<帳號>.github.io/<repo 名稱>/`。
4. 之後只要更新檔案內容並推送（push），Pages 會自動重新部署，不需要額外操作。

也可以放進你現有帳號（mattsue1003）已在使用的 GitHub Pages 專案裡，作為其中一個子資料夾／子頁面。

## 本機預覽

不需要任何安裝，直接用瀏覽器打開 `index.html` 或 `print.html` 即可；若瀏覽器對 `file://` 開啟本機檔案有限制，可以在資料夾內執行：

```bash
python3 -m http.server 8000
```

再到瀏覽器輸入 `http://localhost:8000`。

## 客製化

- 想換乘法表範圍、題數、獲勝連線數等預設值，可直接修改 `index.html` 裡 `const DEF = {...}` 這段。
- 想改紙本版文字或版面，`print.html` 是純 HTML／CSS，可直接編輯後重新列印存成 PDF。
- 品牌色（棋盤配色）目前沿用 `#E8552D`、`#F4A93C`、`#028090`、`#12343B` 這組色票。

---

愛迪樂健康促進團隊
