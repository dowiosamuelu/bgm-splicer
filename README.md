# 配樂剪接台 · BGM Splicer

從一首歌挑出需要的段落，重新排列、重複、交叉淡化，邊調邊聽，最後匯出 MP3 或 WAV。
音訊只在瀏覽器裡處理，不會上傳到任何伺服器。

Pick sections from a song, rearrange and repeat them with crossfades, preview as you go, and export MP3 or WAV.
Everything runs in your browser; no audio is uploaded.

![配樂剪接台畫面](docs/screenshot.png)

## 功能

- **標記段落**：在原曲波形上拖曳建立段落；拖邊緣調整長短，拖中間整段移動。也可以在檢視列輸入精確時間，按 ↑↓ 微調 0.05 秒（Shift 為 1 秒）。
- **排列成品**：把段落往下拖進成品軌，放在哪裡就插在哪裡；在段落上點兩下，會加到成品最後。
- **重複**：每個色塊可以設定重複次數（×1–×20）。
- **交叉淡化**：可以分別設定開頭淡入、段落之間的交叉淡化、重複接縫的淡化、結尾淡出。
- **試聽**：
  - 點成品軌任一處，從那裡開始播。
  - 點 ◆ 接縫標記，只播那個接縫前後幾秒。
  - 「聽重複接縫」會檢查一段重複兩次時接得順不順。
- **匯出**：MP3（128／192／320 kbps）或 WAV（16-bit）。
- **復原**：⌘/Ctrl + Z。

## 快捷鍵

| 按鍵 | 動作 |
| --- | --- |
| Space | 播放／暫停（原曲或成品，看最後點的是哪一軌） |
| ⌘/Ctrl + Z | 復原 |
| Delete / Backspace | 刪除選取的段落或色塊 |
| ↑ / ↓（時間欄位） | 微調 0.05 秒，按住 Shift 為 1 秒 |

## 使用方式

直接打開 GitHub Pages 網址，或下載 `index.html` 和 `lame.min.js`，放在同一個資料夾，用瀏覽器開啟 `index.html`。

想先試試看的話，可以按「用示範音樂試試」。它會載入一段程式合成的音樂，已經排好「前奏 → 副歌 ×2 → 尾奏」。

### 架設到 GitHub Pages

1. 把這個資料夾推到 GitHub repo。
2. 到 repo 的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`。
3. 幾分鐘後就能在 `https://<帳號>.github.io/<repo 名稱>/` 使用。

## 技術說明

- 單一 HTML 檔案，沒有建置步驟，也不需要安裝任何套件。
- 用 Web Audio API 解碼音訊，混音和淡化曲線都在 JavaScript 裡逐樣本計算：
  - 段落之間的交叉淡化用等功率曲線。
  - 同一段重複時，因為前後是相同的素材，接縫改用線性曲線，避免音量突然變大。
- MP3 編碼使用 [lamejs](https://github.com/zhuker/lamejs) 1.2.1（LGPL-3.0，授權條款見 `lame.min.js.LICENSE`）。
- 支援的輸入格式取決於瀏覽器，一般包含 MP3、WAV、M4A/AAC、OGG、FLAC。

## 檔案

```
index.html               工具本體
lame.min.js              MP3 編碼器（lamejs）
lame.min.js.LICENSE      lamejs 授權條款
docs/screenshot.png      README 截圖
```
