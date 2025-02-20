**Stock Investment Tracking Application - Developer-Ready Specification**

## Overview
A desktop application to track stock investments, including brokerage expenses, dividend income, and stock returns. The application will store data locally using SQLite and will be built using the Electron framework.

## Key Features
- **Portfolio Management**: Track stock purchases, sales, and dividends.
- **Brokerage Expense Tracking**: Record detailed brokerage fees for each transaction.
- **Dividend Tracking**: Store dividend income and tax deductions.
- **Stock Summary Dashboard**: Display key portfolio metrics with sorting and filtering options.
- **Data Import/Export**: Support manual data entry and XML imports; allow exporting SQLite database as a ZIP file for backup.
- **Live Stock Price Fetching**: Fetch stock prices on demand while ensuring offline functionality.
- **Multi-Portfolio Support**: Run separate instances of the application in different folders to track multiple portfolios.

## Architecture
- **Frontend**: Electron-based UI with a minimalist design.
- **Backend**: SQLite database for local storage, with JavaScript/Node.js handling business logic.
- **Data Fetching**: API integration for stock price retrieval (developer to choose best provider).
- **State Management**: Local state handling with data persistence in SQLite.
- **Error Handling**: Graceful handling of API failures, validation errors, and database inconsistencies.

## Database Schema
### Stocks Table
- **Ticker Symbol** (Primary Key)
- **Company Name**
- **Exchange**
- **Industry**
- **Buy Average** (calculated from transactions)
- **Remaining Cost Average** (adjusted based on dividends received)

### Transactions Table
- **Transaction ID** (Primary Key)
- **Date of Transaction**
- **Transaction Type** (Buy/Sell)
- **Stock Ticker** (Foreign Key to Stocks)
- **Quantity**
- **Price per Share**
- **Total Cost**
- **Notes** (Supports bulk editing)

### Brokerage Fees Table
- **Fee ID** (Primary Key)
- **Transaction ID** (Foreign Key to Transactions)
- **Fee Breakdown** (Fees, Exchange Tax, Government Tax, Stamp Duty, DMAT Fee for sells)

### Dividends Table
- **Dividend ID** (Primary Key)
- **Stock Ticker** (Foreign Key to Stocks)
- **Date Received**
- **Dividend per Share**
- **Total Dividend Received**
- **Tax Deducted**

## User Interface
- **Dashboard-Style Home Screen**
  - Stock summary with sorting by:
    - Alphabetical (Company Name/Ticker)
    - Buy Average
    - Remaining Cost Average
    - Unrealized Gain/Loss
  - Filtering by Dividend Percentage
  - Pie Chart Visualization:
    - Market Cap and Industry Breakdown
    - Interactive Drill-Down (clicking a pie piece reveals stocks within that category)

## Data Import & Management
- **XML Import**
  - Add new transactions while detecting existing ones based on unique fields.
  - Prompt user to replace or skip duplicate records.
- **Editing & Deletion**
  - Past transactions and dividends can be edited/deleted with extra confirmation.
- **Validation Checks**
  - Verify XML format, check for missing fields, and flag inconsistent data.

## Stock Price Fetching
- Fetch live stock prices via button click.
- Application remains functional offline and remembers last fetched prices.
- Developer will choose the best API for stock price retrieval.

## Customization & Settings
- Default values for brokerage fees, exchange tax, etc., are customizable.
- Changes to defaults only affect new transactions and do not update past records.

## Error Handling Strategy
- **Data Validation**: Check for missing fields and inconsistencies during import.
- **Database Integrity**: Ensure transactions and relationships are consistent.
- **API Failures**: Handle stock price API unavailability gracefully.
- **User Prompts**: Ask for confirmation before critical actions like deletions.

## Testing Plan
- **Unit Tests**:
  - Validate data integrity in the SQLite database.
  - Ensure correct calculations for buy average and remaining cost average.
  - Test XML import parsing and duplicate detection.
- **Integration Tests**:
  - Ensure seamless stock price fetching from APIs.
  - Test interactions between transactions, brokerage fees, and dividend calculations.
- **UI/UX Tests**:
  - Check sorting, filtering, and interactive dashboard functionality.
  - Validate confirmation prompts for editing and deleting data.
- **Performance Testing**:
  - Ensure smooth handling of large transaction datasets.
  - Test response times for sorting and filtering actions.

## Technical Details
- **Framework**: Electron
- **Database**: SQLite (local storage)
- **Single-Window Interface**: No multi-window support
- **No Authentication**: Single-user application
- **Digital Viewing Only**: No print-friendly reports
- **Single Currency Support**
- **No Audit Log or Notifications**

## Backup & Multi-Portfolio Support
- SQLite database can be exported as a ZIP file for manual backups.
- The application can run in different folders to store and track separate portfolios.

---

This specification provides a comprehensive, developer-ready guide for implementing the application.

