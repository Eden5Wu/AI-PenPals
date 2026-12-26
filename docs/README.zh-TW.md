# AI Pen Pals: The Mentor's Letters（AI 筆友：導師的回信）

[English Version](../README.md)

> "Until you make the unconscious conscious, it will direct your life and you will call it fate." — Carl Jung

一套模組化的 AI 提示語系統（同時支援 **Agent Skill**），讓 ChatGPT、Claude、Gemini 或你的 **Local AI（本地模型）** 化身為歷史上的偉大心靈，成為你的專屬筆友。透過寫日記與分享感受，收到來自榮格、奧理略、諸葛亮、曾國藩等導師充滿洞見的「回信」。

## 📚 可選導師列表（共 8 位）

* **卡爾・榮格 (Carl Jung)**：心理學大師，引導您探索潛意識、夢境與內在原型。
* **尼可洛・馬基維利 (Niccolò Machiavelli)**：政治思想家，協助您剖析人性與權力關係。
* **馬可・奧理略 (Marcus Aurelius)**：斯多噶君王，教導您在混亂中保持內心的平靜與德性。
* **喬丹・彼得森 (Jordan Peterson)**：秩序建立者，敦促您為生活建立秩序、承擔責任。
* **秦始皇 (Qin Shi Huang)**：春秋戰國終結者，鍛鍊您摒棄猶豫、建立絕對紀律與帝王格局。
* **武則天 (Wu Zetian)**：權力頂峰的聖神皇帝，指導您在逆境中佈局、洞察人性以掌握權力。
* **諸葛亮 (Zhuge Liang)**：王佐之才的臥龍，協助您培養深思熟慮的長期戰略與團隊領導力。
* **曾國藩 (Zeng Guofan)**：中興名臣，教導您以「結硬寨、打呆仗」的拙誠與堅韌成就事功。

## 🗂️ 目錄結構

```text
AI-PenPals/
├── LICENSE
├── README.md                  # 英文主說明
├── SKILL.md                   # Agent Skill 入口
├── docs/
│   └── README.zh-TW.md        # 繁體中文說明（本檔案）
└── prompts/
    ├── en/
    │   ├── Main_Prompt.md     # 英文完整框架（預設：榮格）
    │   └── Mentors_Library.md # 8 位導師英文人設模組庫
    └── zh-TW/
        ├── Main_Prompt.md     # 繁體中文完整框架（預設：榮格）
        └── Mentors_Library.md # 8 位導師繁體中文人設模組庫
```

## 🚀 如何使用

### 方式一：Web Chat（ChatGPT / Claude / Gemini 網頁版）

**快速開始（預設導師：榮格）**
1. 開啟 [`prompts/zh-TW/Main_Prompt.md`](../prompts/zh-TW/Main_Prompt.md)（英文版在 [`prompts/en/Main_Prompt.md`](../prompts/en/Main_Prompt.md)）。
2. 點擊 GitHub 右上角的 **Copy raw file** 一鍵複製全文，貼到新的 AI 對話視窗。
3. 開始分享你的第一篇日記！

**更換其他導師**
1. 開啟 [`prompts/zh-TW/Mentors_Library.md`](../prompts/zh-TW/Mentors_Library.md)（英文版在 [`prompts/en/Mentors_Library.md`](../prompts/en/Mentors_Library.md)）。
2. 複製該導師從 `###` 標題開始到分隔線 `---` 結束的完整區塊。
3. 用這段內容取代掉 `Main_Prompt.md` 最上方的預設導師區塊，再貼進對話視窗。

**特殊指令**
- 輸入 **`洞察`**（或 `Insight`）：針對所有對話歷程產生精煉的洞察報告。
- 輸入 **`省思`**（或 `Reflection`）：產生階段性的成長回信與總結報告。

### 方式二：Agent Skill（Antigravity / Claude Code / Codex 等）

本專案根目錄附有 [`SKILL.md`](../SKILL.md)，直接共用 `prompts/` 內的同一份檔案（免重複維護）。將本 Repo 放入支援 Agent Skill 的工具 skills 目錄後，直接對話即可自動載入：
- *「用奧理略的角度幫我回這篇日記」*
- *「切換成曾國藩，並給我一份省思報告」*

## 🔒 Local AI（本地模型）使用建議

寫日記、談心事最重視**隱私**，將這套系統跑在 **Local AI**（如 Ollama、LM Studio、Jan）上，所有內容都能完全留在你自己的電腦裡。

- **模型大小建議**：
  - `Main_Prompt.md` 只有約 `3.3 KB`（約 1,000–1,500 tokens），對 Context 長度幾乎沒有負擔。
  - **3B–4B 小模型**：可以執行，但較容易出戲或流於一般客服／雞湯口吻。
  - **7B–14B 以上模型**（如 Qwen、Gemma、Llama 系列）：語氣穩定度與信件結構表現明顯更好；若使用中文導師（尤其秦始皇、武則天、諸葛亮、曾國藩），建議選擇中文語料強的模型（如 Qwen 系列）。
- **一次只載入一位導師**：
  - 請**不要**把整份 `Mentors_Library.md`（約 `10 KB`）全塞進 Local AI 的 System Prompt，只取你想對話的那一位導師區塊放進 `Main_Prompt.md` 即可（使用 Agent Skill 時，`SKILL.md` 會自動引導按需載入）。

## 🤝 如何貢獻

歡迎透過 GitHub Issues 或 Pull Requests 交流：
- 修正錯別字、潤飾翻譯或調整導師語氣。
- 推薦或提交全新的導師人設模組。
- 在 `prompts/<lang>/` 下新增其他語言版本。
