# Log Error Categorization Tool

A single-file HTML application for analyzing and categorizing error messages from log files. This tool processes CSV log files, automatically categorizes errors based on predefined business rules, and provides a dashboard with summary statistics and detailed results.

## Features

- **CSV File Upload**: Upload and analyze log files directly in your browser
- **Automatic Error Categorization**: Categorizes errors into 5 distinct categories based on business rules
- **Dashboard Summary**: Visual cards showing unique error type counts per category
- **Detailed Results Table**: Filterable table with all categorized errors
- **CSV Export**: Export categorized results with a new "Category" column
- **Slack Message Generator**: Generate formatted summary messages for Slack

## Categories

The tool categorizes errors into the following categories:

1. **Fusion code error** - Errors containing "value too large for column" (PVC to fix in Fusion)
2. **Missing Config, bulk uploads to fix** - Configuration issues requiring bulk uploads (Envest to fix)
3. **Mapping issue - CSV file updates to fix** - Errors starting with "No mapping for" (Envest to fix by updating CSV file)
4. **User data issue in Envest DB** - Database-related issues in the source Envest database (Envest to fix)
5. **Other / Uncategorized** - Errors that don't match any specific pattern

## Categorization Rules

The application applies the following rules (in priority order):

1. **Fusion code error**: Contains "value too large for column"
2. **Missing Config**: 
   - Exact match: "No key." (null values in CPG Name, Branch, Sales Team, Service Team, or AR 1)
   - Contains "Insert client bank account: null" (missing JAVLN Bank Name)
   - Contains both "A service team named" and "not found for branch"
   - Contains "Agency" and ends with "not found."
   - Contains "not linked"
   - Contains "A user named" and ends with "does not exist."
   - Contains "exists but not acount mgr for branch"
3. **Mapping issue**: Starts with "No mapping for"
4. **User data issue**: (Currently no specific rules - falls to Other/Uncategorized)
5. **Other / Uncategorized**: All other errors

## How to Use

### Running Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/pwaring-javelin/analyse-logs.git
   cd analyse-logs
   ```

2. Open the application:
   - Navigate to the `src` directory
   - Open `loganalyser.html` in your web browser (double-click or right-click → Open With → Browser)
   - Alternatively, use a local web server if preferred

3. Upload and analyze:
   - Click "Choose File" and select your CSV log file
   - Click "Analyze Errors & Generate Dashboard"
   - Review the dashboard summary and detailed results
   - Use the filter boxes in the table header to search specific columns
   - Export categorized CSV or generate a Slack summary message

### CSV File Format

The application expects a CSV file with the following columns:
- Column A: `jav_result` - The error message
- Column B: `count` - The number of occurrences
- Column C: Contains 'Z.' (optional)
- Column D: No User (optional)

The application will export columns A-D plus a new "Category" column.

## Requirements

- Modern web browser (Chrome, Firefox, Edge, Safari)
- No server or build process required - runs entirely in the browser
- Internet connection (for loading Tailwind CSS from CDN)

## Technology

- Pure HTML, CSS, and JavaScript
- Tailwind CSS (via CDN) for styling
- FileReader API for local file processing
- No external dependencies or build tools required

## License

This project is private and proprietary.

## Author

Peter Waring (peter.waring@javln.com)

