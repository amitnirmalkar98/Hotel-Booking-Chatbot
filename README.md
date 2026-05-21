# 🤖 Hotel Booking Chatbot
**An AI-Powered Virtual Concierge & Reservation Engine**

An enterprise-grade, conversational AI assistant engineered to automate the hospitality reservation ecosystem. It implements a **hybrid data validation architecture** combining real-time **Semantic Vector Search (ChromaDB)** and a **Persistent Transaction Engine (SQLite)** to eliminate rigid booking forms entirely while maintaining strict ACID data integrity.

---

## ⚡ Core Features

* **🧠 Conversational NLP Engine (`agent_logic.py`)**
  * **Intent Parsing:** Dynamically isolates temporal tokens (check-in/check-out dates), room tier preferences, budgets, and guest demographics directly from raw human text payloads.
  * **Semantic Recommendation Engine:** Embeds granular resort profiles and lifestyle configurations to execute high-fidelity vector searches via **ChromaDB**, matching implicit guest moods (e.g., *"quiet wellness retreat"*) to precise property parameters.

* **🛡️ Autonomous Booking & ACID Transaction Safeguards**
  * **Live Inventory Tracking:** Evaluates multi-room inventory pools and availability matrices in real-time to actively prevent race conditions and overbooking anomalies.
  * **Secure Provisioning:** Executes atomic structural mutations securely within a localized database layout, instantly generating immutable reservation tokens and confirmation IDs.

* **💾 Contextual State-Machine Memory**
  * **Continuous Logging:** Background memory threads continuously stream interactive historical logs across flat-file storage targets (`.json` / `.csv`).
  * **Session Persistence:** Guarantees absolute multi-turn conversational session persistence, ensuring contextual state properties are retained across the entire user journey.

---

## 🛠️ Technology Stack

* **Backend Engine:** Python 3.10+, LangChain Orchestrator
* **Data Layer:** ChromaDB (Semantic Vector Index), SQLite3 (ACID Relational Core)
* **Compute & UI:** PyTorch / CUDA hardware acceleration middleware, Native HTML5/CSS3 Jinja templates

---

## 📂 Architecture at a Glance

```text
├── chroma_db/               # Persistent Vector DB instances for semantic knowledge management
├── templates/               # UI/UX structural layout files for web view interfaces
├── agent_logic.py           # Core NLP pipeline, conversational state engine, and LLM middleware
├── main.py                  # Entrypoint server script orchestrating routing and API loops
├── bookings.db              # Relational production database handling active reservation states
├── booking_details.json     # Continuous state-machine logs tracking contextual user journeys
├── booking_details.csv      # Flat-file transactional exports optimized for downstream analytics
├── resorts.json / .csv      # Knowledge matrices housing property attributes, tiers, and pricing
├── requirements.txt         # Immutable list of deterministic system dependencies
└── test_gpu.py              # Computational hardware diagnostics tool for local acceleration paths
