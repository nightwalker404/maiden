MAIDEN

───

THE ASHEN ACCORD
In the fading light of the offline world, knowledge is the only flame that keeps the hollow entropy at bay. MAIDEN is an Ashen-class metadata orchestrator—a solemn vow to impose order upon the disparate scrolls, tomes, and archives gathered in the dark. It does not forgive disorganization; it transcends it.

───

ARCHITECTURAL DOMAINS

[Raw Ingestion] 
       │
       ▼
[Excision Engine] ──(Bit-Exact Pruning)──► [The Abyss (Duplicates)]
       │
       ▼
[The Decision Core]
       ├──► [Canonical Routing] ──► (PostgreSQL Ledger)
       │
       └──► [Semantic Vectorization] ──► (pgvector Space)


1. Ingestion & Excision (The Ashen Rite)
Raw files are gathered into an immutable intake repository. The first duty is the excision of redundancy. Utilizing cryptographic checksums (BLAKE3), the engine identifies exact duplicates, casting them into an abyss of quarantine to preserve precious local storage.

2. The Decision Core (Categorical Judgement)
Stripped of noise, the remaining artifacts face the Decision Core. Guided by localized decision services (Ollama/Local LLMs), the engine discerns the true nature of each text—routing architecture to its rightful domain and segregating mere documentation from foundational lore.

3. Semantic Vectorization (The Eyes of the Fire Keeper)
For scrolls stripped of titles or cursed with cryptic designations, the system extracts the essence of the text. Through local embedding models, the first strata of the document are mapped into a high-dimensional vector space (pgvector). Even when the title is lost, the knowledge remains retrievable through semantic communion.

4. The Ledger (PostgreSQL Core)
The final sanctuary is a relational monolith. PostgreSQL serves as the singular source of truth, binding the physical location of the artifact, its canonical nomenclature, and its vector embedding into a unified schema.

───

THE TOOLCHAIN

• Ingestion & Hashing:fd, b3sum
• Metadata Extraction:exiftool, poppler-utils
• Routing & Logic: Local LLM / Decision Service via Go
• Storage & Vectorization: PostgreSQL + pgvector
• Offline Discovery:ripgrep-all (rga)

───

USAGE

To kindle the fire and begin the orchestration of your local archives:

bash
# Initialize the Ashen Ledger
maiden init --storage /path/to/postgresql

# Begin the Rite of Ingestion and Deduplication
maiden ingest --source /path/to/raw_books --target /path/to/sanctuary

# Execute Semantic Alignment for untitled scrolls
maiden vector-align --model llama3-local


───

COVENANT
May the flames guide your research, and may your local archives never hollow out.

