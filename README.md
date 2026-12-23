# 香港金曲 MP3 播放器（PJ0004）

YouTube 頻道 [@HongKongMusicHits](https://www.youtube.com/@HongKongMusicHits) 的金曲 → MP3 → Google Drive → 本頁播放清單。

- 線上網址：<https://ksl-blip.github.io/hk-golden-hits-player/>
- 本頁只放**清單**（`index.html` + `tracks.json`），MP3 檔案本身留在私人 Google Drive 資料夾 `00004 MP3 Syn (no sync)/HongKongMusicHits`，**不放上 GitHub**。

## 頁面上有咩用

| 按鈕 | 作用 |
| --- | --- |
| ▶ | 播放。已存本機的曲目即場播放；未存的會提示「先按 ⬇ 下載，再按 📁 本機」 |
| ↗ | 用 Google Drive 開啟／播放（需登入同一個 Google 戶口） |
| ⬇ 存到本機 | 由 Drive 下載，過程顯示**下載進度**（%、已下載／總大小、速度、可取消）。Drive 唔准網頁直連時，面板會出「用 Drive 下載」按鈕 |
| 📁 本機 | 揀已下載的 MP3（可多選；**電腦可直接把 MP3 拖入頁面**），頁面自動核對檔名／大小／時長，吻合才收進頁面快取並可播放 |
| ↻ | 重新讀取最新 `tracks.json` |

另有 `● 本機` 標記、標題列「· 本機 N 首」、歌手 chips、搜尋、上一首／下一首、播放速度 0.75×–2×、記住播放位置。

## 為甚麼要「存本機」才播得

Drive 資料夾維持**私人**，第三方網頁（GitHub Pages）冇權限直連串流，所以未下載的歌按 ▶ 一定失敗（屬設計）。下載過一次之後，音檔存入瀏覽器快取（IndexedDB），該頁即可播放，重開頁仍記得。

## 下載驗證（三層）

1. **頁內下載完整**：實際收到的位元組數與清單 `size` 比對（±2%），成功顯示「✓ 已下載並存本機（67.3 MB 核對吻合）」。
2. **選檔驗證**：📁 選檔或拖放後，比對 **檔名 + 大小 + 時長**（時長容差 ±120 秒），吻合才顯示「✓ 已確認在本機：N 首」，否則警告「大小不符，似未下載完」。
3. **檔案總管核對**：Windows「下載」／macOS「下載項目」／iPhone 檔案 App「下載項目」／Android `Download`，檔案大小與頁面顯示一致。

> 網頁無權限直接掃描手機或電腦的下載資料夾（瀏覽器安全限制），所以確認方式一定是「下載 → 揀／拖個檔 → 頁面自動核對」。

## 更新流程

1. `py yt2mp3.py <YouTube URL>` → 得到 MP3
2. 放進 Drive 資料夾 `00004 MP3 Syn (no sync)/HongKongMusicHits`
3. `py build_manifest.py` 重新生成 `player/tracks.json`
4. 把新 `tracks.json` 上傳覆蓋本倉庫的 `tracks.json`（Pages 約 1 分鐘後生效）

一次過處理整個頻道：`py pipeline.py --limit N` 或 `--all`。

## 備註

- 倉庫為公開，只含頁面與清單；Google Drive 維持私人。
- 頁面快取跟瀏覽器／裝置：清瀏覽器資料或換瀏覽器要重新加入；手機建議逐首按需加入，電腦適合一次加多首。
- 首次 Pages 建置完成後網址才會生效；若見 404 請等 1–2 分鐘再開。
