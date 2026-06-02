# 🎮 eFootball League Tournament - Google Sheets Setup Guide

## Quick Start (5 minutes)

### Step 1: Create a New Google Sheet
1. Go to [sheets.google.com](https://sheets.google.com)
2. Click **"+ Create"** → **"Blank Spreadsheet"**
3. Name it: **"eFootball League Tournament"**

### Step 2: Create Sheets
Create 4 sheets with these names (right-click sheet tabs at bottom):
1. **Standings**
2. **Fixtures**
3. **Results**
4. **Player Stats**

### Step 3: Import Data

#### For each CSV file from the repository:
1. Download the CSV file (or copy the content)
2. In Google Sheets, go to your sheet tab
3. **Copy-paste** the data from each CSV
4. Headers go in row 1

---

## Sheet Setup Details

### Sheet 1: **Standings** (Auto-calculates from Results)

**Headers (Row 1):**
```
Position | Player Name | MP | W | D | L | GF | GA | GD | Points
```

**Setup:**
- Column A: Position (1-8)
- Column B: Player names (replace "Player 1" etc. with actual names)
- Columns C-J: Will auto-calculate from Results sheet

**Formulas to Add** (copy for rows 2-9):

**C2 - Matches Played:**
```
=COUNTIFS(Results!$B$2:$B$99,B2)+COUNTIFS(Results!$C$2:$C$99,B2)
```

**D2 - Wins:**
```
=SUMPRODUCT((Results!$B$2:$B$99=B2)*(Results!$D$2:$D$99>Results!$E$2:$E$99))+SUMPRODUCT((Results!$C$2:$C$99=B2)*(Results!$E$2:$E$99>Results!$D$2:$D$99))
```

**E2 - Draws:**
```
=SUMPRODUCT((Results!$B$2:$B$99=B2)*(Results!$D$2:$D$99=Results!$E$2:$E$99))+SUMPRODUCT((Results!$C$2:$C$99=B2)*(Results!$D$2:$D$99=Results!$E$2:$E$99))
```

**F2 - Losses:**
```
=SUMPRODUCT((Results!$B$2:$B$99=B2)*(Results!$D$2:$D$99<Results!$E$2:$E$99))+SUMPRODUCT((Results!$C$2:$C$99=B2)*(Results!$E$2:$E$99<Results!$D$2:$D$99))
```

**G2 - Goals For (GF):**
```
=SUMIF(Results!$B$2:$B$99,B2,Results!$D$2:$D$99)+SUMIF(Results!$C$2:$C$99,B2,Results!$E$2:$E$99)
```

**H2 - Goals Against (GA):**
```
=SUMIF(Results!$B$2:$B$99,B2,Results!$E$2:$E$99)+SUMIF(Results!$C$2:$C$99,B2,Results!$D$2:$D$99)
```

**I2 - Goal Difference (GD):**
```
=G2-H2
```

**J2 - Points:**
```
=D2*3+E2*1
```

**After adding formulas:**
1. Select C2:J2
2. Copy and paste to C3:J9
3. All player stats will auto-calculate!

---

### Sheet 2: **Fixtures** (Manual Planning)

**Headers:**
```
Match ID | Round | Player 1 | Player 2 | Date | Time | Status | Notes
```

**What to do:**
- Copy from FIXTURES_SCHEDULE.csv
- Match IDs and Rounds are pre-filled (28 total matches)
- Player matchups are pre-generated in round-robin format
- You add dates/times as you schedule them
- Update Status: **Pending** → **Completed**

**Why it matters:**
- Helps coordinate match schedules with all 8 players
- Ensures everyone knows when they're playing

---

### Sheet 3: **Results** (Input Match Scores Here)

**Headers:**
```
Match ID | Round | Player 1 | Player 2 | Player 1 Goals | Player 2 Goals | Date Played | Status | Notes
```

**This is your main data entry sheet!**

**How to use:**
After each match is played, enter the result:

| Match ID | Round | Player 1 | Player 2 | P1 Goals | P2 Goals | Date Played | Status | Notes |
|----------|-------|----------|----------|----------|----------|-------------|--------|-------|
| 1 | 1 | Player 1 | Player 2 | 2 | 1 | 2024-01-15 | Completed | |
| 2 | 1 | Player 3 | Player 4 | 1 | 1 | 2024-01-15 | Completed | Draw |

**Magic:** As soon as you enter scores here, the Standings sheet automatically updates! ✨

---

### Sheet 4: **Player Stats** (Summary View)

**Headers:**
```
Player Name | Games Played | Wins | Draws | Losses | Goals Scored | Goals Conceded | Goal Difference | Points
```

**Setup:** Use the SAME formulas as the Standings sheet (rows 2-9)

**Why both?**
- **Standings**: Sorted by ranking (Position 1-8)
- **Player Stats**: One row per player for personal tracking

---

## Step-by-Step Setup Example

### Replace Player Names
1. Go to **Standings** sheet
2. In Column B, replace:
   - Player 1 → Your actual player name
   - Player 2 → Second player name
   - ... and so on for all 8

3. These names auto-reference in all other sheets!

### Enter Your First Match Result
1. Go to **Results** sheet
2. Find Match ID 1
3. Fill in:
   - Player 1: (first player name)
   - Player 2: (second player name)
   - Player 1 Goals: 2
   - Player 2 Goals: 1
   - Date Played: 2024-01-15
   - Status: Completed

4. Go to **Standings** sheet
5. You'll see Player 1 now has:
   - 1 Match Played
   - 1 Win
   - 3 Points
   - 2 Goals For, 1 Goal Against
   - +1 Goal Difference

---

## Customization Ideas

### Add Clean Sheet Bonus
1. In Standings sheet, add column **"Clean Sheets"**
2. Formula: `=COUNTIFS(Results!$B$2:$B$99,B2,Results!$E$2:$E$99,0)+COUNTIFS(Results!$C$2:$C$99,B2,Results!$D$2:$D$99,0)`
3. Or award 1 bonus point in Points column

### Track Assists
1. Add column in Results: "P1 Assists" and "P2 Assists"
2. Track top assist provider

### Most Goals Conceded (Leaky Defense)
1. Add column in Standings: "Most GA"
2. Sort to find worst defensive record

---

## Tournament Workflow

**Before Tournament Starts:**
1. ✅ Replace all player names in Standings sheet
2. ✅ Add dates/times to Fixtures sheet
3. ✅ Share Google Sheets link with all 8 players (read-only or editor access)

**During Tournament:**
1. After each match → Update Results sheet with score
2. Standings automatically update
3. Share screenshot or link with participants for live table

**End of Tournament:**
1. Review final Standings sheet
2. Winner = Player with most Points
3. Tiebreakers applied: GD → GF
4. Export/screenshot for records

---

## Troubleshooting

### "Standings not updating?"
- ✅ Check player names match EXACTLY in Results and Standings sheets
- ✅ Make sure formulas are copied to all rows (C2:J9)
- ✅ Verify Results sheet has actual scores (not empty)

### "Formula showing error?"
- ✅ Delete and re-paste from setup instructions
- ✅ Make sure sheet names are exactly: Results, Standings (case-sensitive for some)

### "Want to reset mid-tournament?"
- ✅ Delete all data rows in Results (keep header)
- ✅ Standings auto-resets to 0-0-0
- ✅ Keep Fixtures dates so you don't have to reschedule

### "Can't see all 28 matches?"
- ✅ Scroll down in Fixtures sheet
- ✅ Or sort by Round number

---

## Share with Tournament Participants

1. Click **Share** (top right of Google Sheets)
2. Add emails of all 8 players
3. Choose access level:
   - **"Viewer"** = They can see standings but can't edit
   - **"Editor"** = They can help update results
4. Click Share

**Link to share:**
- Copy the URL from top
- Send to all players
- They can bookmark it

---

## Questions?

Refer back to this guide or check the repository files!

**Happy Tournament!** 🎮⚽
