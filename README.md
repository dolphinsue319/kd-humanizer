# Humanizer-zh-TW

去除文字中的 AI 生成痕跡，讓寫作讀起來更自然、更像真人。繁體中文版。

基於 [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)，由 [blader/humanizer](https://github.com/blader/humanizer) 與 [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) 啟發，針對繁體中文在地化改寫。

## 安裝

### 推薦（直接 clone 到 Claude Code skills 目錄）

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/kedia/kd-humanizer.git ~/.claude/skills/humanizer-zh-tw
```

### 手動安裝

```bash
mkdir -p ~/.claude/skills/humanizer-zh-tw
cp SKILL.md ~/.claude/skills/humanizer-zh-tw/
```

## 使用方式

在 Claude Code 中叫出 skill：

```
/humanizer-zh-tw

[貼上你的文字]
```

或直接跟 Claude 說：

```
幫我把這段文字人性化：[你的文字]
```

## 偵測的 24 種模式

### 內容模式
| # | 模式 | 範例 |
|---|------|------|
| 1 | 誇大意義與宏觀趨勢 | 「標誌著……的關鍵時刻」→ 直接講事實 |
| 2 | 過度強調知名度 | 列一堆媒體名稱 → 引用具體報導內容 |
| 3 | 分詞結尾的淺層分析 | 「彰顯了……反映了……」→ 刪除或補上來源 |
| 4 | 宣傳式語言 | 「坐落於……令人嘆為觀止」→ 中性描述 |
| 5 | 模糊歸因 | 「專家認為」→ 引用具體研究 |
| 6 | 公式化挑戰段落 | 「儘管挑戰……繼續蓬勃發展」→ 講具體事實 |

### 語言模式
| # | 模式 | 範例 |
|---|------|------|
| 7 | AI 高頻詞彙 | 「此外」「格局」「展示」「至關重要」 |
| 8 | 繫動詞迴避 | 「作為……」「充當……」→「是」 |
| 9 | 否定式排比 | 「不僅……更是……」→ 直接講 |
| 10 | 三段式法則 | 強行分三組 → 用自然數量 |
| 11 | 同義詞循環 | 不斷換詞指同一件事 → 重複也沒關係 |
| 12 | 虛假範圍 | 「從 X 到 Y」但不在同一尺度 → 直接列舉 |

### 風格模式
| # | 模式 | 範例 |
|---|------|------|
| 13 | 破折號濫用 | ——用太多 → 換成逗號或句號 |
| 14 | 粗體濫用 | 機械式加粗 → 拿掉 |
| 15 | 內嵌標題列表 | **標題：** 說明 → 改成散文 |
| 16 | 「的」字堆疊 | 串太多「的」→ 拆開句子結構 |
| 17 | emoji 裝飾 | 🚀💡✅ → 刪除 |
| 18 | 虛化動詞 | 「進行分析」→「分析」 |

### 溝通模式
| # | 模式 | 範例 |
|---|------|------|
| 19 | 聊天機器人口吻 | 「希望這對您有幫助！」→ 刪除 |
| 20 | 知識截止免責 | 「基於目前可取得的資訊……」→ 刪除 |
| 21 | 諂媚語氣 | 「好問題！您說得完全正確！」→ 直接回應 |
| 22 | 填充詞語 | 「為了達成這一目標」→「為了」 |
| 23 | 過度閃避 | 「或許可以被認為……」→「可能」 |
| 24 | 空洞正面結尾 | 「未來一片光明」→ 講具體計畫 |

## 特色功能

### 兩輪改寫 + 反 AI 審查
不只改一次。初稿完成後自問「哪裡看起來像 AI 寫的？」，列出殘留痕跡，再改一版。

### 質量評分（50 分制）
每次改寫後從五個維度打分：

| 維度 | 滿分 |
|------|------|
| 直接性 | 10 |
| 節奏 | 10 |
| 信任度 | 10 |
| 真實感 | 10 |
| 精煉度 | 10 |

45–50 分優秀、35–44 分良好、低於 35 分需重改。

### 繁中在地化
- 範例使用台灣語境（台積電、龍山寺、太魯閣、竹科等）
- 替換英文專屬模式為中文特有問題（「的」字堆疊、虛化動詞）
- 補充中文填充詞（「不可否認的是」「值得一提的是」「就……而言」）

## 與其他版本的差異

| | [blader/humanizer](https://github.com/blader/humanizer) | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 本版 |
|---|---|---|---|
| 語言 | 英文 | 簡體中文 | 繁體中文 |
| 反 AI 審查 | 有 | 無 | 有 |
| 質量評分 | 無 | 有 | 有 |
| 核心速查表 | 無 | 有 | 有（加入中文項目） |
| 中文特有模式 | 無 | 無 | 有（的字堆疊、虛化動詞） |
| 範例在地化 | 英文語境 | 翻譯自英文 | 台灣語境原創 |

## 參考

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- [blader/humanizer](https://github.com/blader/humanizer) — 原版英文 skill
- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) — 簡體中文版

## 授權

MIT
