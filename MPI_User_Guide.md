# MPI Knowledge Preservation Repository (KPR) User Guide

Welcome to the Management Practice Insights (MPI) Knowledge Preservation Repository (KPR). This platform-independent, machine-readable repository serves as the complete institutional memory and functional replacement for the original MPI PDF collection. 

Use this guide to navigate the repository files, query specific concepts, design AI prompts, and extract strategic insights.

---

## 1. WHAT IS CONTAINED IN THE REPOSITORY

The repository consists of 8 separate, complementary deliverables designed for both humans and AI agents:

| File Name | Format | Primary Purpose | Targeted User |
|---|---|---|---|
| **[MPI_Knowledge_Base.md](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Knowledge_Base.md)** | Markdown | Master text repository (13 detailed sections of concepts, frameworks, cases, research opportunities). | Humans, Custom GPTs, Claude Projects, NotebookLM |
| **[MPI_Article_Registry.csv](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Article_Registry.csv)** | CSV | Structured spreadsheet containing core metadata and abstracts for all articles. | Data analysts, RAG pipeline ingest systems |
| **[MPI_Retrieval_Index.csv](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Retrieval_Index.csv)** | CSV | Rapid-search indexing tables by topic, concept, framework, case, author, industry, and function. | Search engines, developers, prompt engineers |
| **[MPI_Article_Directory.csv](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Article_Directory.csv)** | CSV | Quick-reference directory mapping business problems to the most relevant article. | Managers, business practitioners |
| **[MPI_Knowledge_Graph.json](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Knowledge_Graph.json)** | JSON | Machine-readable graph structure linking articles, concepts, frameworks, cases, and themes. | Graph databases (Neo4j), RAG developers, agents |
| **[MPI_Knowledge_Base.json](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Knowledge_Base.json)** | JSON | Complete structured database containing all repository text, registries, and assets in JSON. | LLM API pipelines, developers, RAG systems |
| **[MPI_GPT_System_Prompt.md](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_GPT_System_Prompt.md)** | Markdown | Reusable prompt to turn standard LLMs into an expert MPI Advisor. | Custom GPT creators, Claude Project builders |
| **[MPI_User_Guide.md](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_User_Guide.md)** | Markdown | Core entry point explaining repository navigation and usage. | All users |

---

## 2. NAVIGATION & INFORMATION RETRIEVAL

### Scenario A: You are a Manager with a Specific Business Problem
1. Open the **[MPI_Article_Directory.csv](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Article_Directory.csv)**.
2. Scan the **Why_Read** column to identify which Article ID matches your current challenge (e.g., remote employee monitoring, agile IT project delays, or marketplace scaling barriers).
3. Once you have the Article ID (e.g., `MPI-002`), open **[MPI_Knowledge_Base.md](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Knowledge_Base.md)**:
   * Go to **Section 7 (Decision Library)** for diagnostic questions and red flags.
   * Go to **Section 6 (Case Study Library)** to read how peer firms (e.g., IBM, Amazon, Samsung) handled the challenge.

### Scenario B: You are a Developer Building a RAG/AI Agent System
1. Ingest **[MPI_Knowledge_Base.json](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Knowledge_Base.json)** into your document store. Every object has source attribution, ensuring precise citations.
2. Ingest **[MPI_Knowledge_Graph.json](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Knowledge_Graph.json)** into a graph database (such as Neo4j) to support semantic path traversal queries (e.g., finding all cases that `USES_FRAMEWORK` -> `FW-TECH-THREE`).
3. Load **[MPI_GPT_System_Prompt.md](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_GPT_System_Prompt.md)** as the system prompt for your agent.

### Scenario C: You are a Prompt Engineer or Researcher
1. Open **[MPI_Retrieval_Index.csv](file:///c:/Users/Amit%20Jain/Downloads/MPI%20articles/MPI_Retrieval_Index.csv)**.
2. Filter the index tables by **Concept**, **Framework**, **Case**, **Industry**, or **Function** to locate which articles share links. This supports targeted prompt injection and analysis.

---

## 3. CORE CONTENT CHEAT SHEET

### Major Themes
* **Wise & Responsible Innovation**: Deploying technology, design, and ecosystems ethically, balancing efficiency with human trust and sustainability.
* **Operational Excellence**: Executing complex projects (like agile IT) dynamically, matching control structures to project risk.

### Major Concepts
* **Design Thinking as a Dynamic Capability** (`MPI-001`): Structuring design as an innate, self-renewing organizational capability rather than an ad-hoc project.
* **Tool vs. Proxy vs. Ensemble Views** (`MPI-002`): Evaluating technology through functional efficiency (Tool), employee trust (Proxy), and social-legal compliance (Ensemble).
* **Control Ambidexterity** (`MPI-004`): Dynamically choosing and shifting between project management styles based on risk.
* **Statistical Discrimination** (`MPI-005`): Marketplace search and visibility barriers that exclude minority or underrepresented sellers.

### Major Frameworks
1. **Eight-Element Design Integration Model** (`MPI-001`): Strategic Orientation, HR, Deployment, Activities, Tangible Results, Capitalization, Expertise, Diffusion.
2. **Three-Lens Tech Framework** (`MPI-002`): Diagnostic questions to balance automation with trust.
3. **Three-Phase Ecosystem Roadmap** (`MPI-003`): Ecosystem Setup (Ideation), Ecosystem Modelling (Experimentation), Ecosystem Expansion (Translation).
4. **Agile Control Ambidexterity 2x2 Grid** (`MPI-004`): Landscaper, Buddy, Detective, Commander styles.
5. **Platform Design Solution Matrix** (`MPI-005`): Actionable evaluation of quality signals, audits, endorsements, partnerships, and reporting.

---

## 4. EXAMPLE APPLICATIONS

### A. Practitioner Application (Manager/Consultant)
* **Goal**: Select the right management style for a new software project.
* **Example Questions to Ask the GPT/Gemini Agent**:
  * *"We are building an incremental update to a highly regulated medical device app. What agile project style should we adopt based on MPI-004?"*
  * *"Our company is facing remote worker 'productivity paranoia.' What diagnostic questions should our HR leadership ask based on the Three-Lens framework in MPI-002?"*
  * *"We want to scale our digital marketplace and introduce a premium badge. What are the quality gate risks and neighbor impact metrics based on Airbnb Plus studies in MPI-005?"*

### B. Research Application (Scholar/Student)
* **Goal**: Conduct a literature synthesis or design a dissertation outline.
* **Example Research Tasks**:
  * *Analyze the causal relationships between platform design choices and microentrepreneur marketplace visibility, drawing from MPI-005 and MPI-002.*
  * *Map out how the concept of 'trust' manifests differently in internal HR automated systems (MPI-002) vs. external multi-stakeholder innovation ecosystems (MPI-003).*
  * *Investigate the research opportunities in control ambidexterity (MPI-004) specifically focusing on cognitive style switching.*

### C. Teaching Application (Educator)
* **Goal**: Design a syllabus or plan an executive education case discussion.
* **Example Teaching Tasks**:
  * *Draft a 90-minute classroom lesson plan comparing the ecosystem coordination failure in Masdar City with the success of the Sree Chitra heart valve project, utilizing Sections 6, 8, and 10 of MPI_Knowledge_Base.md.*
  * *Create a role-play activity for MBA students where they represent the Tool, Proxy, and Ensemble views during an AI HR platform implementation (refer to MPI-002).*
  * *Develop a case study discussion prompt testing students on the misconception that design thinking is only for creative professionals (refer to Intuit Catalysts in MPI-001).*
