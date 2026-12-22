# 香港金曲 MP3 播放器（PJ0004）

YouTube 頻道 `@HongKongMusicHits` 的金曲 → MP3 → Google Drive → 本頁播放/下載清單。

- 線上網址：https://ksl-blip.github.io/hk-golden-hits-player/
- 本頁只放 **清單**（`index.html` + `tracks.json`），MP3 檔案本身留在私人 Google Drive 資料夾 `00004 MP3 Syn (no sync)/HongKongMusicHits`，**不放上 GitHub**。

## 頁面上有咩用

| 按鈕 | 作用 |
| --- | --- |
| ▶ | 直接串流（Drive 私人，未登入會失敗，屬預期） |
| ↗ | 用 Google Drive 開啟／播放（需登入同一個 Google 戶口） |
| ⬇ 存到本機 | 由 Drive 直連下載到手機／電腦（有 **下載進度**：%、已下載／總大小、速度，可取消；Drive 唔准直連時面板會出「用 Drive 下載」按鈕，進度睇瀏覽器下載清單） |
| ↻ | 重新讀取最新 `tracks.json` |

另有歌手 chips、搜尋、上一首／下一首、播放速度 0.75×–2×、記住播放位置。

## 更新流程

1. `py yt2mp3.py <YouTube URL>` → 得到 MP3
2. 放進 Drive 資料夾 `00004 MP3 Syn (no sync)/HongKongMusicHits`
3. `py build_manifest.py` 重新生成 `player/tracks.json`
4. 把新 `tracks.json` 上傳覆蓋本倉庫的 `tracks.json`（Pages 約 1 分鐘後生效）

一次過處理整個頻道：`py pipeline.py --limit N` 或 `--all`。

## 備註

- 倉庫為公開，只含頁面與清單；Google Drive 維持私人。
- 首次 Pages 建置完成後網址才會生效；若見 404 請等 1–2 分鐘再開。
