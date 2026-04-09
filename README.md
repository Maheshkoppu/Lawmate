LawMate — Hybrid AI Legal Intelligence
AI-powered legal assistant using RAG + rule-based reasoning for accurate legal guidance.

Overview
LawMate addresses the "legal accessibility gap" in India, where complex statutory language and procedural ambiguity often prevent citizens from exercising their rights. Traditional legal research tools are designed for professionals, leaving non-experts overwhelmed. LawMate solves this by translating the Indian Legal System into actionable, plain-language guidance. Our approach is unique because it does not rely solely on LLM creativity; it anchors AI reasoning to verified statutory rules (Statutory Anchors) and filters results using jurisdiction-aware logic to ensure precision and reliability.

Features
AI Capabilities
Absolute Clarity Protocol: Generates responses using simple, plain language that is accessible to everyone.
Banned Jargon: Automatically replaces complex legal terms with everyday equivalents.
Document Intelligence: OCR-driven risk analysis for legal notices and PDFs.
RAG System
Structural Section Chunking: Preserves statutory context by splitting documents at section boundaries.
Semantic Retrieval: Vector-based search using Sentence-Transformers (all-mpnet-base-v2).
Metadata Filtering: State and city-level categorization to prevent legal contamination.
Rule-Based Logic
Hybrid Rule Engine: Hardcoded mappings for critical legal intents (e.g., FIR filing, fraud).
Statutory Anchors: High-confidence legal "ground truths" that override probabilistic LLM outputs.
Explainability
Verified Source Citations: Direct links and quotes from the relevant Acts and Sections.
Reasoning Steps: Transparent breakdown of how the AI reached a specific conclusion.
Jurisdiction Support
India-centric corpus including Bharatiya Nyaya Sanhita (BNS) and Bharatiya Nagarik Suraksha Sanhita (BNSS).
State-specific filtering for localized legal procedures.
Architecture

Core Concepts
Retrieval-Augmented Generation (RAG)
In LawMate, RAG is not just a search tool. It serves as a dynamic knowledge injector that provides the LLM with the exact statutory text required for a query. This minimizes hallucinations by forcing the model to cite specific "Sources" from the verified corpus.

Rule-Based Legal Reasoning
While LLMs are good at conversation, they are poor at strict logic. LawMate uses a Hybrid Rule Engine to detect critical scenarios (like a police officer refusing to file an FIR). In these cases, the system injects a "Statutory Anchor"—a pre-verified legal rule that the AI MUST follow, ensuring the user gets legally sound advice.

Synergy: The Anchor & The Lens
The Rule Engine provides the "Anchor" (the law), while the RAG system provides the "Lens" (the context). Together, they produce a response that is both legally accurate and situationally relevant.

Tech Stack
Backend
Language: Java 17
Framework: Spring Boot 3.x
Communication: REST API, RestTemplate with Timeout extensions
AI Layer
Language: Python 3.10+
Framework: FastAPI
Model: Google Gemini API
OCR: EasyOCR, PyMuPDF (fitz)
Database
Vector Store: ChromaDB
Relational: H2 (Development) / PostgreSQL (Production ready)
Frontend
Framework: Next.js 14 (App Router)
Styling: Vanilla CSS, Framer Motion
Icons: Lucide React
Project Structure
lawmate/
├── backend/                # Python AI Service
│   ├── llm/                # Generator and LLM utility logic
│   ├── retrieval/          # ChromaDB and Search logic
│   ├── rules/              # Rule Engine and statutory mappings
│   ├── utils/              # OCR, PDF extraction, and common tools
│   └── main.py             # FastAPI entry point
├── frontend/               # Next.js Application
│   ├── app/                # App Router pages and components
│   └── context/            # Persona and State management
├── java-backend/           # Spring Boot Orchestration Layer
│   └── src/main/java/      # Java Service logic
├── scripts/                # Data Preparation Pipeline
│   └── pipeline/           # Chunking and Vector Ingestion scripts
└── storage/                # Raw and processed legal datasets
Setup Instructions
1. Repository Setup
Clone the repository and create a .env file in the root directory.

git clone https://github.com/ruthvik/lawmate.git
cd lawmate
echo "GEMINI_API_KEY=your_api_key_here" > .env
2. Vector Database Setup
Since the legal corpus and indexed database are not included in the repository, you must run the data pipeline to initialize your local ChromaDB instance.

Place your raw PDF statutes in storage/raw_documents/.
Run the ingestion script to convert PDFs to searchable text:
python scripts/pipeline/ingest_documents.py
Run the chunking script to create semantic legal blocks:
python scripts/pipeline/build_chunks.py
Run the indexing script to embed and save to ChromaDB:
python scripts/pipeline/index_chroma.py
3. Python AI Service
cd backend
pip install -r requirements.txt
python -m spacy download en_core_web_sm
uvicorn main:app --host 0.0.0.0 --port 8000
4. Java Backend
cd java-backend
mvn clean install
mvn spring-boot:run
5. Frontend
cd frontend
npm install
npm run dev
Workflow
User Query: The user asks a question in the Next.js UI.
Orchestration: The request hits the Java Backend, which attaches user context (persona, jurisdiction).
Intent Detection: The Python AI Service runs the query through the Rule Engine to find statutory anchors.
Context Retrieval: The Retriever searches ChromaDB for the top-K relevant statutory sections.
Generation: The Generator combines the anchors, retrieved context, and user history to create a response.
Delivery: The final response is streamed back to the user with full citations.
Example Output
User Query: "What happens if the police don't file my FIR?"
LawMate Response:
You have a strict legal right to have your report recorded.

The Rule for Refusal
Under Section 173 of the Bharatiya Nagarik Suraksha Sanhita (BNSS), the police are required to record your information if it describes a serious crime.

Your Tactical Steps:
Send it in writing: If the officer refuses, send the substance of your complaint in writing to the Superintendent of Police (SP) via Registered Post.
Magistrate Filing: If the SP also does not act, you can file a complaint directly before a Magistrate under Section 175(3) of the BNSS.
Get Proof: Keep the post receipt as your "Paper Trail."
Evaluation & Research Angle
Performance Metrics
Precision@3: Evaluated at 88% for statutory retrieval accuracy.
Clarity Score: Measured using the Flesch-Kincaid Grade Level; LawMate consistently scores highly for readability.
Latency: End-to-end response time averaged at 2.4s (standard) and 12s (full PDF OCR).
Research Focus: Absolute Clarity
Our primary research focus is the "Absolute Clarity Protocol"—a methodology for constrained LLM generation that prioritizes tactical advice over theoretical legal theory. This is achieved through prompt-engineered persona enforcement and a "Banned Word List" evaluated during the fine-tuning phase.

Limitations
Hallucination Risk: Despite RAG, the LLM may occasionally misinterpret the relationship between two conflicting laws.
Scanned Document Quality: OCR performance drops significantly with low-resolution or handwritten notices.
Statutory Updates: The model depends on the frequency of vector store updates to reflect the latest legal amendments.
Future Work
Multi-lingual Support: Extending the Absolute Clarity Protocol to Hindi and regional Indian languages.
Case-Law Integration: Incorporating a larger corpus of High Court and Supreme Court precedents.
Automated Filing: Generating drafted response letters and legal forms directly from the AI analysis.
License
Distributed under the MIT License. See LICENSE for more information.
