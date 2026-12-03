# Agentic-AI-Applications-for-Healthcare-Administration-on-AWS-with-LangChain-LangGraph-CrewAI
Create SageMaker execution role access to Amazon Bedrock and set up SageMaker Studio. Work through six notebooks: LangChain chains and agents, memory management, RAG pipeline over Medicare &amp; You handbook, LangGraph state machines, CrewAI agent teams, and framework comparison

Hi there, I'm Anthony Jennings 👋

### Cloud & Agentic AI Engineer | AWS • Amazon Bedrock • LangGraph • RAG Systems

I architect and build stateful, auditable agentic AI workflows on AWS—specializing in regulated domains like healthcare administration where deterministic guardrails, retrieval accuracy, and compliance audit trails are non-negotiable.
```mermaid
flowchart TD
    User(["Member / Compliance Reviewer"]) --> SageMaker

    subgraph AWS_Cloud ["AWS Cloud (us-east-1)"]
        subgraph Compute ["Amazon SageMaker AI"]
            SageMaker["SageMaker Studio JupyterLab<br/>(ml.t3.medium • 20 GB Storage)<br/>Kernel: Python (agentic-lab)"]
        end

        IAM["AWS IAM Execution Role<br/>(AmazonBedrockFullAccess)"] -.->|Authenticates & Authorizes| SageMaker
        IAM -.->|Grants Access| AWS_Bedrock

        subgraph Orchestration ["Agentic Orchestration Stack"]
            LangChain["LangChain Core & LCEL<br/>(Prompts, @tools: Part B Penalty & Coverage, Parsers)"]
            LangGraph["LangGraph State Machine<br/>(NoticeState, Conditional Routing, Time-Travel)"]
            CrewAI["CrewAI Multi-Agent Layer<br/>(Writer, Privacy & Compliance Reviewer, LaunchVerdict)"]
            
            LangChain <--> LangGraph
            LangGraph <--> CrewAI
        end

        SageMaker --> Orchestration

        subgraph Guardrails ["Routing & Control Flow"]
            Router{"Clinical Scope<br/>Classifier"}
            Escalation["Fixed Clinical Escalation<br/>(Zero LLM Call)"]
            Loop["Compliance Check & Revise Loop<br/>(Max Recursion Limit = 4)"]
        end

        LangGraph --> Router
        Router -- "Clinical / Out-of-Scope" --> Escalation
        Router -- "Benefits / Admin Query" --> Loop

        subgraph AWS_Bedrock ["Amazon Bedrock (us-east-1)"]
            NovaPro["amazon.nova-pro-v1:0<br/>(Reasoning, Generation & CrewAI LLM)"]
            TitanEmbed["amazon.titan-embed-text-v2:0<br/>(Document Chunk Vector Embeddings)"]
        end

        subgraph Storage ["Persistence & Knowledge Layer"]
            SQLite[("SQLite Checkpointer<br/>(memory.db • Thread Isolation & Replay)")]
            Chroma[("ChromaDB Vector Store<br/>(Benefits Handbook + Page Citations)")]
        end

        Orchestration <--> NovaPro
        LangChain <--> TitanEmbed
        TitanEmbed -->|Indexes Chunks| Chroma
        LangGraph <--> SQLite
        LangChain <--> Chroma
    end
```
### 🚀 Featured Project: Agentic AI for Healthcare Administration on AWS

An end-to-end multi-framework implementation deployed in **Amazon SageMaker Studio** (`us-east-1`) powered by **Amazon Nova Pro** (`amazon.nova-pro-v1:0`) and **Amazon Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`) on **Amazon Bedrock**[cite: 1].

* **Core Capabilities & Architecture:**
  * **LCEL Chains & Tool Calling (`LangChain`):** Built composable runnables with custom `@tool` decorators for Medicare Part B late penalty calculations and durable medical equipment coverage checks[cite: 1, 2].
  * **Durable Memory & Context Engineering:** Implemented thread-isolated conversational memory using `SqliteSaver` (`memory.db`), token-budget trimming, and rolling summarization to preserve scope guardrails[cite: 1, 3].
  * **Grounded RAG Pipeline (`ChromaDB`):** Indexed member benefits handbooks with page-level citation middleware and tested similarity, MMR, and score-threshold retrieval strategies[cite: 1, 4].
  * **Stateful Workflows & Guardrails (`LangGraph`):** Engineered conditional routing nodes to block out-of-scope clinical inquiries without model calls, fan-out/fan-in parallelism, recursion limits, and checkpoint time-travel replay[cite: 1, 5].
  * **Multi-Agent Governance (`CrewAI`):** Orchestrated sequential and hierarchical specialist crews with Pydantic-structured compliance verdicts (`LaunchVerdict`)[cite: 1, 6].

---

### 🛠️ Tech Stack & Cloud Ecosystem

| Category | Technologies |
| :--- | :--- |
| **Cloud & AI Infrastructure** | Amazon Bedrock, Amazon SageMaker Studio (JupyterLab), AWS IAM, Amazon S3, AWS Lambda, Amazon API Gateway |
| **Foundation Models** | Amazon Nova Pro, Amazon Titan Text Embeddings V2 |
| **Agentic Frameworks** | LangChain (`langchain-core`, `langchain-aws`), LangGraph, CrewAI |
| **Data & Vector Storage** | ChromaDB, SQLite (`SqliteSaver`), Pandas |
| **Languages & Tooling** | Python, Bash, Git/GitHub, Markdown, Mermaid.js |

---

### 📊 Framework Engineering Principles

* **LangChain** for linear model composition and deterministic tool execution[cite: 7].
* **LangGraph** for regulated workflows requiring conditional branching, structural scope guardrails, retries, and replayable audit state[cite: 5, 7].
* **CrewAI** for multi-perspective specialist collaboration and pre-launch compliance reviews paired with human-in-the-loop sign-off[cite: 6, 7].

---

### 📫 Connect With Me

* **GitHub:** [github.com/your-username](https://github.com/your-username)
* **LinkedIn:** www.linkedin.com/in/anthony-jennings-306a65157
* **Portfolio / Email:** your.email@example.com


    

   
    
    
   





       

    
---

