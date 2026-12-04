# Word Ladder Duel (单词阶梯对决)

A self-contained, zero-dependency browser word puzzle game built inside a single `index.html` file. Double-click `index.html` to play completely offline on desktop or mobile, with full Light and Dark theme support, a built-in dictionary of **7,600+ common 3–6 letter English words** paired with concise Chinese definitions, and automatic **BFS (Breadth-First Search)** optimal-path verification at startup.

---

## Game Rules

- **Objective:** Transform a **Start Word** into an equal-length **Target Word** (3 to 6 letters) step by step—for example: `COLD → CORD → WORD → WARD → WARM`.
- **Valid Moves:**
  1. Change **exactly one letter** per turn (changed letters are highlighted on every rung of the ladder).
  2. Every intermediate word must be a **real English word** present in the built-in dictionary (its Chinese meaning is displayed alongside it).
  3. You **cannot repeat** any word already used in the current round.
- **Game Modes:**
  - **Duel Mode (对决模式):** Race head-to-head against a computer opponent on the exact same puzzle. The AI waits until you make your **first move**, then advances roughly **once every 4 seconds**. Whoever reaches the target word first wins! Each Duel match also grants you one **Mischief Card (捣蛋卡)**—usable once per match to break the rule and change **two letters** in a single turn.
  - **Campaign Mode (闯关模式):** 10 hand-crafted levels with steadily rising difficulty, starting from Level 1 (`CAT → DOG`) and culminating in Level 10 (`FLOUR → BREAD`).
  - **Free Practice (自由练习):** Draw random puzzles across 3–6 letter word lengths with no time limit or opponent pressure.
- **Scoring & Progression:**
  - **Optimal Streak (连对加成):** Whenever your move strictly reduces the shortest remaining distance to the target word, your combo streak increases with bonus points and visual feedback.
  - **1–3 Star Rating:** Awarded upon victory based on how close your total steps are to the BFS-computed optimal step count (`≤ 0` extra steps = `★★★`, `1–2` extra steps = `★★☆`, `≥ 3` extra steps = `★☆☆`).

---

## Controls & How to Play

- **Method 1 — Click a Letter Tile:** Click or tap any uppercase letter tile in the active word to select that slot (or use `←` / `→` arrow keys), then press `A–Z` on your physical keyboard or tap a letter on the built-in on-screen QWERTY pad to replace it.
- **Method 2 — Type the Full Word:** Enter the entire next word directly into the text input box and press `Enter` or click **提交 (Submit)**.
- **Mischief Card (Duel Mode Only):** Click the **🃏 捣蛋卡** button to activate 2-letter jump mode for the current turn, then edit two letter tiles (or type a word differing by two letters) to leap ahead.
- **Helper Actions:**
  - **↩ 撤销 (Undo):** Step back to your previous word and restore your prior state.
  - **💡 提示 (Hint):** Runs live BFS from your current word (avoiding visited words) to reveal the optimal next step and highlight which letter slot to change.
  - **📖 看答案 (Show Answer):** Displays a complete optimal word ladder with Chinese definitions, with an option to demonstrate it on the board.
  - **🔄 重来 (Restart) & ☀️/🌙 Theme Toggle:** Restart the current puzzle anytime or switch between Light and Dark modes in the top-right corner.

---

## Why the Wordplay Core Works

At its heart, a word ladder turns vocabulary into an invisible maze where tiny spelling tweaks bridge huge conceptual distances—turning `COLD` into `WARM` or baking `FLOUR` into `BREAD` one letter at a time. That tension between a tight local constraint (changing just a single character while keeping the result a real word) and a distant global goal creates a steady rhythm of micro-discoveries: vowels act as secret pivot points, familiar words suddenly reveal unexpected neighbors, and dead ends force you to rethink syllable structure on the fly. Pairing this classic Lewis Carroll puzzle with live Chinese definitions, an optimal-path combo meter, a 4-second AI pace car, and a once-per-duel two-letter Mischief Card transforms quiet lexical contemplation into a crisp, high-agency race where every letter swap feels like a clever tactical shortcut.
