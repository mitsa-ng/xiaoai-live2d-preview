# 小愛 Live2D 預覽

由 `小愛.psd` 建立的 Live2D / Cubism 5 模型預覽站，使用 PSD2Live 網頁播放器。

- `index.html`：表情與開關、動作、頭身與四肢滑桿、三種視角（全身／半身／臉）
- `web/`：PSD2Live 網頁播放器與模型執行檔
- `vts/`：VTube Studio 模型資料夾，其他支援 Cubism 的軟體讀 `vts/xiaoai.model3.json`

模型含 18 個表情、5 個動作、全身骨骼與 70 組物理。左右以角色自身為準。

本機開啟需透過 HTTP 伺服器（直接點 `index.html` 不會動）：

    python3 -m http.server 8417 --bind 127.0.0.1

完整建置紀錄、追蹤對應與驗收結果見 zip 包 `小愛_Live2D_20261226.zip` 內的 `README.md` 與 `source/l2d/NOTES.md`。

未在 VTube Studio 實機載入或接真實追蹤器驗證。
