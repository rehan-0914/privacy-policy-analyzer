# Privacy Policy Analyzer

A tool that reads privacy policies on websites and tells you which parts might be concerning. It uses a fine-tuned AI model (DistilBERT) to classify sentences in privacy policies and highlights the risky ones.

## What it does

- **AI Model**: A DistilBERT model trained to detect concerning privacy policy clauses (e.g., data sharing, tracking, selling your data).
- **Backend API**: A Flask server that takes text and returns which sentences are potentially problematic and why.
- **Chrome Extension**: A browser extension that lets you analyze the privacy policy of any website you're on — directly from your browser.

## Project Structure

```
main.py                  # Flask API server
train.py                 # Script to train the DistilBERT model
scrape_websites.py       # Script to scrape privacy policy text from websites
privacy_bert_model/      # The trained model files
chrome_extension/        # Chrome browser extension
```

## Requirements

- Python 3.8+
- Google Chrome (for the extension)

## Setup

### 1. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the Flask API server

```bash
python main.py
```

The server will start at `http://localhost:8000`.

### 3. Load the Chrome Extension

1. Open Chrome and go to `chrome://extensions`
2. Turn on **Developer mode** (top right toggle)
3. Click **Load unpacked**
4. Select the `chrome_extension/` folder

### 4. Use it

1. Go to any website with a privacy policy
2. Click the extension icon in your Chrome toolbar
3. Click **Analyze** — it will highlight sentences that might be concerning

## Training the Model (Optional)

If you want to retrain the model on new data:

```bash
python train.py
```

The trained model will be saved to the `privacy_bert_model/` folder.

## Tech Stack

- **Model**: DistilBERT (fine-tuned for sequence classification)
- **Backend**: Flask + Flask-CORS
- **NLP**: HuggingFace Transformers, NLTK
- **Frontend**: Chrome Extension (Manifest V3)
