# Finance-Application
# Daily Balance Finance Tracker

A lightweight, browser-based daily balance and transaction tracker.

## Run the application

Open `index.html` in a modern web browser. There is no build step or package installation.

Foreign-currency transactions require an internet connection to retrieve exchange rates from [Open ExchangeRate API](https://open.er-api.com/). INR transactions do not require a rate lookup.

## Features

- Independent INR, USD, EUR, and BDT accounts, each with its own opening balance and daily carry-forward.
- Credit and debit transactions in the four supported account currencies, with a country, description, date, time, and amount.
- Transaction history showing original transaction currencies, with date filtering and sorting.
- Currency tabs switch the dashboard between independent accounts without changing transaction data; opening, credit, debit, available, closing, and report totals show that account's actual balance.
- Foreign transaction rates and INR equivalents are saved with each transaction for reference.
- Existing single-balance data is migrated into the previously selected account currency while preserving transaction history.
- Daily closing and reopening, plus weekly or monthly summaries and CSV export.

## Data and privacy

The application has no backend. It saves account and transaction data in the browser's `localStorage` under the key `dailyBalanceData.v1`. Data is specific to that browser and device; it is not automatically synchronized or backed up. Use **Export CSV** to save a report. **Reset account data** permanently removes the saved account data from the current browser.

## Project files

- `index.html` — application interface, transaction logic, and balance calculations.
- `styles.css` — layout, visual styling, and responsive design.
