# Complete Flowchart: Extract FIFA World Cup Finals Data and Append to Google Sheets

## 📋 Task Overview

**Objective**: Extract the first 10 rows from the "List of FIFA World Cup finals" table on Wikipedia and append the data to Google Sheets using the Google Sheets API.

**Source**: https://en.wikipedia.org/wiki/List_of_FIFA_World_Cup_finals

**Columns to Extract**: Year, Winner, Score, Runners-up

---

# 🎯 MAIN FLOWCHART

## Detailed Process Flowchart

```
┌─────────────────────────────────────────────────────────────────┐
│ START                                                           │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: Open Page                                               │
│ Description: Navigate to Wikipedia page                         │
│ Input: URL = "https://en.wikipedia.org/wiki/List_of_FIFA_World_│
│        Cup_finals"                                              │
│ Output: Page loaded in browser                                  │
│ Additional Notes: Begins RPA browsing session                  │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: Parse Number                                            │
│ Description: Convert string "10" to integer for loop iterations │
│ Input: String = "10"                                            │
│ Output: Integer = 10                                            │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: Loop                                                    │
│ Description: Execute extraction for 10 iterations (rows 1-10)   │
│ Input: Number of iterations = 10                                │
│ Output: Loop index variable (i = 1, 2, 3, ..., 10)             │
│ Additional Notes: Index starts from 1                           │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │  Loop Iteration (i)    │
        └────────────┬───────────┘
                     │
        ┌────────────▼────────────┐
        │  For each row i:        │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────────────────────────────────────┐
        │ STEP 4: ExtractHTML - Year                              │
        │ Description: Extract year from row i                     │
        │ Input: Element DOM Path = "table.wikitable > tbody >    │
        │        tr:nth-child(i+1) > th:nth-child(1)"            │
        │        (Note: +1 because header row is tr[0]; Year uses│
        │        <th> element, not <td>)                        │
        │ Output: Text = Year value (e.g., "1930")               │
        └────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────▼────────────────────────────────────────────┐
        │ STEP 5: ExtractHTML - Winner                            │
        │ Description: Extract winner from row i                   │
        │ Input: Element DOM Path = "table.wikitable > tbody >    │
        │        tr:nth-child(i+1) > td:nth-child(2)"            │
        │ Output: Text = Winner name (e.g., "Uruguay")           │
        └────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────▼────────────────────────────────────────────┐
        │ STEP 6: ExtractHTML - Score                             │
        │ Description: Extract score from row i                   │
        │ Input: Element DOM Path = "table.wikitable > tbody >    │
        │        tr:nth-child(i+1) > td:nth-child(3)"            │
        │ Output: Text = Score value (e.g., "4–2")               │
        └────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────▼────────────────────────────────────────────┐
        │ STEP 7: ExtractHTML - Runners-up                        │
        │ Description: Extract runners-up from row i              │
        │ Input: Element DOM Path = "table.wikitable > tbody >    │
        │        tr:nth-child(i+1) > td:nth-child(4)"            │
        │ Output: Text = Runners-up name (e.g., "Argentina")     │
        └────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────▼────────────────────────────────────────────┐
        │ STEP 8: Store Extracted Data                            │
        │ Description: Store year, winner, score, runners-up      │
        │        for current iteration in a data structure        │
        │ Input: Year, Winner, Score, Runners-up                  │
        │ Output: Data array/object with all extracted values     │
        └────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────▼────────────────────────────────────────────┐
        │ STEP 9: Detour (Conditional Check)                      │
        │ Description: Check if current iteration is the last (i=10)│
        │ Condition: i == 10?                                     │
        │ If TRUE: Proceed to API call                            │
        │ If FALSE: Continue to next loop iteration               │
        └────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────┬────────────┐
        │            │            │
        │      FALSE │            │ TRUE
        │            │            │
        │            ▼            ▼
        │    ┌──────────────┐  ┌──────────────────────────────┐
        │    │ Continue     │  │ Exit Loop                   │
        │    │ Loop (i+1)   │  │                             │
        │    └──────┬───────┘  └──────────────┬───────────────┘
        │           │                         │
        └───────────┼─────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────┐
│ STEP 10: Call API (Google Sheets API)                           │
│ Description: Append extracted data to Google Sheets             │
│                                                                  │
│ API Configuration (POST Request):                               │
│                                                                  │
│ URL: https://sheets.googleapis.com/v4/spreadsheets/             │
│      {SPREADSHEET_ID}/values/{RANGE}:append?valueInputOption=   │
│      RAW&insertDataOption=INSERT_ROWS                           │
│                                                                  │
│ Headers:                                                         │
│   - Authorization: Bearer {ACCESS_TOKEN}                        │
│   - Content-Type: application/json                              │
│                                                                  │
│ Parameters:                                                      │
│   - SPREADSHEET_ID: The ID of the target Google Sheet           │
│   - RANGE: The range where data will be appended                │
│            (e.g., "Sheet1!A1:D1")                               │
│   - valueInputOption: "RAW" (values are not parsed)             │
│   - insertDataOption: "INSERT_ROWS" (insert new rows)           │
│                                                                  │
│ Request Body (JSON):                                             │
│ {                                                               │
│   "values": [                                                   │
│     ["Year", "Winner", "Score", "Runners-up"],                 │
│     ["1930", "Uruguay", "4–2", "Argentina"],                   │
│     ["1934", "Italy", "2–1", "Czechoslovakia"],                │
│     ["1938", "Italy", "4–2", "Hungary"],                       │
│     ["1950", "Uruguay", "2–1", "Brazil"],                      │
│     ["1954", "West Germany", "3–2", "Hungary"],                │
│     ["1958", "Brazil", "5–2", "Sweden"],                       │
│     ["1962", "Brazil", "3–1", "Czechoslovakia"],               │
│     ["1966", "England", "4–2", "West Germany"],                │
│     ["1970", "Brazil", "4–1", "Italy"],                        │
│     ["1974", "West Germany", "2–1", "Netherlands"]            │
│   ]                                                             │
│ }                                                               │
│                                                                  │
│ Input:                                                           │
│   - All extracted data (10 rows × 4 columns)                    │
│   - Google Sheets API credentials                               │
│                                                                  │
│ Output:                                                          │
│   - API Response with updated range information                 │
│   - Success confirmation                                        │
│                                                                  │
│ Additional Notes:                                                │
│   - This is equivalent to a POST request in Postman             │
│   - Requires OAuth 2.0 authentication                           │
│   - The values array includes header row + 10 data rows         │
└────────────────────┬────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────┐
│ END                                                              │
│ Data successfully appended to Google Sheets                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## Visual Flowchart (Mermaid Format)

```mermaid
flowchart TD
    Start([START]) --> OpenPage["STEP 1: Open Page<br/>Input: URL = 'https://en.wikipedia.org/wiki/List_of_FIFA_World_Cup_finals'<br/>Output: Page loaded<br/>Notes: Begins RPA browsing session"]
    
    OpenPage --> ParseNum["STEP 2: Parse Number<br/>Input: String = '10'<br/>Output: Integer = 10"]
    
    ParseNum --> Loop["STEP 3: Loop<br/>Input: Number of iterations = 10<br/>Output: Index variable i = 1,2,3...10<br/>Notes: Index starts from 1"]
    
    Loop --> LoopStart{For each iteration i}
    
    LoopStart --> ExtractYear["STEP 4: ExtractHTML - Year<br/>Input: DOM Path = 'table.wikitable > tbody > tr:nth-child(i+1) > th:nth-child(1)'<br/>Output: Year text<br/>Note: Year uses &lt;th&gt; element"]
    
    ExtractYear --> ExtractWinner["STEP 5: ExtractHTML - Winner<br/>Input: DOM Path = 'table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(2)'<br/>Output: Winner text"]
    
    ExtractWinner --> ExtractScore["STEP 6: ExtractHTML - Score<br/>Input: DOM Path = 'table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(3)'<br/>Output: Score text"]
    
    ExtractScore --> ExtractRunner["STEP 7: ExtractHTML - Runners-up<br/>Input: DOM Path = 'table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(4)'<br/>Output: Runners-up text"]
    
    ExtractRunner --> StoreData["Store Extracted Data<br/>Input: Year, Winner, Score, Runners-up<br/>Output: Data array with values"]
    
    StoreData --> CheckLoop{Detour: i == 10?}
    
    CheckLoop -->|FALSE| LoopStart
    CheckLoop -->|TRUE| CallAPI["STEP 10: Call API<br/>POST Request to Google Sheets API<br/><br/>URL: https://sheets.googleapis.com/v4/spreadsheets/{SPREADSHEET_ID}/values/{RANGE}:append?valueInputOption=RAW&insertDataOption=INSERT_ROWS<br/><br/>Headers:<br/>- Authorization: Bearer {ACCESS_TOKEN}<br/>- Content-Type: application/json<br/><br/>Body: JSON with values array<br/>containing 10 rows of data<br/><br/>Output: API response with<br/>updated range information"]
    
    CallAPI --> End([END<br/>Data successfully appended<br/>to Google Sheets])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style OpenPage fill:#87CEEB
    style ParseNum fill:#87CEEB
    style Loop fill:#87CEEB
    style ExtractYear fill:#FFD700
    style ExtractWinner fill:#FFD700
    style ExtractScore fill:#FFD700
    style ExtractRunner fill:#FFD700
    style StoreData fill:#DDA0DD
    style CheckLoop fill:#FFA500
    style CallAPI fill:#98FB98
