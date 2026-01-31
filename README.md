# IT23844292 - Singlish to Sinhala Translator

This project is a Singlish to Sinhala translator application. It includes a comprehensive test suite using Playwright to ensure translation accuracy and application robustness.

## Project Structure

- **scripts/**: Contains utility scripts for managing test data.
  - `update_test_data.js`: parses `IT23844292_Test_Case.xlsx` and updates `test-data/test-cases.json`.
  - `inspect_excel.js`: Helper to inspect the Excel file structure.
- **test-data/**: Contains test data sources.
  - `test-cases.json`: Generated JSON file containing test cases.
- **tests/**: Contains Playwright test specifications.
  - `excel-functional.spec.js`: Functional tests driven by the Excel data.
- **IT23844292_Test_Case.xlsx**: The source of truth for test cases.

## Setup & Installation

1.  **Install dependencies**:
    ```bash
    npm install
    ```

## Running Tests

To run the full test suite:
```bash
npm test
```

To run specifically the Excel-driven functional tests:
```bash
npm run test:excel
```

## Updating Test Data

If you modify `IT23844292_Test_Case.xlsx`, run the following command to update `test-cases.json`:
```bash
node scripts/update_test_data.js
```

## Author
IT23844292
