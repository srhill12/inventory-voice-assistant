# Inventory Voice Assistant

A speech-recognition-based voice assistant that enables natural language 
queries against a product inventory — checking stock levels, prices, and 
volume information via spoken commands.

## Origin & Deployment Context

This project originated as a capstone for the Ohio State University AI & ML 
Bootcamp (2024) and was subsequently adapted and deployed in an operational 
context at Hill Country Paints, a multi-location retail paint and decorating 
company based in Spring, TX.

In deployment, the assistant was used by store staff to query live inventory 
data hands-free during customer interactions — reducing the time needed to 
look up product availability and pricing while keeping attention on the 
customer.

---

## What It Does

- Accepts spoken queries via microphone input
- Converts speech to text using Google Speech Recognition
- Parses intent using NLTK tokenization
- Matches product names using fuzzy string matching (FuzzyWuzzy + 
  Levenshtein distance) to handle pronunciation variation and partial matches
- Responds with stock quantity, price, or volume information
- Converts responses back to speech using Google Text-to-Speech (gTTS)
- Runs as an interactive web interface via Gradio

---

## Files

| File | Description |
|------|-------------|
| `speech-recognition-v4.ipynb` | Main notebook — full voice assistant pipeline |
| `generate-mock-inventory.ipynb` | Inventory data generation — creates synthetic product CSV |
| `Resources/final_inventory.csv` | Sample inventory dataset used for queries |

---

## Setup

### Prerequisites
- Python 3.10
- Microphone access

### Installation

```bash
# Create and activate virtual environment
python -m venv dev
source dev/bin/activate  # Mac/Linux

# Install dependencies
pip install speechrecognition gtts playsound nltk gradio fuzzywuzzy python-Levenshtein
```

### Run

```bash
jupyter notebook speech-recognition-v4.ipynb
```

Access the Gradio interface at the local URL provided. Use microphone input 
to ask questions such as:
- *"Check stock for Emerald Interior"*
- *"What is the price of Duration Exterior?"*
- *"What volume does SuperPaint come in?"*

---

## Technical Approach

### Speech Recognition Pipeline

Microphone input (audio)
        ↓
Google Speech Recognition API → text
        ↓
NLTK tokenization → intent detection
        ↓
FuzzyWuzzy matching → product identification
        ↓
Inventory lookup → response generation
        ↓
gTTS → spoken audio response

### Why Fuzzy Matching?
Paint product names are long, brand-specific, and frequently mispronounced 
by customers and staff ("Duration" vs "Duracion", "Emerald" vs "Emerod"). 
Exact string matching fails in real retail environments. FuzzyWuzzy's 
`partial_ratio` scorer with an 80-point threshold provides robust matching 
without requiring exact pronunciation.

---

## Governance & Privacy Notes

**Data:** The inventory CSV (`final_inventory.csv`) contains only product 
data — no customer or employee information. No personally identifiable 
information is collected, stored, or transmitted by this system.

**Speech data:** Audio input is processed in real time via the Google Speech 
Recognition API. Audio is not stored locally or retained after transcription. 
Users should be aware that audio is transmitted to Google's API for 
processing — this was disclosed to staff during deployment.

**Scope limitations:** This assistant is scoped strictly to inventory queries. 
It does not have access to customer purchase history, employee records, or 
financial data. Scope restriction was an intentional design decision to limit 
data exposure.

**Human oversight:** The assistant provides information to support staff 
decisions — it does not place orders, update inventory, or take any write 
actions. All consequential actions remain with the human operator.

These design choices reflect responsible AI deployment principles: minimal 
data collection, transparent API usage, scope restriction, and 
human-in-the-loop for all consequential decisions.

---

## Limitations

- Requires stable internet connection for Google Speech Recognition and gTTS
- Performance degrades in noisy environments
- Product matching threshold (80%) may need tuning for different inventory 
  naming conventions
- Not designed for simultaneous multi-user access

---

## Author

**Steven Hill**  
AI Ethics & Policy Professional | Purdue University MSAI Candidate  
[LinkedIn](https://linkedin.com/in/stevenrhill) | [GitHub](https://github.com/srhill12)