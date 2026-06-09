# LiveBetter T4.4 — Wiki & LLM Virtual Assistant

This directory is specifically for work on **T4.4** of the LiveBetter Project.

---

## 1. Background and General Project Objectives

Europe's building stock stands as a testament to its uniqueness and rich cultural heritage, yet beneath its historic facades lies a growing problem. Over 85% of these buildings were constructed before 2001, and most will still be in use by 2050. Many are energy-inefficient, relying on fossil fuels and outdated technologies, which contribute to **40% of the EU's energy consumption** and **35% of its greenhouse gas emissions**. However, the EU's renovation rate remains low at just 1% per year, with deep renovations (those capable of achieving over 60% energy savings) performed on only 0.2% of the building stock annually — insufficient to meet the ambitious goals set by the EU Renovation Wave strategy and other climate targets.

The increasing digitization of buildings is generating vast amounts of data, driven by advanced ICTs such as IoT, AI, Big Data, and Distributed Ledger Technologies (DLT). This shift towards smart buildings offers a significant opportunity to tackle inefficiencies through data-driven insights. The EC has established and continues promoting the **EU Building Stock Observatory (BSO)** as a crucial tool to provide transparent and reliable data on the EU's building stock.

Despite the abundance of data, the full potential of building digitalization remains untapped. Inconsistent methodologies, tools, data models, and siloed approaches prevent seamless integration across the EU building sector. Building stakeholders often lack the necessary ICT expertise to fully leverage these technologies.

### The LiveBetter Hub

**LiveBetter** will establish the **Standardized Common European Digital Buildings Hub (LiveBetter Hub)** — a dynamic digital environment integrating a high-performance, Data Space-compliant structuring mechanism for quality assurance and data sharing, as well as 15 market-ready, AI-based services.

The LiveBetter Hub will be compliant with the EU BSO and facilitate secure access to high-quality data and services for:

- **CERTIFICATION** — Accurate, reliable, dynamic EPCs
- **INSPECTION** — Digital building inspections
- **PERFORMANCE** — Digital Twin-based performance-vs-comfort building management
- **RENOVATION** — Renovation planning and financing
- **ACTIVATION** — Flexible, Demand Response (DR)-ready buildings

The Hub leverages and extends data-driven tools and models from **24 past and ongoing EU-funded projects** (BD4NRG, BUILDON, BUILDSPACE, DATAWISE, DEDALUS, DIGIBUILD, ENERGATE, ENERSHARE, ENPOWER, HEDGE-IoT, iEPB, InEExS, I-NERGY, INHERIT, MATRYCS, METABUILD, MODERATE, OneClickRENO, OptEEmAL, P2Endure, ReLIFE, renovEU, SRI-ENACT, Syn.ikia). The services address **6 unique Business Cases (BCs)**, tested across 6 End-user Groups covering the building value chain (building owners, construction companies, financial institutions, occupants, energy utilities, local authorities, and academia energy experts).

LiveBetter also offers tailored training materials and capacity-building activities, especially for non-tech and hard-to-reach building stakeholders. The Hub supports market adoption through innovative financing schemes, business models, a **Community of Practice (CoP)**, and Building Clinics.

LiveBetter aligns with key EU strategies: the EU Renovation Wave, the revised EPBD, and the New European Bauhaus initiative.

### Core Architecture

The Hub manages four internal pillars: **Services**, **Data**, a **Virtual Assistant**, and a **Community of Practice**. It utilizes Decentralized Smart Contracts for secure and transparent interactions.

#### The Data Engine (SO1)

- Uses a **Common Data Model** to ingest, transform, and integrate raw data
- Data stored in a structured **Data Warehouse** with strict governance
- Compliant with the **EU Building Stock Observatory (BSO)** (SO4)

#### Actionable Services

Five core services addressing 6 distinct Business Cases:

- **CERTIFICATION** — Generating accurate and dynamic EPCs
- **INSPECTION** — Facilitating digital building inspections
- **PERFORMANCE** — Using Digital Twins to optimize building management
- **RENOVATION** — Assisting with planning and financing of building upgrades
- **ACTIVATION** — Enabling flexible, Demand Response-ready buildings

#### Stakeholder & Community Integration (SO5 & SO6)

- **Target Audience** — 6 End-user Groups covering the building value chain (building managers, construction companies, financiers, tenants, electricity suppliers, local authorities)
- **Capacity Building** — Community of Practice (SO6) engaging users via workshops, training sessions, policy events, and Building Clinics

