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
- Requests additional information when transaction descriptions are missing

## Tech Stack

- Python — application logic
- Google Gemini API — natural language processing and function calling
- MySQL — database for storing financial records
- PyMySQL — MySQL database connection
- pytest — automated testing
- python-dotenv — environment variable management 

## Usage

Run the application
```bash
python -m app.main
```
Once the application starts, you can interact with the assistant using natural language messages.

- "ask" — submit financial transactions or ask questions about your financial records.
- "exit" — exit the application.

### Examples

#### 1. Recording an expense
```bash
ask I spent 25 euros on books today.
```
The assistant extracts the transaction details, validates the data, and saves the expense to the database.

#### 2. Recording multiple transactions
```bash
ask I spent 30 euros on groceries and received 100 euros from my part-time job today.
```
The assistant identifies separate income and spending transactions, validates and saves them individually.

#### 3. Recording income
```bash
ask I received 500 euros from my part-time job today.
```
The assistant extracts and validates the income details before saving them to the database.

#### 4. Generating a monthly spending report
```bash
ask What did I spend money on this month?
```
The assistant retrieves the recorded expenses and provides a monthly spending summary.

#### 5. Generating a monthly income report
```bash
ask How much money I earned this month?
```
The assistant retrieves the recorded income and provides a monthly income summary.

## Installation and Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd ai-agent-learning
```
### 2. Create and activate virtual environment 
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