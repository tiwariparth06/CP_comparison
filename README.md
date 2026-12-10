# CF // VERSUS — Codeforces Competitive Arena & Multi-Account Tracker

**CF // VERSUS** is a real-time, dark-mode competitive programming analytics suite built on top of the official Codeforces Public API. Compare two coders head-to-head with tug-of-war power meters, or benchmark unlimited Codeforces accounts across contest ratings and cumulative end-of-day problem-solving trajectories.

🔗 **Live Site:** https://cpcomparison.vercel.app

## ✨ Key Features

### 1. ⚔️ 1v1 Versus Meter
* **Head-to-Head Profile Cards:** Displays official Codeforces rank colors (Newbie through Legendary Grandmaster), avatars, organizations, current rating, peak rating, and contribution scores.
* **Tug-of-War Power Gauge & Category Crowns:** Compares competitors across 7 core metrics—*Current Rating*, *Peak Max Rating*, *Unique Problems Solved*, *Contests Participated*, *Average Solved Difficulty*, *Hardest Problem Solved*, and *First-Try AC Rate (%)*—to calculate an overall dominance score.
* **4 Interactive Charts:**
  * **Contest Rating Trajectory:** Overlay of historical rating changes with contest rank and delta tooltips.
  * **Cumulative Problems Solved (EOD):** Synchronized end-of-day (`23:59:59 UTC`) step chart with `3M`, `6M`, `1Y`, `3Y`, and `ALL` range filters and live lead-gap calculations.
  * **Solved Volume by Problem Rating:** Grouped distribution from `800` to `2600+`.
  * **Core Algorithmic Strengths:** Radar chart comparing problem counts across `dp`, `greedy`, `math`, `data structures`, `graphs`, `trees`, `binary search`, and `constructive algorithms`.

### 2. 📈 Multi-Account Rating Arena (Unlimited Handles)
* Plot **unlimited Codeforces handles** simultaneously with distinct auto-generated colors and click-to-toggle line visibility.
* Toggleable **Codeforces Rank Background Bands** and time-range zoom (`6M`, `1Y`, `3Y`, `ALL`).
* **Active Roster Leaderboard:** Automatically ranks loaded accounts by current rating alongside peak rating, total contests, biggest single-round gain, and best contest rank.

### 3. ✅ Multi-Account Problems Solved Arena (Unlimited Handles)
* Track cumulative unique accepted problems at end-of-day across **unlimited accounts**.
* Switch between **Stepped EOD** and **Smooth Curve** rendering modes, filter by timeframe (`3M`, `6M`, `1Y`, `3Y`, `ALL`), or click **Sync from Rating Tab** to import your existing roster in one click.
* **Problem-Solving Leaderboard:** Ranks competitors by total unique solved volume, average difficulty, hardest solved problem, best single-day grind, and first-try AC percentage.

## 🛠️ Tech Stack
* **Frontend:** Semantic HTML5, Vanilla JavaScript (ES6+), [Tailwind CSS](https://tailwindcss.com/) (CDN)
* **Data Visualization:** [Chart.js](https://www.chartjs.org/) + `chartjs-adapter-date-fns`
* **Icons & Typography:** [Lucide Icons](https://lucide.dev/), Inter & JetBrains Mono
* **API & Rate-Limit Protection:** Official Codeforces REST API (`user.info`, `user.rating`, `user.status`) with client-side response caching and sequential request throttling.

## 🚀 Local Setup & Deployment
```bash
git clone [https://github.com/tiwariparth06/CP_comparison.git](https://github.com/tiwariparth06/CP_comparison.git)
cd CP_comparison
open index.html