```

---

# 📖 DETAILED STEP-BY-STEP BREAKDOWN

## Step 1: Open Page
- **Step Name**: Open page
- **Description**: Navigates to the Wikipedia page containing the FIFA World Cup finals table
- **Input**: 
  - Page URL: `https://en.wikipedia.org/wiki/List_of_FIFA_World_Cup_finals`
- **Output**: 
  - Page loaded in browser
  - RPA browsing session initiated
- **Additional Notes**: This step begins the RPA browsing session

---

## Step 2: Parse Number
- **Step Name**: Parse number
- **Description**: Converts the string "10" to an integer for use in the loop
- **Input**: 
  - String: `"10"`
- **Output**: 
  - Integer: `10`
- **Additional Notes**: Required to configure the loop with a numeric value

---

## Step 3: Loop
- **Step Name**: Loop
- **Description**: Executes the extraction steps 10 times, once for each row
- **Input**: 
  - Number of iterations: `10`
- **Output**: 
  - Loop index variable `i` with values: `1, 2, 3, 4, 5, 6, 7, 8, 9, 10`
- **Additional Notes**: 
  - Index starts from 1 (not 0)
  - If an error occurs inside the loop, it skips to the next iteration

---

## Steps 4-7: ExtractHTML (Executed Inside Loop)

