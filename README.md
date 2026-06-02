# eFootball League Tournament 🎮

A comprehensive round-robin league format competition management system for 8-player eFootball tournaments.

## Tournament Details

- **Format**: Round-robin (single leg)
- **Players**: 8
- **Total Matches**: 28 (each player plays 7 matches)
- **Scoring**: 3 points for win, 1 point for draw, 0 for loss
- **Tiebreakers**: Goal Difference → Goals Scored

## Files

### 📊 `LEAGUE_STANDINGS.csv`
Final league table with:
- Player/Team names
- Matches Played, Wins, Draws, Losses
- Goals For (GF), Goals Against (GA)
- Goal Difference (GD)
- Points
- Position

### 📋 `FIXTURES_SCHEDULE.csv`
Complete round-robin fixture schedule with:
- Match number
- Round
- Player 1 vs Player 2
- Match date/time (editable)
- Status (Pending/Completed)

### 📝 `MATCH_RESULTS.csv`
Match result entries:
- Match ID
- Player 1
- Player 2
- Score (Player 1 Goals - Player 2 Goals)
- Date Played
- Notes

### 📈 `PLAYER_STATS.csv`
Individual player statistics:
- Player name
- Games Played
- Wins
- Draws
- Losses
- Goals Scored
- Goals Conceded
- Goal Difference
- Points
- Position

## How to Use

### Step 1: Setup in Google Sheets
1. Go to [Google Sheets](https://sheets.google.com)
2. Create a new spreadsheet
3. Copy and paste the contents from each `.csv` file into separate sheets
4. Name the sheets accordingly

### Step 2: Add Your Players
Edit the `LEAGUE_STANDINGS` sheet and replace player names:
- Column A: Player 1, Player 2, ..., Player 8

### Step 3: Add Match Results
After each match, update `MATCH_RESULTS`:
- Enter the match ID
- Enter both player names
- Enter the score (e.g., "2-1" for 2 goals to 1)

### Step 4: Watch Standings Update
The `LEAGUE_STANDINGS` sheet will auto-calculate:
- Win/Draw/Loss records
- Goals For and Goals Against
- Goal Difference
- Points
- Final Position

## Formulas Used

### Points Calculation
- **Win**: 3 points
- **Draw**: 1 point
- **Loss**: 0 points

### Goal Difference
`GF - GA`

### Standings Sorting
1. Points (descending)
2. Goal Difference (descending)
3. Goals Scored (descending)

## Example Tournament

**Players:**
1. Player 1
2. Player 2
3. Player 3
4. Player 4
5. Player 5
6. Player 6
7. Player 7
8. Player 8

**Match Example:**
- Player 1 vs Player 2: 2-1 (Player 1 wins)
- Player 1 gets 3 points, GF +2, GA +1
- Player 2 gets 0 points, GF +1, GA +2

## Tips

- Use consistent player naming throughout all sheets
- Update results as soon as matches are completed
- Use the FIXTURES_SCHEDULE to plan your tournament calendar
- Share the link with all participants to keep them updated

## Need Help?

Refer to the SETUP_INSTRUCTIONS.md for detailed Google Sheets configuration guide!
