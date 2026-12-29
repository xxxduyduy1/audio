# audio

《校园恋爱综漫 2.8》免 API 情绪短口癖语音包与音频静态资源仓（Public）。

## 目录结构
- `clips/manifest.json`：14 桶男女日漫声线原型 × 6 档情绪（`normal / happy / shy / angry / surprise / sad`）× 每档 3 条变体 = **252 段 `.opus`（32 kbps，-16 LUFS 归一化）**索引清单；
- `clips/{archetypeId}/{emotion}_01..03.opus`：极轻短口癖语音切片（单条 ~4–8 KB，整套仅 ~1.5 MB）；
- `CREDITS.md`：完整 VOICEVOX 官方角色署名与合规说明。

## 声库署名（Credits）
本仓库短口癖语音由 **VOICEVOX**（<https://voicevox.hiroshiba.jp/>）合成，专供非商用角色卡《校园恋爱综漫 2.8》前端内置播放：

- `VOICEVOX:WhiteCUL` / `VOICEVOX:ナースロボ＿タイプＴ` / `VOICEVOX:九州そら` / `VOICEVOX:冥鳴ひまり` / `VOICEVOX:四国めたん` / `VOICEVOX:小夜/SAYO` / `VOICEVOX:春日部つむぎ` / `VOICEVOX:春歌ナナ` / `VOICEVOX:波音リツ` / `VOICEVOX:玄野武宏` / `VOICEVOX:白上虎太郎` / `VOICEVOX:雨晴はう` / `VOICEVOX:青山龍星`

详见 [`CREDITS.md`](./CREDITS.md)。

## CDN 基址
`https://cdn.jsdelivr.net/gh/xxxduyduy1/audio@<COMMIT_SHA>/clips/`
