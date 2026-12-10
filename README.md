# storybook — 我的有聲繪本書櫃

給孩子聽故事用的有聲繪本網站：從書櫃選一本書，逐頁看圖、聽朗讀，陪孩子一起把故事聽完。

線上版：https://jerryhsieh1228.github.io/storybook/

## 書櫃裡的書

| 書名 | 頁數 | 目錄 |
|---|---|---|
| 小刺蝟波波的星空冒險 | 10（封面 + 8 頁 + 封底） | `books/b_f0cb6950/` |
| 勇者昊昊愛分享 | 10（封面 + 8 頁 + 封底） | `books/b_ada00770/` |
| 勇者樂樂的冒險：樂於助人 | 10（封面 + 8 頁 + 封底） | `books/b_c573836a/` |

## 功能

- **書櫃首頁**（`index.html`）：依 `shelf.json` 列出所有書的封面，點封面進入閱讀；可重新整理書單。
- **閱讀器**（`reader.html`）：逐頁顯示繪本圖與文字，播放每頁的朗讀音檔。
  - 上一頁／下一頁翻頁，附頁面轉場動畫
  - 全螢幕模式
  - 螢幕喚醒鎖定（Wake Lock）：聽故事時螢幕不會自己熄掉

## 專案結構

```
storybook/
├── index.html          # 書櫃首頁
├── reader.html         # 有聲繪本閱讀器
├── shelf.json          # 書單（slug、書名、封面、頁數、更新時間）
├── .nojekyll           # GitHub Pages 直接發佈靜態檔案
└── books/
    └── <slug>/         # 一本書一個目錄，例如 b_f0cb6950
        ├── book.json   # 書名與每一頁的文字、圖、音檔對應
        ├── cover_i.bin # 封面圖（閱讀器實際載入的版本）
        ├── cover_a.bin # 封面朗讀音檔
        ├── p01_i.bin … p08_i.bin   # 內頁圖
        ├── p01_a.bin … p08_a.bin   # 內頁朗讀音檔
        ├── back_i.bin / back_a.bin # 封底圖與音檔
        └── *.jpg / *.wav          # 圖與音檔的原始檔（備份）
```

`book.json` 的每一頁包含 `id`（cover / p01… / back）、`label`（封面、第 1 頁…）、`text`（該頁故事文字）、`image` 與 `audio`（對應的 `.bin` 檔名）。

## 新增一本書

1. 在 `books/` 下新建一個目錄，名稱用新的 slug（例如 `b_xxxxxxxx`）。
2. 準備封面、內頁、封底的圖（`.jpg`）與朗讀音檔（`.wav`），並複製一份改名為閱讀器載入的版本：圖用 `<id>_i.bin`、音檔用 `<id>_a.bin`（例如 `p01_i.bin`、`p01_a.bin`）。
3. 在該目錄寫 `book.json`：填 `title`，並在 `pages` 依序填每一頁的 `id`、`label`、`text`、`image`、`audio`。
4. 在 `shelf.json` 的 `books` 陣列加一筆：`slug`、`title`、`cover`（封面 `.bin` 路徑）、`pageCount`、`updatedAt`，並更新最外層的 `updatedAt`。
5. 推送到 GitHub，GitHub Pages 會自動更新線上版。

## 技術

純靜態 HTML / CSS / JavaScript，沒有建置步驟；推送到 `main` 後由 GitHub Pages 直接發佈。
