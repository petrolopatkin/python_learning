# AI-Powered Personal Finance Assistant

A Python-based personal finance assistant that uses Google's Gemini API to extract income and spending transactions from natural language, validate the extracted data, and store financial records in a MySQL database.

The project also provides monthly financial reports and uses function calling to retrieve spending and income summaries.

## Features:

- Extracts income and spending transactions from natural language using Google Gemini
- Supports multiple transactions in a single user message
- Validates extracted financial data before saving it
- Handles missing transaction descriptions through follow-up questions
- Stores financial records in a MySQL database
- Generates monthly spending and income reports
- Uses Gemini function calling to retrieve financial summaries

## Tech Stack

- Python — application logic
- Google Gemini API — natural language processing and function calling
- MySQL — database for storing financial records
- PyMySQL — MySQL database connection
- pytest — automated testing

## Usage

### Run the application:

python main.py

### Once the application starts, you can interact with the assistant using the following commands:

- "ask" — enter a natural-language message describing income or spending
- "report" — request monthly financial reports
- "exit" — exit the application

### Example:

ask I spent 25 dollars on books today

The assistant extracts the transaction details, validates the data, and saves the record to the database.

## Installation and Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd ai-agent-learning
```
### 2. Create and activate virtua environment 
```bash
python -m venv .venv
```
#### On Windows PowerShell 
```bash
.\.venv\Scripts\Activate.ps1
```
### 3. Install dependencies 
```bash
python -m pip install -r requirements.txt
```
### 4. Configure environment variables 
```bash
Create a .env file based on .env.example and provide your Gemini API key and MySQL database credentials 
```
### 5. Set up the MySQL database 
```bash
Create a MySQL database and configure its connection details in the .env file
```

## Testing

The project includes automated tests for its core functionality, including data validation, transaction processing, database operations, and report generation.

To run the test suite:
```bash
python -m pytest -v
```