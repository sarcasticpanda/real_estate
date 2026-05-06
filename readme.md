<div align="center">

# 🏠 Real Estate RAG Broker
### *An AI-Powered Property Intelligence Platform*

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-Latest-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)](https://langchain.com)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-GPT--4.1-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![Google Calendar](https://img.shields.io/badge/Google_Calendar-Booking-4285F4?style=for-the-badge&logo=googlecalendar&logoColor=white)](https://calendar.google.com)
[![Gmail](https://img.shields.io/badge/Gmail-Confirmation_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://gmail.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

> **Stop scrolling through hundreds of listings. Talk to an AI broker that already read them all — then books your site visit and confirms it over email.**

[Demo](#demo) · [Architecture](#architecture) · [Setup](#setup) · [Usage](#usage)

---

</div>

## 🎯 What This Does

Most property search tools make you filter. This one lets you **talk**.

You ask: *"Show me 2BHK flats under ₹80L in Bandra with parking"*

The system:
1. **Scrapes** live property listings from real estate sites
2. **Embeds** all listing data into a vector knowledge base
3. **Retrieves** only the most semantically relevant properties for your query
4. **Reasons** over them like a broker who has read every listing
5. **Responds** with comparisons, trade-offs, and recommendations
6. **Books** a site visit on Google Calendar when you say *"I want to visit this"*
7. **Emails** a confirmation to you and the broker automatically — zero manual steps

No dropdowns. No filters. No phone calls. Just a conversation that ends with a booking.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A[🌐 Property Listing URLs\nMagicBricks / 99acres / Housing] -->|scrape_urls.py| B[📄 Raw Property Data\noutput.txt]
    B -->|Text Splitting & Chunking| C[🔢 Embeddings\nAzure OpenAI]
    C -->|Vector Indexing| D[(🗃️ FAISS Vector Store\nIn-Memory)]
    
    E[👤 User Query\nStreamlit Chat UI] -->|Natural Language| F[🔍 Semantic Retrieval\nTop-K Similar Chunks]
    D --> F
    F -->|Retrieved Context| G[🤖 LLM Reasoning\nGPT-4.1 via Azure]
    E --> G
    G -->|Grounded Response| H[💬 AI Broker Answer\nWith Property Details + Images]

    H -->|User says: I want to visit| I{🧠 Intent Detection\nBooking Trigger?}
    I -->|Yes| J[📅 Google Calendar\nCreate Site Visit Event]
    I -->|No| E
    J -->|Event Created| K[📧 Gmail API\nSend Confirmation Email]
    K -->|Email to Buyer| L[✅ Buyer Confirmation\nDate · Time · Property · Address]
    K -->|Email to Broker| M[✅ Broker Notification\nBuyer Details + Shortlisted Property]

    I2[📁 PDF Brochures\nbrochures/] -->|Document Loader| C

    style A fill:#e8f4f8,stroke:#2196F3
    style D fill:#fff3e0,stroke:#FF9800
    style G fill:#e8f5e9,stroke:#4CAF50
    style H fill:#f3e5f5,stroke:#9C27B0
    style J fill:#e3f2fd,stroke:#1565C0
    style K fill:#fce4ec,stroke:#c62828
    style L fill:#e8f5e9,stroke:#2e7d32
    style M fill:#e8f5e9,stroke:#2e7d32
```

---

## 🔄 End-to-End Flow

```mermaid
sequenceDiagram
    actor User
    participant Scraper as 🕷️ Scraper<br/>(scrape_urls.py)
    participant VectorDB as 🗃️ Vector Store<br/>(FAISS)
    participant LLM as 🤖 GPT-4.1<br/>(Azure OpenAI)
    participant UI as 💬 Streamlit UI
    participant Calendar as 📅 Google Calendar
    participant Email as 📧 Gmail API

    Note over Scraper,VectorDB: One-time Setup Phase
    Scraper->>Scraper: Fetch property pages
    Scraper->>Scraper: Extract title, price, BHK, area, amenities
    Scraper->>VectorDB: Embed & index all listings

    Note over User,UI: Property Discovery Phase
    User->>UI: "2BHK under 80L near good schools"
    UI->>VectorDB: Semantic search → Top 5 matches
    VectorDB->>LLM: Pass retrieved context + user query
    LLM->>UI: Structured comparison with broker-level insight
    UI->>User: Property cards + recommendation + images

    Note over User,Email: Booking & Confirmation Phase
    User->>UI: "I want to visit the second property"
    UI->>LLM: Detect booking intent + extract property details
    LLM->>Calendar: Create site visit event\n(date, time, property address)
    Calendar-->>LLM: Event confirmation + meeting link
    LLM->>Email: Send confirmation to buyer\n(property details, date, time, directions)
    LLM->>Email: Notify broker\n(buyer name, contact, selected property)
    Email-->>User: ✅ Booking confirmed in inbox
    Email-->>User: 📅 Calendar invite with directions
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🕷️ **Live Scraping** | Pulls real listings from property sites into a local knowledge base |
| 🧠 **RAG Architecture** | Retrieval-Augmented Generation — answers are grounded in actual listing data, not hallucinated |
| 💬 **Natural Language Search** | Ask like you'd talk to a broker — budget, location, BHK, amenities all understood |
| 📄 **PDF Brochure Support** | Ingests property brochures from the `brochures/` folder into the knowledge base |
| 🖼️ **Image-Aware Responses** | Property images served alongside recommendations |
| 🔄 **Conversational Memory** | Follow-up questions retain context from earlier in the conversation |
| ⚡ **Fast Vector Retrieval** | FAISS in-memory index for sub-second semantic search |

---

## 🛠️ Tech Stack

```
┌─────────────────────────────────────────────┐
│              APPLICATION LAYER              │
│  Streamlit  ·  Python 3.10+                │
├─────────────────────────────────────────────┤
│                  AI LAYER                   │
│  LangChain  ·  Azure OpenAI GPT-4.1        │
│  ConversationalRetrievalChain               │
├─────────────────────────────────────────────┤
│               RETRIEVAL LAYER               │
│  FAISS Vector Store  ·  OpenAI Embeddings  │
│  RecursiveCharacterTextSplitter             │
├─────────────────────────────────────────────┤
│                DATA LAYER                   │
│  BeautifulSoup  ·  Requests  ·  output.txt │
│  PDF Brochures  ·  Property Images          │
└─────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
real_estate/
│
├── 📄 scrape_urls.py        # Scrapes property listings from URLs → output.txt
├── 🤖 rag_chatbot.py        # RAG pipeline + Streamlit chatbot UI
├── 📝 output.txt            # Scraped property data (auto-generated)
│
├── 📁 brochures/            # Drop PDF brochures here — auto-ingested
├── 🖼️ img/                  # Property images served in responses
└── 🐳 .devcontainer/        # Dev container config (VS Code)
```

---

## ⚙️ Setup

### Prerequisites
- Python 3.10+
- Azure OpenAI API access (GPT-4.1 endpoint)

### 1. Clone the repository
```bash
git clone https://github.com/sarcasticpanda/real_estate.git
cd real_estate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure environment variables
Create a `.env` file in the root:
```env
AZURE_GPT41_URI=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your-api-key-here
AZURE_OPENAI_API_VERSION=2024-02-15-preview
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4.1
```

### 4. Add your property URLs
Open `urls.txt` (create if not exists) and add listing URLs, one per line:
```
https://www.magicbricks.com/property-for-sale/...
https://www.99acres.com/property/...
```

### 5. Scrape the listings
```bash
python scrape_urls.py
```
This populates `output.txt` with all property data.

### 6. Launch the broker
```bash
streamlit run rag_chatbot.py
```

Open `http://localhost:8501` and start chatting.

---

## 💬 Usage

Once running, ask questions like a real buyer would:

```
"Show me 3BHK apartments under ₹1.2 crore in Andheri West"

"Which of these properties has a gym and swimming pool?"

"Compare the two properties you just showed me — which is better value?"

"I have a budget of ₹60L. What are my options in Pune?"

"Tell me more about the second property"
```

---

## 🧪 How RAG Works Here

Traditional search: `"3BHK Mumbai"` → keyword matches

**This system:**

```
User Query → Embed query as vector
           → Search FAISS index for top-5 semantically similar listings
           → Pass retrieved listings as context to GPT-4.1
           → LLM reasons over ONLY retrieved properties
           → Returns grounded, accurate, hallucination-free answer
```

The LLM **never guesses**. Every property detail in the response comes directly from a real listing in the knowledge base.

---

## 🗺️ Roadmap

- [ ] WhatsApp integration via Twilio
- [ ] Auto site-visit booking with Google Calendar
- [ ] Multi-city support with location-aware routing
- [ ] Price trend analysis with historical data
- [ ] Broker notification on serious buyer intent
- [ ] Voice input/output support

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built with ❤️ using LangChain, Azure OpenAI, and Streamlit**

*Because finding your dream home shouldn't feel like a full-time job.*

</div>
