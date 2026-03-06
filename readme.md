# Sarcastic Panda Real Estate (Panda AI)

## Overview

Welcome to the **Sarcastic Panda Real Estate Chatbot**, powered by **Panda AI**. This advanced RAG-based (Retrieval-Augmented Generation) assistant is designed to help users navigate the complex real estate market in Bangalore with ease, precision, and a touch of personality. 

Whether you're looking for a luxury 3BHK in Indiranagar or a budget-friendly apartment in Whitefield, Panda is here to scrape the latest data, compare properties, and provide you with actionable insights—all through a conversational Hinglish interface.

## Key Features

- **Panda AI Engine**: A custom-tuned conversational agent that understands Hinglish and context.
- **Dynamic Property Comparison**: Instantly compares multiple listings based on BHK, budget, amenities, and location.
- **Automated Data Pipeline**: Robust scraping logic that extracts property details, images, and pricing directly from major portals.
- **Rich Visual Responses**: Integrates property images and direct links within the chat for a seamless browsing experience.
- **Privacy First**: Designed to run with Azure OpenAI for enterprise-grade security and reliability.

## Architecture

```text
.
├── .devcontainer/     # Optimized development environment
├── brochures/         # Direct access to property PDF brochures
├── img/               # Local cache of property imagery
├── output.txt         # Structured JSON data repository for RAG
├── rag_chatbot.py     # Main Streamlit Application (The Brain)
├── requirements.txt   # Environment dependencies
├── scrape_urls.py     # High-performance web scraping utility
├── urls.txt           # Configurable target URL list
└── .env               # Environment configuration (Keys & Endpoints)
```

## Getting Started

### 1. Prerequisites
- Python 3.9+
- Azure OpenAI Service instance
- Chrome/Edge (for web access)

### 2. Installation
Clone the repository and initialize the environment:

```bash
git clone https://github.com/sarcasticpanda/real_estate.git
cd real_estate
pip install -r requirements.txt
```

### 3. Configuration
Create a `.env` file in the root directory:

```env
AZURE_GPT41_URI=https://<your-resource>.openai.azure.com/openai/deployments/gpt-4/chat/completions?api-version=2024-02-15-preview
AZURE_GPT41mini_URI=https://<your-resource>.openai.azure.com/openai/deployments/gpt-4-mini/chat/completions?api-version=2024-02-15-preview
AZURE_OPENAI_API_KEY=<your-secret-key>
AZURE_OPENAI_DEPLOYMENT=<your-deployment-name>
```

### 4. Data Refresh
Update `urls.txt` with the properties you're interested in, then run the scraper:

```bash
python scrape_urls.py
```

### 5. Launch
Start the Panda AI interface:

```bash
streamlit run rag_chatbot.py
```

## Why Sarcastic Panda?

Traditional real estate searches are boring and overwhelming. Sarcastic Panda injects life into the process. Our RAG implementation ensures that you get **zero hallucinations**—if it's not in the data, Panda won't make it up. We prioritize accuracy, speed, and a user experience that feels like talking to a local expert.

---
*Built with ❤️ by the Sarcastic Panda Team.*
