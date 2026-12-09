# Project data

Place the data needed to reproduce the project analysis in this directory when
file size, licensing, and privacy requirements allow it.

For any data that cannot be committed, document:

- the original provider and source URL;
- the date and method of access;
- the exact files or records used; and
- the steps needed to recreate the analytic data.

Do not commit private, restricted, or confidential data.

# Additional Data Sources

Atlantic Division Placement and Win Percentage:
 * Source: Basketball Reference (basketball-reference.com)
 * URLs:
   * 2021: https://www.basketball-reference.com/leagues/NBA_2021_standings_by_date_atlantic_division.html
   * 2022: https://www.basketball-reference.com/leagues/NBA_2022_standings_by_date_atlantic_division.html
   * 2023: https://www.basketball-reference.com/leagues/NBA_2023_standings_by_date_atlantic_division.html
   * 2024: https://www.basketball-reference.com/leagues/NBA_2024_standings_by_date_atlantic_division.html  
 * Date of Access: November 21st, 2026
 * Method of Access: Visiting Basketball Reference's Website
 * Records Used: Win/Loss Record of each Atlantic Division Team
 * Recreation Steps:
   * Find the end-of-season placement of each team at the bottom row of each table; use these to manually determine placement (by number of wins) and win proportion ((# of Wins / # of Team Games) * 100)
   * Create a dictionary that map divisions placement and win proportion to each team and season, labelling them "DIV_RANK" and "WIN_PCT" respectively
   * One-hot encode these values into the crosstab table containing shot distributions, matching them to their appropriate teams and seasons. 
