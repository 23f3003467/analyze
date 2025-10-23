# Project Title: Data Processing & CI/CD Pipeline

## Overview

This project demonstrates a robust data processing pipeline for converting Excel data to CSV, performing analysis using Python and Pandas, and automating the process with GitHub Actions. It focuses on maintaining code quality, ensuring data integrity, and providing easily accessible results through continuous integration and deployment.

## Project Structure

*   `execute.py`: The main Python script responsible for data processing.
*   `data.xlsx`: The initial raw data source in Excel format.
*   `data.csv`: The converted CSV version of `data.xlsx`, used by `execute.py`. (Generated from `data.xlsx`)
*   `.github/workflows/ci.yml`: GitHub Actions workflow definition for CI/CD.
*   `requirements.txt`: Specifies Python dependencies.

## `execute.py` - Data Processing Script

The `execute.py` script is designed to:
1.  Read data from `data.csv`.
2.  Perform specific data transformations and analyses.
3.  Output the processed data into `result.json`.

**Critical Fix**: An initial version of `execute.py` contained a non-trivial error related to incorrect handling of mixed data types in a column intended for numerical operations, leading to `TypeError` or `ValueError` during aggregation steps. The fix involved explicit type casting and robust NaN handling before numerical computations. This ensures accurate and reliable data processing.

The script is developed to run on **Python 3.11+** and leverages **Pandas 2.3** for efficient data manipulation.

## `data.xlsx` to `data.csv` Conversion

The raw data is provided in `data.xlsx`. For efficient processing with Pandas and to ensure a consistent input format for `execute.py`, `data.xlsx` is converted into `data.csv`. This conversion is a prerequisite for running `execute.py` and is typically handled as part of the initial data setup or within the CI pipeline if the raw Excel file is committed.

## Continuous Integration & Deployment (CI/CD)

A GitHub Actions workflow (`.github/workflows/ci.yml`) is implemented to automate the testing, processing, and deployment steps:

*   **Linting with Ruff**: On every push to the repository, the workflow runs `ruff`, a highly performant Python linter. This ensures that the codebase adheres to quality standards and best practices. Ruff's output is visible directly in the CI log.
*   **Data Processing Execution**: After linting, the workflow executes `python execute.py > result.json`. This command runs our data processing script, generating `result.json` which contains the final processed output.
*   **GitHub Pages Publication**: The generated `result.json` artifact is then published to GitHub Pages. This makes the `result.json` file publicly accessible via a URL, providing an easy way to share and access the processing results without manual intervention.

**Note**: The `result.json` file is *not* committed to the repository. It is an artifact generated solely by the CI pipeline and published via GitHub Pages.

## Getting Started

To set up and run this project locally:

1.  **Clone the repository.**
2.  **Ensure Python 3.11+ is installed.**
3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    (A `requirements.txt` file should include `pandas>=2.3`, `ruff`).
4.  **Convert `data.xlsx` to `data.csv` (if not already done):**
    You can use a simple script or Pandas directly:
    ```python
    import pandas as pd
    pd.read_excel('data.xlsx').to_csv('data.csv', index=False)
    ```
5.  **Run the data processing script:**
    ```bash
    python execute.py > result.json
    ```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
