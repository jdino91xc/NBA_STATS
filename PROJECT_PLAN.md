# NBA Stats Analysis Project Plan

**Project Goal**: Analyze NBA player game logs to identify consistency and predict next-game performance for points, rebounds, and assists.

**Focus Metrics**: 
- Points (PTS)
- Rebounds (REB) 
- Assists (AST)
- Coefficient of Variation (CV) as consistency measure

---

## Phase 1: Project Setup & Infrastructure
- [x] Initialize uv project (`uv init`)
- [x] Create virtual environment with uv
- [x] Initialize git repository
- [x] Create remote repository on GitHub
- [x] Set up .gitignore for Python projects
- [x] Define project folder structure
- [x] Install initial dependencies: nba_api, pandas, numpy, scikit-learn

**Commands to Learn**:
- `uv init` - Initialize project with pyproject.toml
- `uv venv` - Create virtual environment (though uv manages this automatically)
- `uv add <package>` - Add dependencies to project
- `git init`, `git add`, `git commit`, `git remote add origin`, `git push`

**Git Commands You Already Ran (What They Mean)**:
- `git init`: Turns the current folder into a Git repository by creating `.git/`.
- `git add .`: Stages your current file changes so they are included in the next commit.
- `git commit -m "..."`: Saves a snapshot of the staged changes in local history.
- `git remote add origin <url>`: Connects your local repository to your GitHub repository URL.
- `git branch -M main`: Renames your local branch to `main` (or forces that name).
- `git push -u origin main`: Uploads local `main` to GitHub and sets upstream tracking.
- `main...origin/main` in status output: Your local `main` and GitHub `main` are connected and currently in sync.

---

## Phase 2: Data Collection & Exploration
- [x] Explore nba_api documentation and examples
- [ ] Test API with single player game log
- [x] Understand PlayerGameLog endpoint and parameters
- [ ] Get list of all active NBA players for current season
- [ ] Pull full season game logs for all players
- [ ] Examine data structure and available fields
- [ ] Decide on data storage format (CSV, SQLite, or Parquet)
- [ ] Create data loading/saving functions

**Key Learning**:
- `nba_api.stats.endpoints.playergamelog.PlayerGameLog`
- `nba_api.stats.static.players` for player info
- Season ID format (e.g., "2025-26" for current season)
- pandas DataFrames for data manipulation

**Phase 2 Kickoff Notes (Completed)**:
- `PlayerGameLog` required parameters: `PlayerID`, `Season`, `SeasonType`.
- Useful optional filters: `DateFrom`, `DateTo`, `LeagueID`.
- Primary output fields include your focus stats: `PTS`, `REB`, `AST`.
- Suggested first pull target: `Season="2025-26"`, `SeasonType="Regular Season"`.
- Suggested first storage format for learning/debugging: CSV (can migrate to SQLite/Parquet later).

---

## Phase 3: Data Storage & Management
- [ ] Design database schema or file structure
- [ ] Implement initial full data download
- [ ] Create data validation checks
- [ ] Handle missing data or incomplete games
- [ ] Build incremental update logic (check for new games only)
- [ ] Test update logic with different scenarios

**Design Decisions**:
- Where to store data? (`data/` folder)
- Single file vs. file per player?
- How to track "last updated" timestamp?
- How to handle duplicate entries?

---

## Phase 4: Statistical Analysis
- [ ] Calculate per-player season statistics (mean PTS, REB, AST)
- [ ] Calculate standard deviation for each stat
- [ ] Calculate coefficient of variation (CV = std/mean)
- [ ] Create rolling statistics (last 5, 10, 15 games)
- [ ] Identify most consistent players (lowest CV)
- [ ] Identify volatile players (highest CV)
- [ ] Create player consistency rankings
- [ ] Export analysis results

**Statistical Concepts**:
- Mean: Average performance
- Standard Deviation: Spread of performance
- Coefficient of Variation: Relative variability (CV = σ/μ)
- Lower CV = more consistent performance

---

## Phase 5: Predictive Modeling
- [ ] Define features for prediction model
  - Recent game averages (last 3, 5, 10 games)
  - Season average
  - Trend (improving/declining)
  - Home vs. away
  - Days of rest
- [ ] Prepare training dataset
- [ ] Split data chronologically (train on older games, test on recent)
- [ ] Build simple linear regression model
- [ ] Build separate models for PTS, REB, AST
- [ ] Evaluate model performance (RMSE, MAE, R²)
- [ ] Test predictions against actual results
- [ ] Refine model based on errors

**Key Concepts**:
- Feature engineering: transforming raw data into predictive inputs
- Train/test split: don't train and test on same data
- sklearn.linear_model.LinearRegression
- Model evaluation metrics

---

## Phase 6: Automation
- [ ] Create standalone script for daily updates
- [ ] Add logging to track script execution
- [ ] Implement error handling (API failures, network issues)
- [ ] Set up Windows Task Scheduler
- [ ] Configure schedule (run nightly, e.g., 2 AM)
- [ ] Test automation manually
- [ ] Monitor for several days to ensure reliability

**Scheduling Options**:
- Windows Task Scheduler (native, reliable)
- Python `schedule` library (requires always-running process)
- Alternative: Manual runs until automation is needed

---

## Phase 7: Enhancements (Optional/Future)
- [ ] Add data visualization (matplotlib/seaborn)
- [ ] Create dashboard or report
- [ ] Export predictions to CSV for easy viewing
- [ ] Add opponent analysis (defensive ratings)
- [ ] Consider more advanced models (Random Forest, XGBoost)
- [ ] Build web interface (Flask/Streamlit)
- [ ] Add injury/trade tracking
- [ ] Historical trend analysis

---

## Project Structure (Proposed)
```
NBA_stats/
├── .git/
├── .venv/                    # Virtual environment (auto-managed by uv)
├── data/                     # Raw and processed data
│   ├── raw/                  # Original API responses
│   └── processed/            # Cleaned, merged data
├── src/                      # Source code
│   ├── data_collection.py    # API interaction
│   ├── data_processing.py    # Data cleaning, storage
│   ├── analysis.py           # Statistical calculations
│   └── modeling.py           # Prediction models
├── scripts/                  # Standalone executable scripts
│   └── daily_update.py       # Automation script
├── notebooks/                # Jupyter notebooks for exploration
├── tests/                    # Unit tests (future)
├── .gitignore
├── pyproject.toml            # uv project config
├── README.md
└── PROJECT_PLAN.md           # This file!
```

---

## Current Status
**Phase**: Phase 2 - Data Collection & Exploration
**Next Steps**: 
1. Run first single-player game-log test pull for `2025-26` Regular Season
2. Verify output columns and confirm `PTS`, `REB`, `AST` quality
3. Pull active player list and estimate full-season request volume
4. Lock in CSV schema for raw and processed data files

---

## Notes & Learnings
*(Add notes as you work through the project)*

- 2026-03-15: Phase 1 setup complete (uv, virtual environment, dependencies, GitHub remote, initial push).
- Git mental model: working directory -> staging area (`git add`) -> local history (`git commit`) -> remote history (`git push`).
- 2026-03-15: Phase 2 started. Reviewed `PlayerGameLog` docs and confirmed required params and relevant fields for PTS/REB/AST analysis.

---

## Resources
- nba_api documentation: https://github.com/swar/nba_api
- pandas documentation: https://pandas.pydata.org/docs/
- scikit-learn regression: https://scikit-learn.org/stable/modules/linear_model.html
- uv documentation: https://docs.astral.sh/uv/
