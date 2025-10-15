# Credit_statements-Parser

This project provides a Python-based PDF parser that extracts key financial data from credit card statements of major Indian banks.
It automates the retrieval of details like transactions, card information, billing cycles, and balances from unstructured PDF files.

## Supported Issuers

The script currently supports parsing statements from the following credit card issuers:

*   ICICI Bank
*   State Bank of India (SBI)
*   HDFC Bank
*   Central Bank of India
*   Kotak Mahindra Bank

## Extracted Data Points

The parser is designed to extract the following key data points from the statements:

*   Transaction Details
*   Card Variant
*   Card Last 4 Digits
*   Billing Cycle
*   Payment Due Date
*   Total Balance

## Setup

To set up the environment and run the script, follow these steps:

1.  **Clone the repository (if applicable):**
    ```bash
    # If hosted on GitHub, replace with the actual repository URL
    # git clone <repository_url>
    # cd credit-card-parser
    ```

2.  **Install necessary libraries:**
    The script requires `PyMuPDF` (for PDF reading) and `reportlab` (for generating sample PDFs). Install them using pip:
    ```bash
    pip install PyMuPDF reportlab
    ```

3.  **Obtain PDF statements:**
    Place the credit card statement PDF files you want to parse in a directory. You can use the script's built-in sample statement generator for testing purposes.

## Usage

1.  **Save the script:** Save the provided Python code as a `.py` file (e.g., `parser.py`).

2.  **Run the script:** Execute the script from your terminal:
    ```bash
    python parser.py
    ```
3.  **Parsing Your Own Statements:**
    *   Place your PDF statements in the `sample_statements` directory or modify the `sample_files_dir` variable in the script to point to your directory.
    *   Ensure the filenames contain a keyword to identify the issuer (e.g., `icici_statement.pdf`, `sbi_bill.pdf`). The script uses a simple heuristic based on the filename to determine the issuer.
    *   Run the script as shown above. The script will iterate through the PDF files in the specified directory and print the extracted data for each.
    *   
## Limitations

*   **Pattern Reliance:** The parsing logic heavily relies on regular expressions and specific text patterns found in the sample statements. Real-world statements may have variations in formatting, wording, or layout that could cause the parsing to fail or extract incorrect data.
*   **Basic Extraction:** The transaction details extraction is currently basic and extracts a block of text. More sophisticated parsing (e.g., table extraction) would be needed for structured transaction data.
*   **Limited Testing:** The parsing logic has primarily been tested with the generated sample statements. Performance on actual, diverse PDF formats is not guaranteed.
