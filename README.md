# S D Fine-Chem Product Enquiry Chatbot

This is a beginner-friendly local AI chatbot project for product enquiries.

It uses:
- PyTorch for intent classification
- FastAPI for backend API
- HTML/CSS/JavaScript for browser UI
- CSV product master for demo product search

## What it can answer

- Product availability
- Out-of-stock expected time
- COA request
- SDS/MSDS request
- Quotation request
- Specification request
- Address/GST request
- Order request

## Step 1: Extract ZIP

Extract this folder anywhere, for example:

```text
D:\AI_Projects\sdfcl_product_enquiry_chatbot
```

## Step 2: Open Command Prompt / Git Bash

Go inside project folder:

```bash
cd /d D:\AI_Projects\sdfcl_product_enquiry_chatbot
```

For Git Bash:

```bash
cd /d/AI_Projects/sdfcl_product_enquiry_chatbot
```

## Step 3: Create virtual environment

```bash
python -m venv venv
```

## Step 4: Activate virtual environment

Command Prompt:

```bash
venv\Scripts\activate
```

Git Bash:

```bash
source venv/Scripts/activate
```

## Step 5: Install packages

```bash
pip install -r requirements.txt
```

## Step 6: Train PyTorch model

```bash
python train.py
```

This will create:

```text
models/intent_model.pt
models/vectorizer.pkl
models/label_encoder.pkl
```

## Step 7: Run chatbot

```bash
uvicorn app.main:app --reload
```

Open browser:

```text
http://127.0.0.1:8000
```

## How to add your real products

Edit:

```text
data/products.csv
```

Columns:

```text
product_code,product_name,grade,pack_size,division,stock_status,expected_days,remarks
```

## How to add more enquiry examples

Edit:

```text
data/intents.csv
```

Add more rows like:

```text
Please share stock for acetone,product_availability
Need COA for batch number G25A,coa_request
```

Then run training again:

```bash
python train.py
```

## Important note

This is a starter project. It does not directly connect to SAP B1 yet. First run locally with CSV product data. After testing, connect it with SAP B1 HANA Service Layer.
