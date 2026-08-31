# paperbanana-figprompt

Claude Code 技能。把「方法描述 + 圖說（caption）」壓成**一份**自足、無歧義的學術圖表提示詞（prompt）。

> **只產出 prompt，不產出圖。** 產物是一段可直接複製的 fenced code block，你再把它丟給 Codex（產 SVG / TikZ / matplotlib 程式碼）或丟給影像模型。

## 為什麼只產 prompt？

- **Claude 本身不能出圖。** 它產不出點陣圖或向量圖檔，所以硬要它「畫圖」是死路。這個技能把 Claude 擅長的事（把粗略描述壓成精準、無歧義的規格）做到極致，出圖交給會出圖的工具。
- **Prompt 通用性遠大於圖檔。** 一份寫死的圖只能用一次；一份好的 prompt 可以反覆餵給不同 agent／模型，換風格、換格式、微調都只要改 prompt。
- **更彈性、不綁模型。** 你可以自己把 prompt 拿去給 **GPT、Gemini、Midjourney、DALL-E** 等任何模型出圖，或給任何能寫程式碼的 agent 產 SVG/TikZ。技能不替你選模型，選擇權在你手上。

### 搭配 Codex → 直接把圖生出來

**figprompt 本身只產 prompt；但只要環境裝了 Codex，Codex 就能直接把圖生出來。** 兩者一搭，你等於有了完整「描述 → 成品圖」的流程，不用自己再把 prompt 貼去別的地方。

流程：figprompt 產 prompt → 交給 Codex → **Codex 直接產出圖**（SVG / TikZ / matplotlib，一路到實際圖檔）。分工是：Claude 端想清楚「要畫什麼」，Codex 端負責「把它畫出來」。

沒有 Codex 也沒差 —— 複製 prompt 貼給任何影像模型（GPT、Gemini…）或會寫程式的 agent，一樣能出圖。

## 血緣關係（Lineage）

改編自 **PaperBanana**（*PaperBanana: Automating Academic Illustration For AI Scientists*，Google LLC，Apache-2.0）。
原始專案：<https://github.com/dwzhu-pku/PaperBanana>

- `skills/figprompt/style-guide.md` — 從 PaperBanana 的 `style_guides/neurips2025_diagram_style_guide.md` 濃縮、改寫而來。
- figprompt 的工作流程 — 借用 PaperBanana 的 plan → style → generate → self-critique 管線思路，重做成 Claude Code 的「提示詞編譯」技能。

依 Apache-2.0 保留原始授權與出處，見 [`LICENSE`](LICENSE) 與 [`NOTICE`](NOTICE)。

### 跟社群其他方案的差異

社群已有數個相關技能，figprompt 定位不同：

| 專案 | 產物 | 目標 |
|---|---|---|
| `dwzhu-pku/PaperBanana`（原廠） | 圖 | 多 agent 全自動出圖 |
| `PlutoLei/paperbanana-skill` | 圖 | 5-agent 管線，直接生圖 |
| `ligphidonk/academic-figure-prompt` | prompt | 主打影像模型（Midjourney/DALL-E/Gemini） |
| **本專案 figprompt** | **prompt** | **主打程式碼目標（SVG/TikZ/matplotlib，交給 Codex），也支援影像模型；內建 style-guide 與 self-critique** |

## 安裝

技能就是一個資料夾，丟到 Claude Code 的 skills 目錄即可。

### 方法 A — 直接 clone 到個人 skills（全域可用）

```bash
git clone https://github.com/rlongdragon/paperbanana-figprompt.git
cp -r paperbanana-figprompt/skills/figprompt ~/.claude/skills/figprompt
```

### 方法 B — 只放進單一專案

```bash
mkdir -p .claude/skills
cp -r paperbanana-figprompt/skills/figprompt .claude/skills/figprompt
```

### 驗證

重開 Claude Code，輸入 `/figprompt` 應該就會出現。

## 使用

觸發詞：`/figprompt`、"figure prompt"、"paper diagram prompt"、"幫我生圖表提示詞"。

給它兩樣東西：

1. **內容** — 方法段落文字，或條列筆記；若是資料圖，給原始數據。
2. **視覺意圖** — 圖說一句話，說明這張圖要傳達什麼。

其餘（領域、輸出格式、參考圖）它會自己推論並說明，除非缺內容或 caption 才會反問。

產物：3–5 行說明（選的隱喻、配色、假設）+ 一個 fenced code block（完整 prompt）。把 code block 複製走即可。

## 授權

Apache License 2.0。見 [`LICENSE`](LICENSE)。
