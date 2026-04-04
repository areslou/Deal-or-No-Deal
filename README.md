# 💼 Deal or No Deal — OS Processes Edition
### Game Host Instructions

---

## Overview

A team-based quiz game covering **OS Process concepts** across 26 briefcases. Teams take turns picking briefcases and answering questions to earn points. Every 5th case a team answers, the Banker calls with a high-stakes double-or-nothing challenge. The team with the most points at the end wins.

---

## Setup

1. Open `deal-or-no-deal.html` in a browser (full-screen recommended — press **F11**).
2. Click **▶ START GAME** on the title screen.
3. On the **Team Setup** screen:
   - Use the **−/+** buttons to set the number of teams (2–8).
   - Enter each team's name.
   - Click **▶ BEGIN** to start.

---

## How to Play

### Each Round

1. **The active team** (shown in the header banner) picks any available briefcase from the board.
2. The **question screen** appears. The host reads the question aloud.
3. The team has **30 seconds** to discuss and give their answer (the on-screen timer counts down automatically).
4. The host clicks **✅ Reveal Answer** when time is up or the team has responded.
5. The host reads the correct answer aloud, then judges:

| Result | Button | Effect |
|--------|--------|--------|
| Correct | **✅ DEAL!** | Team earns the case's point value. Case turns green. |
| Wrong | **❌ NO DEAL!** | No points awarded. Case is eliminated (turns red). |

6. **The next team's turn begins** — regardless of whether the answer was correct or wrong.

---

## Scoring

- Each briefcase has a **point value** shown on the board (1, 2, 3, or 5 pts).
- Points are **automatically added** to the active team's score on a DEAL.
- The score strip below the header always shows all teams' current standings.

| Points | Cases |
|--------|-------|
| 1 pt | 1, 3, 5, 8, 11, 15, 17, 20, 23 |
| 2 pts | 2, 6, 10, 13, 18, 21, 25 |
| 3 pts | 4, 9, 14, 19, 24 |
| 5 pts | 7, 12, 16, 22, 26 |

---

## 🔥 Streak Bonus

- Each team tracks its own **individual streak** — three small pips visible inside their score pill on the board.
- If a team answers **3 briefcases correctly in a row** (their own turns, not other teams'), they earn a **+3 point bonus** and a special streak screen fires.
- The streak resets to 0 on a wrong answer, after a bonus is awarded, or after a Banker round.

---

## 🏦 The Banker's Call (5th Case)

After a team has answered their **5th briefcase** (correct or wrong), the Banker interrupts before the turn passes. The team faces a choice:

### 🎲 Take the Risk
- A **hard question** is drawn from the Banker's pool (45 seconds, no hints).
- **Correct** → the team's current score is **doubled**.
- **Wrong** → the team's score is **reset to 0**.

### 🛡️ Play It Safe
- The team keeps their current points and the turn passes normally. No risk, no reward.

> Each team only receives the Banker's call **once per game**. The Banker's hard questions rotate through a pool of 7 and don't repeat until the pool is exhausted.

---

## Host Controls

| Button | Location | What it does |
|--------|----------|-------------|
| **✏️ Edit Scores** | Board footer | Manually adjust any team's score or rename teams mid-game |
| **🔄 Reset Game** | Board footer | Clears all answered cases and scores (keeps team names) |
| **← Back to Board** | Question screen | Returns to the board without answering — case stays available |

---

## Tips for Hosts

- **Project on a big screen** so all teams can see the board, scores, and timer.
- Use the **30-second timer** strictly — it adds pressure and keeps the pace up.
- For **5-point cases**, consider requiring teams to elaborate for full credit.
- The **Banker's call** is the biggest swing in the game — build up the drama before the team decides.
- The **streak bonus** rewards consistency — point it out when a team is on a run.
- Game progress **auto-saves** in the browser, so a refresh won't lose state.

---

## Topics Covered

| Cases | Topics |
|-------|--------|
| 1–5 | Process concept, memory layout, program vs. process, process states |
| 6–10 | PCB, threads, scheduling, context switching |
| 11–16 | Process creation (fork/exec), process trees, termination, zombie/orphan |
| 17–19 | Mobile OS — iOS & Android |
| 20–22 | IPC — shared memory & message passing |
| 23–24 | Chrome multiprocess architecture |
| 25–26 | Stack vs. heap, program/process relationship |

---

*Good luck, and may the best process win!*