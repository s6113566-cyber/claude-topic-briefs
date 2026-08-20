# claude-topic-briefs

多主題工作區的 AI 上下文交接系統。兩個 Claude Code skills ＋ 一個簡單慣例，讓每個新視窗（新 session）快速接手一個主題，不吃進其他主題的雜訊，交接檔也不會越長越肥。

**English**: A topic-brief handoff system for Claude Code. `/catchup` lets a fresh session pick up one topic by reading only that topic's BRIEF file; `/handoff` distills the session's decisions back into the BRIEF (≤100 lines, no transcripts, no secrets) so the next session continues seamlessly.

## 解決什麼問題

一個工作區裡同時有很多主題（課程、社群、行銷……），每次開新視窗：

- 什麼都不給 → AI 從零開始，一直重複解釋
- 貼舊對話 → 雜訊爆炸，token 浪費
- 全塞進 CLAUDE.md → 每個視窗都吃到所有主題，又貴又干擾

這套系統的做法：**根目錄 CLAUDE.md 只放小地圖，每個主題資料夾放一份 ≤100 行的 BRIEF.md 交接檔。** 開場只讀一份，收工蒸餾回去。

## 安裝（三選一）

**方法一：Claude Code plugin（推薦，一行安裝）**

```
/plugin marketplace add s6113566-cyber/claude-topic-briefs
/plugin install briefs@diao-skills
```

安裝後指令為 `/briefs:catchup` 與 `/briefs:handoff`。

**方法二：手動複製（裝完指令最短）**

```bash
git clone https://github.com/s6113566-cyber/claude-topic-briefs.git
cp -r claude-topic-briefs/skills/* ~/.claude/skills/        # 個人安裝：這台機器所有專案可用
# 或裝進單一專案：
cp -r claude-topic-briefs/skills/* your-project/.claude/skills/
```

安裝後指令為 `/catchup` 與 `/handoff`。

**方法三：skills.sh 安裝器（第三方）**

```bash
npx skills@latest add s6113566-cyber/claude-topic-briefs
```

## 使用方法（三步）

1. **第一次設定**：把 `templates/CLAUDE.md.example` 複製到工作區根目錄改名 `CLAUDE.md`，照著填（保持 60 行以內）。
2. **開新視窗時**：`/catchup 社群經營` — AI 只讀那個主題的 BRIEF，5 行回報它懂了什麼。主題不存在會自動建資料夾＋BRIEF。
3. **收工前**：`/handoff` — AI 把本次的決定、現況、下一步蒸餾回 BRIEF（≤100 行、不含機密、過時內容直接刪）。

## 目錄結構

```
skills/            ← 手動安裝用（canonical 版本）
  catchup/SKILL.md
  handoff/SKILL.md
plugins/briefs/    ← plugin 安裝用（內容相同）
templates/
  CLAUDE.md.example  ← 工作區根目錄 CLAUDE.md 起手式
```

## 相容性

- **Claude Code**（CLI／桌面版／IDE）：完整支援。
- **claude.ai 網頁版**：把 SKILL.md 裡的 `argument-hint` 行刪掉後即可打包上傳（網頁版只接受 Agent Skills 規格的 6 個欄位）。

## License

MIT