### Step 4: Extract Year
- **Step Name**: ExtractHTML
- **Description**: Extracts the year value from row `i` of the table
- **Input**: 
  - Element DOM Path: `table.wikitable > tbody > tr:nth-child(i+1) > th:nth-child(1)`
  - Note: `i+1` because the first `tr` is the header row; Year column uses `<th>` (table header) element
- **Output**: 
  - Text: Year value (e.g., "1930", "1934", "1938", etc.)
- **Additional Notes**: 
  - The DOM path may need adjustment based on actual Wikipedia HTML structure
  - Use browser developer tools to verify the exact path

### Step 5: Extract Winner
- **Step Name**: ExtractHTML
- **Description**: Extracts the winner name from row `i` of the table
- **Input**: 
  - Element DOM Path: `table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(2)`
- **Output**: 
  - Text: Winner name (e.g., "Uruguay", "Italy", "Brazil", etc.)
- **Additional Notes**: 
  - May contain links or additional HTML; extract only text content

### Step 6: Extract Score
- **Step Name**: ExtractHTML
- **Description**: Extracts the score from row `i` of the table
- **Input**: 
  - Element DOM Path: `table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(3)`
- **Output**: 
  - Text: Score value (e.g., "4–2", "2–1", "3–2", etc.)
- **Additional Notes**: 
  - Score format may vary (e.g., "4–2", "4-2", or "4:2")

### Step 7: Extract Runners-up
- **Step Name**: ExtractHTML
- **Description**: Extracts the runners-up name from row `i` of the table
- **Input**: 
  - Element DOM Path: `table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(4)`
- **Output**: 
  - Text: Runners-up name (e.g., "Argentina", "Czechoslovakia", "Hungary", etc.)
- **Additional Notes**: 
  - Similar to winner extraction, may contain HTML elements

---

## Step 8: Store Data (Implicit Step)
- **Description**: Accumulates extracted values from each iteration
- **Input**: 
  - Year, Winner, Score, Runners-up from current iteration
- **Output**: 
  - Data structure (array/object) containing all 10 rows
- **Additional Notes**: 
  - This is an implicit step (data storage)
  - Can be represented as a data structure or variable

---

## Step 9: Detour (Conditional Check)
- **Step Name**: Detour
- **Description**: Checks if the loop has completed all 10 iterations
- **Input**: 
  - Condition: `i == 10`
