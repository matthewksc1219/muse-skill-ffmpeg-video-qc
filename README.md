# FFmpeg 影片剪接與 QC

用本地 FFmpeg 做影片探測、剪接、字幕、響度、轉直式同交付驗證，先 dry-run、唔覆寫原檔。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 用本地 FFmpeg 做影片探測、剪接、字幕、響度、轉直式同交付驗證，先 dry-run、唔覆寫原檔。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/ffmpeg_video_qc/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我 probe 呢條片，列出剪接指令 dry-run，唔好覆寫原檔。」
- 「Convert this landscape video to vertical with subtitles and verify the output.」

## 限制同安全邊界
- 只用本機已裝 FFmpeg，唔行第三方安裝器、唔下載模型、唔需要 API Key。
- 永遠唔覆寫原檔；私人片段唔上傳第三方雲端，除非用戶明確選用。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Local FFmpeg video editing and QC skill: probe, dry-run, edit, subtitle, loudness and delivery verification without overwriting originals.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Convert this landscape video to vertical with subtitles and verify the output.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
