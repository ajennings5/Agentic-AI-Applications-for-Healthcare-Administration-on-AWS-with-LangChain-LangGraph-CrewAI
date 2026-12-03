# Agentic-AI-Applications-for-Healthcare-Administration-on-AWS-with-LangChain-LangGraph-CrewAI
Create SageMaker execution role access to Amazon Bedrock and set up SageMaker Studio. Work through six notebooks: LangChain chains and agents, memory management, RAG pipeline over Medicare &amp; You handbook, LangGraph state machines, CrewAI agent teams, and framework comparison

Hi there, I'm Anthony Jennings 👋

### Cloud & Agentic AI Engineer | AWS • Amazon Bedrock • LangGraph • RAG Systems

I architect and build stateful, auditable agentic AI workflows on AWS—specializing in regulated domains like healthcare administration where deterministic guardrails, retrieval accuracy, and compliance audit trails are non-negotiable.

stateDiagram-v2
    [*] --> InputState : Member / Admin Query\n(Thread ID attached)
    
    state "Checkpoint: Pre-Classify" as CP1
    InputState --> CP1
    CP1 --> ClassifyNode : classify_intent()

    state ClassifyDecision <<choice>>
    ClassifyNode --> ClassifyDecision : Conditional Edge\n(route_by_scope)

    ClassifyDecision --> ClinicalEscalation : Clinical / Medical Advice\n(Out of Scope)
    ClinicalEscalation --> [*] : Fixed Escalation Response\n(Zero LLM Call)

    ClassifyDecision --> AgentReasoning : Benefits / Admin / Notice Query
    
    state "Checkpoint: Pre-Agent" as CP2
    AgentReasoning --> CP2 : Invoke amazon.nova-pro-v1:0\n(add_messages reducer)

    state ToolDecision <<choice>>
    CP2 --> ToolDecision : Check tool_calls & recursion_limit <= 4

    ToolDecision --> ExecuteTools : tool_calls present
    state ExecuteTools {
        [*] --> FanOut
        FanOut --> CoverageTool : check_service_coverage
        FanOut --> PenaltyTool : calculate_part_b_late_penalty
        FanOut --> RAGTool : retrieve_handbook_chunks
        CoverageTool --> FanIn
        PenaltyTool --> FanIn
        RAGTool --> FanIn
        FanIn --> [*]
    }
    ExecuteTools --> AgentReasoning : Append ToolMessages\n(Loop back)

    ToolDecision --> RespondNode : No tool_calls\n(Final synthesis ready)
    ToolDecision --> RunawayGuard : Recursion limit (4) reached
    RunawayGuard --> [*] : Graceful Termination

    state "Checkpoint: Pre-Respond (Time-Travel Replay Target)" as CP3
    RespondNode --> CP3 : Format NoticeState / Final Reply
    CP3 --> [*] : Persist to SQLite (memory.db)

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

