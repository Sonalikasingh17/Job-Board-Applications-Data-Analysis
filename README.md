# Job Board Applications Analysis

## Project overview
This project analyses a fictional job-board dataset containing applications made between July and September 2026. It answers three questions about hiring sources, application completion and first-reply times.

## Files
- `job_board_analysis.ipynb` — the notebook with data checks, cleaning, calculations and chart code.
- `job-board-applications.csv` — the original dataset supplied for the assignment.
- `paid_vs_unpaid_response.png` — a chart comparing response times and the share of applications with no recorded reply.
- `manager_note.txt` — a short summary for the manager.
- `requirements.txt` — Python packages needed to run the notebook.

## How to run
1. Download or clone this folder.
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `job_board_analysis.ipynb` in Jupyter Notebook, JupyterLab or VS Code.
4. Keep the CSV in the same folder as the notebook.
5. Run the notebook cells from top to bottom.

## Cleaning decisions
- Removed 6 repeated application IDs. The repeated records were exact duplicates.
- Standardised work-mode text (including `On-site` to `on_site`) and lower-case category/outcome text.
- Replaced 15 missing source values with `unknown`; no source was guessed.
- Kept blank `days_to_first_reply` values blank and counted them as applications with no recorded reply.
- Did not fill missing reply times with an average.

## Main results
- Referral was the strongest overall source by hire rate: 10.74 hires per 100 applications. The strongest source varied by role category.
- The shortlist rate was 48.39% for applicants completing all four steps and 9.28% for applicants completing fewer than four steps, a 39.10 percentage-point difference.
- Median first reply was 3 days for paid roles and 7 days for unpaid roles. The no-recorded-reply shares were 13.08% and 29.61%, respectively.

## Important limitations
The dataset is fictional and covers only three months. Fifteen applications have an unknown source. Blank reply times may mean no reply had arrived by the extract date, rather than a confirmed permanent non-response. Some role/source groups are small, so their rates are unstable. These results show patterns, not proof of cause and effect.
