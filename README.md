## 🚀 Key Features

### 1. **Advanced Scoring Engine**
Our algorithm doesn't just count commits; it evaluates:
- **Complexity Factor:** Diversity of languages and repository depth.
- **Reliability Factor:** Consistency of contributions and commit streaks.
- **Community Impact:** Pull Request frequency and issue resolution.
- **Trust Badges:** Automatic tiering from **AAA** (Elite) to **C** (Entry).

### 2. **Cyber-Command CLI**
A high-end terminal interface providing:
- **ASCII Visualizations:** Beautiful tables and progress bars.
- **Growth Tracking:** Compares current scan with historical data stored locally.
- **Trajectory Indicators:** Shows if a developer is *Ascending, Stable, or Descending*.

### 3. **Smart Learning Paths**
Integrates with **Exercism** and **FullStackOpen** to provide tailored recommendations based on detected skill gaps.

---

## 🛠 Installation & Usage

### Prerequisites
- Node.js (v18 or higher)
- A GitHub Personal Access Token

### Setup
1. **Clone and Install:**
   ```bash
   git clone [https://github.com/eslamabdelmogood/Developer_DNA.git](https://github.com/eslamabdelmogood/Developer_DNA.git)
   cd Developer_DNA
   npm install
Set Environment Variable:

Bash
export GITHUB_TOKEN=your_token_here
Running the Analysis
To analyze a developer and generate the mandatory skills.json:

Bash
npm run dna -- [github_username]
To view the leaderboard of all scanned developers:

Bash
# This uses the local JSON persistence layer
npm run dna -- --leaderboard
📊 Technical Architecture
Language: TypeScript

Persistence: Local JSON Data-Store (No external DB setup required for judges)

UI/CLI: Chalk, CLI-Table3, Commander

Integration: GitHub GraphQL API v4

📁 Output (Topcoder Requirement)
After every run, a skills.json is generated in the root directory, containing:

Top 5 Skills with proficiency levels.

Collaboration metrics.

Targeted learning recommendations.

Developed with ❤️ for the Topcoder Community.