- **Output**: 
  - Boolean: `TRUE` if `i == 10`, `FALSE` otherwise
- **Additional Notes**: 
  - If `TRUE`: Exit loop and proceed to API call
  - If `FALSE`: Continue to next loop iteration
  - Can execute all branches whose conditions evaluate to true

---

## Step 10: Call API
- **Step Name**: Call API
- **Description**: Makes a POST request to Google Sheets API to append the extracted data
- **Input**: 
  - All extracted data (10 rows × 4 columns)
  - Google Sheets API credentials
- **Output**: 
  - API response with updated range information
  - Success confirmation

---

# 🔌 GOOGLE SHEETS API - COMPLETE SPECIFICATION

## API Call Details for Postman

### Request Type
**POST**

### Endpoint URL
```
https://sheets.googleapis.com/v4/spreadsheets/{SPREADSHEET_ID}/values/{RANGE}:append
```

### URL Parameters
Replace the following placeholders:
- `{SPREADSHEET_ID}`: The ID of your Google Sheet (found in the sheet's URL)
  - Example: If URL is `https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/edit`
  - Then SPREADSHEET_ID is: `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms`
- `{RANGE}`: The A1 notation range where data will be appended
  - Example: `Sheet1!A1:D1` (appends starting from row 1, columns A-D)
  - Or: `Sheet1!A:D` (appends to the entire column range)

### Query Parameters
Add these as query parameters:
- `valueInputOption`: `RAW` (values are stored as-is, not parsed)
- `insertDataOption`: `INSERT_ROWS` (inserts new rows, shifts existing data down)

### Complete URL Example
```
https://sheets.googleapis.com/v4/spreadsheets/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/values/Sheet1!A1:D1:append?valueInputOption=RAW&insertDataOption=INSERT_ROWS
```

### Headers
```
Authorization: Bearer {ACCESS_TOKEN}
Content-Type: application/json
```

Where `{ACCESS_TOKEN}` is obtained through OAuth 2.0 authentication.

### Request Body (JSON)
```json
{
  "values": [
    ["Year", "Winner", "Score", "Runners-up"],
    ["1930", "Uruguay", "4–2", "Argentina"],
    ["1934", "Italy", "2–1", "Czechoslovakia"],
    ["1938", "Italy", "4–2", "Hungary"],
    ["1950", "Uruguay", "2–1", "Brazil"],
    ["1954", "West Germany", "3–2", "Hungary"],
    ["1958", "Brazil", "5–2", "Sweden"],
    ["1962", "Brazil", "3–1", "Czechoslovakia"],
    ["1966", "England", "4–2", "West Germany"],
    ["1970", "Brazil", "4–1", "Italy"],
    ["1974", "West Germany", "2–1", "Netherlands"]
  ]
}
```

**Note**: The first row contains headers. The next 10 rows contain the extracted data from Wikipedia.

### Expected Response (Success)
```json
{
  "spreadsheetId": "1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms",
  "tableRange": "Sheet1!A1:D11",
  "updates": {
    "spreadsheetId": "1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms",
    "updatedRange": "Sheet1!A1:D11",
    "updatedRows": 11,
    "updatedColumns": 4,
    "updatedCells": 44
  }
}
```

### Authentication Setup (Prerequisites)

Before making the API call, you need to:

1. **Create a Google Cloud Project**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one

2. **Enable Google Sheets API**
   - Navigate to "APIs & Services" > "Library"
   - Search for "Google Sheets API"
   - Click "Enable"

3. **Create OAuth 2.0 Credentials**
   - Go to "APIs & Services" > "Credentials"
   - Click "Create Credentials" > "OAuth client ID"
   - Configure OAuth consent screen if prompted
   - Create OAuth 2.0 Client ID

4. **Obtain Access Token**
   - Use OAuth 2.0 flow to get access token
   - Token can be obtained via:
     - Postman OAuth 2.0 authorization
     - Google OAuth 2.0 Playground
     - Programmatic OAuth flow

### Postman Configuration Steps

1. **Create New Request**
   - Method: POST
   - URL: Enter the complete URL with your SPREADSHEET_ID and RANGE

2. **Set Authorization**
   - Type: OAuth 2.0
   - Add token to: Header
   - Token Name: Access Token
   - Grant Type: Authorization Code (or Client Credentials, depending on setup)
   - Configure callback URL, client ID, and client secret
   - Click "Get New Access Token"

3. **Set Headers**
   - `Content-Type`: `application/json`

4. **Set Body**
   - Select "raw" and "JSON"
   - Paste the JSON body with values array

5. **Send Request**
   - Click "Send"
   - Verify response shows successful update

### Error Handling

Common errors and solutions:

- **401 Unauthorized**: Invalid or expired access token
  - Solution: Refresh the access token

- **403 Forbidden**: Insufficient permissions
  - Solution: Ensure the Google account has edit access to the sheet

- **400 Bad Request**: Invalid range or malformed request
  - Solution: Verify SPREADSHEET_ID and RANGE format

- **404 Not Found**: Spreadsheet ID doesn't exist
  - Solution: Verify the SPREADSHEET_ID is correct

---

# 🎯 DOM PATH VERIFICATION & TABLE STRUCTURE

## Table Structure Analysis

Based on the actual Wikipedia page structure, the "List of FIFA World Cup finals" table has the following structure:

### Column Layout:
1. **Column 1**: Year (uses `columnheader` role, accessed as `th:nth-child(1)`)
2. **Column 2**: Winner (cell)
3. **Column 3**: Score (cell)
4. **Column 4**: Runners-up (cell)
5. **Column 5+**: Additional columns (Venue, Location, Attendance, References - not needed for this task)

### Verified DOM Paths:

#### For Year (Column 1):
```
table.wikitable > tbody > tr:nth-child(i+1) > th:nth-child(1)
```
**Note**: The first column uses `<th>` (table header). Use `th:nth-child(1)` for accuracy.

#### For Winner (Column 2):
```
table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(2)
```

#### For Score (Column 3):
```
table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(3)
```

#### For Runners-up (Column 4):
```
table.wikitable > tbody > tr:nth-child(i+1) > td:nth-child(4)
```

### Important Notes:

1. **Header Row**: The first `tr` in `tbody` is the header row, so:
   - Row 1 data starts at `tr:nth-child(2)` (when i=1, use i+1 = 2)
   - Row 2 data starts at `tr:nth-child(3)` (when i=2, use i+1 = 3)
   - And so on...

2. **Alternative Selectors** (if the above don't work):
   - Using XPath: `//table[contains(@class, 'wikitable')]//tbody/tr[position()=i+1]/td[position()=2]`
   - Using CSS selector with attribute: `table.wikitable tbody tr:nth-of-type(i+1) td:nth-of-type(2)`

3. **Text Extraction**:
   - Some cells contain links (`<a>` tags)
   - ExtractHTML should extract the text content, which may require:
     - Extracting from the link text if the cell only contains a link
     - Extracting combined text if the cell has multiple elements

### Example Data Structure (First 3 Rows):

| Year | Winner | Score | Runners-up |
|------|--------|-------|------------|
| 1930 | Uruguay | 4–2 | Argentina |
| 1934 | Italy | 2–1 | Czechoslovakia |
| 1938 | Italy | 4–2 | Hungary |

### Loop Index Mapping:

| Loop Index (i) | Table Row (nth-child) | Year | Winner |
|----------------|----------------------|------|--------|
| 1 | 2 | 1930 | Uruguay |
| 2 | 3 | 1934 | Italy |
| 3 | 4 | 1938 | Italy |
| 4 | 5 | 1950 | Uruguay |
| 5 | 6 | 1954 | West Germany |
| 6 | 7 | 1958 | Brazil |
| 7 | 8 | 1962 | Brazil |
| 8 | 9 | 1966 | England |
| 9 | 10 | 1970 | Brazil |
| 10 | 11 | 1974 | West Germany |

**Formula**: `tr:nth-child(i+1)` where i ranges from 1 to 10

### Verification Steps:

1. Open browser developer tools (F12)
2. Navigate to the Wikipedia page
3. Right-click on the first data row's "Year" cell → Inspect
4. Note the exact DOM path
5. Verify the path works for all 10 rows
6. Adjust selectors if needed based on actual HTML structure

---

# 📊 DATA FLOW EXAMPLES

## After Loop Iteration 1:
- Year: "1930"
- Winner: "Uruguay"
- Score: "4–2"
- Runners-up: "Argentina"

## After Loop Iteration 10:
- Year: "1974"
- Winner: "West Germany"
- Score: "2–1"
- Runners-up: "Netherlands"

## Final Data Array:
```json
{
  "values": [
    ["Year", "Winner", "Score", "Runners-up"],
    ["1930", "Uruguay", "4–2", "Argentina"],
    ["1934", "Italy", "2–1", "Czechoslovakia"],
    ["1938", "Italy", "4–2", "Hungary"],
    ["1950", "Uruguay", "2–1", "Brazil"],
    ["1954", "West Germany", "3–2", "Hungary"],
    ["1958", "Brazil", "5–2", "Sweden"],
    ["1962", "Brazil", "3–1", "Czechoslovakia"],
    ["1966", "England", "4–2", "West Germany"],
    ["1970", "Brazil", "4–1", "Italy"],
    ["1974", "West Germany", "2–1", "Netherlands"]
  ]
}
```

---

# 🎨 FLOWCHART DESIGN GUIDE FOR FIGMA

## Shape Conventions:
- **Oval/Ellipse**: Start and End points
- **Rectangle**: Process steps (Open Page, Parse Number, ExtractHTML, Call API)
- **Diamond**: Decision points (Detour/conditional checks)
- **Parallelogram**: Input/Output operations (optional)
- **Cylinder**: Data storage (optional)

## Flow Direction:
- Top to bottom (vertical flow)
- Left to right for decision branches

## Information to Include in Each Shape:
1. Step name
2. Description
3. Input values
4. Output values
5. Additional notes (if applicable)

## Example Shape Content (Step 4: Extract Year):
```
┌─────────────────────────────────────┐
│ STEP 4: ExtractHTML - Year          │
│                                      │
│ Input:                               │
│ DOM Path: table.wikitable > tbody > │
│          tr:nth-child(i+1) >        │
│          th:nth-child(1)            │
│          (Note: Year uses <th>)     │
│                                      │
│ Output:                              │
│ Text: Year value (e.g., "1930")     │
└─────────────────────────────────────┘
```

## Complete Flow Sequence:

1. **START** → Open Page
2. Open Page → Parse Number
3. Parse Number → Loop
4. Loop → [For i = 1 to 10]:
   - Extract Year
   - Extract Winner
   - Extract Score
   - Extract Runners-up
   - Store Data
   - Detour: Check if i == 10
     - If FALSE: Continue loop (i+1)
     - If TRUE: Exit loop
5. Exit Loop → Call API
6. Call API → END

---

# ⚠️ IMPORTANT CONSIDERATIONS

## 1. DOM Path Accuracy
- Wikipedia's HTML structure may vary
- Use browser developer tools to verify exact paths
- The provided paths are templates that may need adjustment

## 2. Error Handling
- Loop errors skip to next iteration (per step library)
- API errors should be handled separately

## 3. Authentication
- Google Sheets API requires OAuth 2.0
- Access token must be obtained before API call
- Token may expire and need refresh

## 4. Data Format
- All extracted values are strings
- Header row is included in API request
- Values array is 2D: rows × columns

## 5. Steps Library Reference

| Step Name | Description | Input | Output |
|-----------|-------------|-------|---------|
| Open page | Navigate to URL | Page URL | Page loaded |
| Parse number | Convert string to int | String | Integer |
| Loop | Execute steps N times | Number of iterations | Index variable |
| ExtractHTML | Extract text from element | DOM Path | Text |
| Call API | Make API request | API config | API response |
| Detour | Conditional execution | Condition | Boolean |
| Fill text field | Input text | DOM Path, value | - |
| Click | Click element | DOM Path | - |
| Check Box | Toggle checkbox | DOM Path, option | - |

---

# ✅ CHECKLIST FOR SUBMISSION

- [ ] Flowchart created in Figma (or preferred tool)
- [ ] All steps from the library are used appropriately
- [ ] Input/output clearly labeled for each step
- [ ] API call details included (URL, parameters, body)
- [ ] DOM paths specified for extraction steps
- [ ] Loop structure clearly shown
- [ ] Decision points (Detour) included
- [ ] Flow direction is clear
- [ ] All 10 rows extraction process documented

---

# 🔗 RESOURCES

- **Wikipedia Page**: https://en.wikipedia.org/wiki/List_of_FIFA_World_Cup_finals
- **Google Sheets API**: https://developers.google.com/sheets/api
- **Mermaid Live Editor**: https://mermaid.live/ (for rendering Mermaid diagrams)
- **Google Cloud Console**: https://console.cloud.google.com/

---

**This document contains all information needed to create the flowchart. The main flowchart is at the top, followed by detailed specifications, API documentation, DOM paths, and design guidelines.**