---

## 2. Background about WP4

WP4 consists of 4 tasks. LiveBetter will establish a Common European Digital Buildings Hub (the LiveBetter Hub — KER5), a dynamic digital environment designed to facilitate the provision, access, and exchange of high-quality building data, AI-driven services, data structuring mechanisms, and training material (input by SO6).

Key aspects:

- **Modular and scalable architecture** facilitating secure, decentralized transactions
- **EU BSO integration** (T4.1) — full compliance with the EPBD, market-driven community of data providers
- **Interoperability** — smooth data exchange between platforms, GDPR compliance, secure API access
- **Decentralized smart contracts** (T4.2) — leveraging InEExS for secure data sharing and trust generation
- **EU BSO Database aggregation** (T4.3) — data transformation and compliance with EU BSO standards
- **Virtual Wiki-like assistant** (T4.4) — LLM-powered, offering real-time support and documentation on platform functionalities, APIs, and compliance requirements

---

## 3. Special Focus on T4.4

### Implementation Phases

#### Phase 1: Structural Design & Content Mapping (The "Wiki" Foundation)

- Create a hierarchical **Content Tree**
- Use a Docs-as-Code tool like **Docusaurus** or **MkDocs**
- Initial Content Seeding

#### Phase 2: Knowledge Extraction & Vectorization

- Develop a script to parse the Wiki's files
- **Chunking Strategy** — break documentation into semantic chunks
- **Vector Database** (ChromaDB) and **Embeddings Generation** — turn text into mathematical vectors

#### Phase 3: AI Logic & System Prompt Optimization

- **RAG Implementation** — User Query → Vector Search → Context Retrieval
- **System Prompt Engineering** — instructions and restrictions
- **Cross-Referencing** — ensure the LLM provides specific Wiki URLs

#### Phase 4: LLM Server & Backend Implementation

- Deploy Llama 3, Mistral, or Gemma via **Ollama** or **vLLM**
- Build a **FastAPI** or Flask wrapper for requests between Frontend and Vector DB/LLM
- Implement a translation layer or use a multilingual embedding model for EU partner languages

#### Phase 5: Frontend Integration & Final Roll-out

- Add the Virtual Assistant as a floating chat widget on the Wiki pages

---

## 4. Info about Wiki Tooling (Reference Notes)

> **Note:** The approach below (MediaWiki) was explored but the project will use a **Docs-as-Code** approach (MkDocs) instead. Kept here for reference.

### MediaWiki Overview

MediaWiki is free and open-source software maintained by the Wikimedia Foundation. Written in PHP, it uses MySQL/MariaDB as its database.

- **Official site:** <https://www.mediawiki.org/wiki/Download>
- **Git repository:**

```bash
git clone https://gerrit.wikimedia.org/r/mediawiki/core.git mediawiki
```

### Basic Installation Steps (Debian/Ubuntu)

```bash
# Install dependencies
sudo apt update
sudo apt install apache2 mysql-server php php-mysql php-intl php-xml php-mbstring git

# Get MediaWiki
cd /var/www/html
git clone https://gerrit.wikimedia.org/r/mediawiki/core.git mediawiki
cd mediawiki
git checkout REL1_41  # Use a stable release branch

# Set permissions
sudo chown -R www-data:www-data /var/www/html/mediawiki
```

Then:

1. Start Apache and MySQL:

   ```bash
   sudo service apache2 start
   sudo service mysql start
   ```

2. Open `http://localhost/mediawiki` in your browser
3. Follow the web installer to configure the database and admin account
4. Download the generated `LocalSettings.php` and place it in the MediaWiki root

### Wikisource-Like Extensions

- **ProofreadPage** — page-by-page transcription of scanned works
- **PdfHandler** — display PDF pages
- **CommonsMetadata** — metadata integration
- **VisualEditor** — WYSIWYG editing

```bash
cd extensions
git clone https://gerrit.wikimedia.org/r/mediawiki/extensions/ProofreadPage.git
echo "wfLoadExtension( 'ProofreadPage' );" >> ../LocalSettings.php
```

### Documentation Links

- MediaWiki manual: <https://www.mediawiki.org/wiki/Manual:Contents>
- Wikisource setup notes: <https://www.mediawiki.org/wiki/Extension:ProofreadPage>
