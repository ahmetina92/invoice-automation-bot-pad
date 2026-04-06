# Invoice Automation Bot (Power Automate Desktop)

This is a simple invoice automation project built with Power Automate Desktop.

## What this project does

- Reads invoice data from Excel
- Creates a PDF for each invoice using Word
- Checks if email step should run
- Writes logs for each action

## How it works

1. Set base path and log file
2. Open Excel file
3. Read all rows
4. Loop through each invoice
5. For each row:
   - Get current date/time
   - Read invoice data (InvoiceNo, CustomerName, Amount, etc.)
   - Open Word
   - Write invoice content
   - Save as PDF
   - Log PDF result
   - Check SendType:
     - If EMAIL → log email step
     - Else → log PDF only
6. Close Excel

## Input data

Excel file should include:

- InvoiceNo
- CustomerName
- Amount
- Date
- Email
- SendType (EMAIL or PDF)

## Output

- PDF files are created in:
  - output/ folder

- Log file:
  - logs/run_log.txt

Example log:
2026-04-01 - INV001 - PDF created
2026-04-01 - INV001 - Email step is triggered
2026-04-01 - INV002 - PDF created
2026-04-01 - INV002 - PDF only

## Screenshots

### Flow Overview

Flow Overview

### Loop Logic

Loop Logic

### PDF Generation

PDF Generation

### Email Condition

Email Condition

### Log Output

Log Output

## Notes

- Email step is included as part of the flow logic
- Real email configuration can be added later
- This project is for learning and portfolio purposes

## Author

Ahmet İnan
