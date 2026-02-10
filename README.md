# AI Text-to-SQL RAG Agent — System Diagrams

> Control Flow, Failure Paths, and System Boundaries

---

## Table of Contents

1. [High-Level System Architecture](#1-high-level-system-architecture)
2. [End-to-End Request Flow](#2-end-to-end-request-flow)
3. [Intent Detection Pipeline](#3-intent-detection-pipeline)
4. [Request Routing & Handler Dispatch](#4-request-routing--handler-dispatch)
5. [SQL Agent — Text-to-SQL Pipeline](#5-sql-agent--text-to-sql-pipeline)
6. [RAG Retrieval System (Schema + Knowledge)](#6-rag-retrieval-system-schema--knowledge)
7. [Security & Access Control Boundaries](#7-security--access-control-boundaries)
8. [Failure Paths & Error Recovery](#8-failure-paths--error-recovery)
9. [Streaming Response Flow](#9-streaming-response-flow)
10. [Conversation & Follow-Up Flow](#10-conversation--follow-up-flow)
11. [System Boundary Map](#11-system-boundary-map)

---

## 1. High-Level System Architecture

This diagram shows the major system boundaries and how external services connect.

```mermaid
graph TB
    subgraph "Client Layer"
        USER[("👤 User<br/>(Browser)")]
    end

    subgraph "Application Layer"
        API["Web API<br/>Streaming Endpoint"]
        ORCH["AI Orchestrator"]
        INTENT["Intent Detection<br/>Pipeline"]
        ROUTER["Request Router"]
    end

    subgraph "Handler Layer"
        CHAT["Chat Handler"]
        SQL["Data Query Handler"]
        EXPORT["Export Handler"]
    end

    subgraph "AI Engine"
        SQLAGENT["SQL Agent<br/>(Text-to-SQL)"]
        RBAC["Role-Based<br/>Access Control"]
        VALIDATOR["SQL Validator"]
    end

    subgraph "RAG Layer"
        SCHEMA_RAG["Schema RAG<br/>(Table Structures)"]
        KB_RAG["Knowledge RAG<br/>(Business Rules)"]
        EMBED["Embedding Service"]
    end

    subgraph "External Services"
        LLM["LLM Provider<br/>(Language Model)"]
        VECTOR[("Vector Database<br/>(Similarity Search)")]
        DB_RO[("Read-Only<br/>Database")]
        DB_RW[("Primary Database<br/>(Conversation Storage)")]
    end

    USER -->|"Natural Language Question"| API
    API --> ORCH
    ORCH --> INTENT
    INTENT -->|"Classified Intent"| ROUTER
    ROUTER --> CHAT
    ROUTER --> SQL
    ROUTER --> EXPORT
    CHAT --> LLM
    CHAT --> KB_RAG
    SQL --> SQLAGENT
    EXPORT --> SQLAGENT
    SQLAGENT --> RBAC
    SQLAGENT --> SCHEMA_RAG
    SQLAGENT --> LLM
    SQLAGENT --> VALIDATOR
    SQLAGENT -->|"SELECT only"| DB_RO
    SCHEMA_RAG --> EMBED
    KB_RAG --> EMBED
    EMBED --> LLM
    SCHEMA_RAG --> VECTOR
    KB_RAG --> VECTOR
    API -->|"Store Conversations"| DB_RW
    API -->|"NDJSON Stream"| USER

    style USER fill:#E3F2FD,stroke:#1565C0
    style LLM fill:#FFF3E0,stroke:#E65100
    style VECTOR fill:#F3E5F5,stroke:#6A1B9A
    style DB_RO fill:#E8F5E9,stroke:#2E7D32
    style DB_RW fill:#E8F5E9,stroke:#2E7D32
    style RBAC fill:#FFEBEE,stroke:#C62828
```

---

## 2. End-to-End Request Flow

Complete lifecycle of a user message from input to response.

```mermaid
flowchart TD
    START(["User Sends Message"]) --> SEC{"Security Check:<br/>Malicious Input?"}
    
    SEC -->|"🚫 Blocked"| BLOCK["Return Security<br/>Error Response"]
    SEC -->|"✅ Safe"| SANITIZE["Sanitize Input<br/>(Remove Prompt Injections)"]
    
    SANITIZE --> DETECT["Detect Intent<br/>(5-Stage Pipeline)"]
    
    DETECT --> ROUTE{"Route by Intent"}
    
    ROUTE -->|"💬 Chat"| CHAT_H["Chat Handler"]
    ROUTE -->|"📊 Data Query"| SQL_H["Data Query Handler"]
    ROUTE -->|"📁 Export"| EXPORT_H["Export Handler"]
    ROUTE -->|"❓ Clarification"| CLARIFY["Return Clarification<br/>Question to User"]
    
    CHAT_H --> KB{"Knowledge Base<br/>Can Answer?"}
    KB -->|"Yes"| KB_RESP["Generate Response<br/>from Knowledge Base"]
    KB -->|"No"| LLM_CHAT["Generate Response<br/>via LLM"]
    
    SQL_H --> SQLAGENT["SQL Agent Pipeline<br/>(10-Step Process)"]
    SQLAGENT -->|"Success + Data"| STREAM["Stream Human-Readable<br/>Response via LLM"]
    SQLAGENT -->|"Success + Empty"| EXPLAIN["Explain Why<br/>No Results Found"]
    SQLAGENT -->|"Failed"| ERROR["Return Friendly<br/>Error Message"]
    SQLAGENT -->|"Needs Clarification"| CLARIFY2["Return Clarification<br/>(Ambiguous ID, etc.)"]
    
    EXPORT_H --> FIND_SQL{"Has Data or<br/>Prior SQL?"}
    FIND_SQL -->|"Yes"| GENERATE["Generate<br/>Excel File"]
    FIND_SQL -->|"No"| NO_DATA["'Ask for data first'"]
    
    KB_RESP --> SAVE["Save to<br/>Conversation History"]
    LLM_CHAT --> SAVE
    STREAM --> SAVE
    EXPLAIN --> SAVE
    ERROR --> SAVE
    CLARIFY --> SAVE
    CLARIFY2 --> SAVE
    GENERATE --> SAVE
    
    SAVE --> RESPOND(["NDJSON Streamed<br/>Response to User"])
    
    BLOCK --> END(["End"])
    NO_DATA --> END
    RESPOND --> END

    style BLOCK fill:#FFCDD2,stroke:#C62828
    style ERROR fill:#FFCDD2,stroke:#C62828
    style STREAM fill:#C8E6C9,stroke:#2E7D32
    style SAVE fill:#E1F5FE,stroke:#0277BD
```

---

## 3. Intent Detection Pipeline

The multi-stage pipeline that determines what the user wants.

```mermaid
flowchart TD
    INPUT["User Message +<br/>Conversation History"] --> S0

    subgraph "Stage 0: Conversation State"
        S0{"Is this a follow-up?<br/>(yes/no/ok/show more)"}
        S0 -->|"'Yes' detected"| RESOLVE_STATE["Map to Previous<br/>Offered Action<br/>(export / details)"]
        S0 -->|"'No' detected"| DECLINE["Acknowledge<br/>Declined Action"]
    end

    S0 -->|"Not a follow-up"| S2

    subgraph "Stage 1: Domain Entity Resolution"
        S2["Detect Domain Entities<br/>(timesheets, contracts,<br/>vendors, employees, etc.)"]
        S2 --> S2_OUT["Extract: Primary Entity,<br/>Statuses, Identifiers"]
    end

    S2_OUT --> S3

    subgraph "Stage 2: LLM Semantic Classification"
        S3["Send to LLM with<br/>Few-Shot Examples"]
        S3 --> S3_OUT{"LLM Determines Intent"}
        S3_OUT -->|"data"| DATA_INTENT["Data Query<br/>(Confidence Score)"]
        S3_OUT -->|"chat"| CHAT_INTENT["Conversational<br/>(Confidence Score)"]
        S3_OUT -->|"export"| EXPORT_INTENT["Export Request<br/>(Confidence Score)"]
    end

    DATA_INTENT --> S4
    CHAT_INTENT --> S4
    EXPORT_INTENT --> S4

    subgraph "Stage 3: Ambiguity Detection"
        S4{"Is the intent<br/>ambiguous?"}
        S4 -->|"Yes"| NEED_CLARIFY["Generate Clarification<br/>Question"]
        S4 -->|"No"| CONFIDENT["Proceed with<br/>Detected Intent"]
    end

    subgraph "Stage 4: Final Output"
        CONFIDENT --> FINAL["Build Structured<br/>Intent Result"]
        NEED_CLARIFY --> CLARIFY_OUT["Return Clarification<br/>with Options"]
        RESOLVE_STATE --> FINAL
        DECLINE --> FINAL
    end

    FINAL --> OUTPUT(["Intent Object:<br/>intent, entity, confidence,<br/>is_followup, structure"])
    CLARIFY_OUT --> OUTPUT

    style S0 fill:#E8EAF6,stroke:#283593
    style S3 fill:#FFF8E1,stroke:#F57F17
    style S4 fill:#FCE4EC,stroke:#AD1457
    style OUTPUT fill:#E0F2F1,stroke:#00695C
```

---

## 4. Request Routing & Handler Dispatch

How classified intents are routed to handlers.

```mermaid
flowchart LR
    INTENT["Classified Intent"] --> ROUTER{"Router"}

    ROUTER -->|"intent = chat"| INFO["Chat Handler"]
    ROUTER -->|"intent = data"| SQLH["Data Query Handler"]
    ROUTER -->|"intent = export<br/>(follow-up)"| EXPF["Export Handler<br/>(from History SQL)"]
    ROUTER -->|"intent = export<br/>(new query)"| EXPN["Data Query Handler<br/>→ Export Handler"]
    ROUTER -->|"intent =<br/>calculation_explanation"| CALC["Chat Handler<br/>(Explain Methodology)"]

    INFO --> R1(["Chat Response"])
    SQLH --> R2(["Data + Stream"])
    EXPF --> R3(["Excel File URL"])
    EXPN --> R3
    CALC --> R4(["Explanation Text"])

    subgraph "Chat Handler Processing"
        INFO --> KB_CHECK{"Knowledge Base<br/>Relevant?"}
        KB_CHECK -->|"Yes"| KB_ANS["Answer from<br/>Knowledge Base"]
        KB_CHECK -->|"No"| LLM_ANS["Answer from LLM"]
    end

    subgraph "Data Handler Processing"
        SQLH --> RBAC_SETUP["Set User Permissions"]
        RBAC_SETUP --> AGENT["Invoke SQL Agent"]
        AGENT -->|"access_denied"| DENIED["Access Denied<br/>(Friendly Message)"]
        AGENT -->|"needs_clarification"| CLARIFY["Return Clarification"]
        AGENT -->|"success"| FORMAT["Format Results"]
        AGENT -->|"failure"| FALLBACK["Fallback<br/>Error Message"]
    end

    style ROUTER fill:#E8EAF6,stroke:#283593
    style DENIED fill:#FFCDD2,stroke:#C62828
    style CLARIFY fill:#FFF9C4,stroke:#F9A825
```

---

## 5. SQL Agent — Text-to-SQL Pipeline

The 10-step pipeline that converts natural language to SQL and executes it.

```mermaid
flowchart TD
    Q["User Question +<br/>Intent Context"] --> STEP1

    STEP1["Step 1: Permission Pre-Check<br/>Is user allowed to ask this?"]
    STEP1 -->|"🚫 Denied"| DENY["Access Denied Response"]
    STEP1 -->|"✅ Allowed"| STEP2

    STEP2["Step 2: Build Conversation Context<br/>Extract history, prior SQL"]
    STEP2 --> STEP3

    STEP3["Step 3: ID Resolution<br/>Convert business IDs to internal IDs<br/>(e.g., 'contract 2968684' → DB ID)"]
    STEP3 -->|"❓ Multiple Matches"| AMBIG["Show Disambiguation<br/>Options to User"]
    STEP3 -->|"❌ Not Found"| NOTFOUND["'I couldn't find that<br/>record' Message"]
    STEP3 -->|"✅ Resolved"| STEP4

    STEP4["Step 4: Retrieve Schemas via RAG<br/>Vector search → LLM selection"]
    STEP4 -->|"No schemas found"| NO_SCHEMA["'Please rephrase<br/>your question'"]
    STEP4 -->|"Schemas found"| STEP5

    STEP5["Step 5: Get Few-Shot Examples<br/>Similar past queries from memory"]
    STEP5 --> STEP6

    STEP6["Step 6: Generate SQL via LLM<br/>Schema + Rules + Question → SQL"]
    STEP6 -->|"Failed"| GEN_FAIL["SQL Generation Failed"]
    STEP6 -->|"Success"| STEP7

    STEP7["Step 7: Enforce Access Control<br/>Add user-specific WHERE clauses"]
    STEP7 -->|"🚫 Query Denied"| DENY2["Access Denied Response"]
    STEP7 -->|"✅ Passed (possibly modified)"| STEP8

    STEP8["Step 8: Validate SQL<br/>Safety, Semantics, Fuzzy Matching"]
    STEP8 -->|"Invalid"| VAL_FAIL["Validation Error"]
    STEP8 -->|"Valid"| STEP9

    STEP9["Step 9: Execute on Read-Only DB<br/>(Up to 3 retries with self-correction)"]
    STEP9 -->|"All retries failed"| EXEC_FAIL["Execution Error"]
    STEP9 -->|"Success"| STEP10

    STEP10["Step 10: Store in Memory<br/>Remember successful query patterns"]
    STEP10 --> RESULT(["Return: Data, SQL,<br/>Row Count, Interpretation"])

    style DENY fill:#FFCDD2,stroke:#C62828
    style DENY2 fill:#FFCDD2,stroke:#C62828
    style AMBIG fill:#FFF9C4,stroke:#F9A825
    style NOTFOUND fill:#FFF9C4,stroke:#F9A825
    style NO_SCHEMA fill:#FFCDD2,stroke:#C62828
    style GEN_FAIL fill:#FFCDD2,stroke:#C62828
    style VAL_FAIL fill:#FFCDD2,stroke:#C62828
    style EXEC_FAIL fill:#FFCDD2,stroke:#C62828
    style RESULT fill:#C8E6C9,stroke:#2E7D32
```

---

## 6. RAG Retrieval System (Schema + Knowledge)

How context is retrieved from vector databases before generating SQL or responses.

```mermaid
flowchart TD
    subgraph "Schema RAG Pipeline"
        SQ["User Question"] --> SEMBED["Generate Embedding<br/>(Text → 1536-dim Vector)"]
        SEMBED --> SVEC["Vector Similarity Search<br/>in Schema Collection"]
        SVEC --> SCANDIDATES["Top-K Candidate Tables<br/>(Ranked by Relevance)"]
        SCANDIDATES --> SCONF{"High Confidence<br/>Single Table?"}
        SCONF -->|"Yes"| SGLOSS["Check Domain Glossary<br/>(Override if Needed)"]
        SCONF -->|"No"| SLLM["LLM Selects Final Tables<br/>(Self-Consistency: 3 Rounds)"]
        SGLOSS --> SOUT["Selected Table Schemas<br/>(Columns, Types, Rules, Joins)"]
        SLLM --> SOUT
    end

    subgraph "Knowledge RAG Pipeline"
        KQ["User Question"] --> KCTX["Enhance Query with<br/>Conversation Context"]
        KCTX --> KEMBED["Generate Embedding"]
        KEMBED --> KVEC["Vector Similarity Search<br/>in Knowledge Collection"]
        KVEC --> KRANK["Score-Based Ranking<br/>(Threshold Filtering)"]
        KRANK --> KOUT["Relevant Business Rules<br/>& Domain Knowledge"]
    end

    subgraph "Embedding Service"
        SEMBED --> ECACHE{"Cached?"}
        KEMBED --> ECACHE
        ECACHE -->|"Hit"| CACHED["Return Cached<br/>Embedding"]
        ECACHE -->|"Miss"| EAPI["Call Embedding API"]
        EAPI --> ESTORE["Cache for 7 Days"]
        ESTORE --> CACHED
    end

    subgraph "Vector Database"
        SVEC --> VDB[("Vector DB<br/>(Cosine Similarity)")]
        KVEC --> VDB
    end

    SOUT --> AGENT["SQL Agent Uses<br/>Schemas for SQL Gen"]
    KOUT --> HANDLER["Chat Handler Uses<br/>Knowledge for Responses"]

    style VDB fill:#F3E5F5,stroke:#6A1B9A
    style SOUT fill:#E8F5E9,stroke:#2E7D32
    style KOUT fill:#E8F5E9,stroke:#2E7D32
    style ECACHE fill:#E1F5FE,stroke:#0277BD
```

---

## 7. Security & Access Control Boundaries

Multi-layered security model showing all defense points.

```mermaid
flowchart TD
    subgraph "Layer 1: Input Security"
        INPUT["User Input"] --> MALICIOUS{"Malicious Pattern<br/>Detection"}
        MALICIOUS -->|"SQL Injection"| BLOCK1["🚫 BLOCKED"]
        MALICIOUS -->|"XSS / Script"| BLOCK1
        MALICIOUS -->|"Destructive SQL"| BLOCK1
        MALICIOUS -->|"Schema Inspection"| BLOCK1
        MALICIOUS -->|"Credential Access"| BLOCK1
        MALICIOUS -->|"PII Requests"| BLOCK1
        MALICIOUS -->|"✅ Clean"| SANITIZE
        SANITIZE["Remove Prompt<br/>Injection Patterns"]
    end

    subgraph "Layer 2: Access Control (RBAC)"
        SANITIZE --> ROLE{"User Role"}
        ROLE -->|"Administrator"| FULL["Full Access<br/>(All Records)"]
        ROLE -->|"Admin Manager"| SCOPED1["Scoped Access<br/>(Department Data)"]
        ROLE -->|"Vendor Manager"| SCOPED2["Vendor-Restricted<br/>(Own Vendor Only)"]
        ROLE -->|"Guest"| MINIMAL["Minimal Access"]

        FULL --> SQL_MOD["Inject Role-Based<br/>WHERE Clauses<br/>into Generated SQL"]
        SCOPED1 --> SQL_MOD
        SCOPED2 --> SQL_MOD
    end

    subgraph "Layer 3: SQL Safety"
        SQL_MOD --> VALIDATE{"SQL Validation"}
        VALIDATE -->|"INSERT/UPDATE/DELETE"| BLOCK2["🚫 BLOCKED"]
        VALIDATE -->|"INFORMATION_SCHEMA"| BLOCK2
        VALIDATE -->|"Multi-Statement (;)"| BLOCK2
        VALIDATE -->|"UNION SELECT (injection)"| BLOCK2
        VALIDATE -->|"✅ Safe SELECT"| EXECUTE
    end

    subgraph "Layer 4: Database Isolation"
        EXECUTE["Execute Query"] --> READONLY[("Read-Only<br/>Database Connection")]
        READONLY --> LIMIT["Enforce 1000<br/>Row Limit"]
        LIMIT --> RESULTS["Sanitized Results<br/>(No Internal IDs Exposed)"]
    end

    BLOCK1 --> ERR1(["Error: Security Block"])
    BLOCK2 --> ERR2(["Error: Unsafe Query"])
    RESULTS --> OUTPUT(["Safe Response<br/>to User"])

    style BLOCK1 fill:#FFCDD2,stroke:#C62828
    style BLOCK2 fill:#FFCDD2,stroke:#C62828
    style READONLY fill:#E8F5E9,stroke:#2E7D32
    style OUTPUT fill:#C8E6C9,stroke:#2E7D32
```

---

## 8. Failure Paths & Error Recovery

All failure modes and how the system handles each.

```mermaid
flowchart TD
    subgraph "Input Failures"
        F1["Malicious Input<br/>Detected"] --> R1["Return security<br/>error message"]
        F2["Prompt Injection<br/>Attempt"] --> R2["Silently sanitize<br/>and continue"]
    end

    subgraph "Intent Detection Failures"
        F3["LLM Classification<br/>Fails"] --> R3["Default to<br/>'data' intent"]
        F4["Ambiguous Intent<br/>Detected"] --> R4["Ask user for<br/>clarification"]
    end

    subgraph "ID Resolution Failures"
        F5["Multiple Entities<br/>Match (Ambiguous)"] --> R5["Show all matches,<br/>ask user to pick"]
        F6["Entity Not Found<br/>in Database"] --> R6["'I couldn't find<br/>that record'"]
    end

    subgraph "Schema Retrieval Failures"
        F7["Vector DB<br/>Unreachable"] --> R7["Fall back to<br/>static schema definitions"]
        F8["No Relevant Schemas<br/>Found"] --> R8["'Please rephrase<br/>your question'"]
        F9["Embedding API<br/>Fails"] --> R9["Throw error<br/>(logged)"]
    end

    subgraph "SQL Generation Failures"
        F10["LLM Cannot<br/>Generate SQL"] --> R10["Return error<br/>with suggestion"]
        F11["Generated SQL<br/>Invalid/Unsafe"] --> R11["Request LLM<br/>to fix SQL"]
    end

    subgraph "Execution Failures"
        F12["Query Error<br/>(Attempt 1)"] --> R12A["Detect missing table →<br/>Expand schemas"]
        R12A --> R12B["LLM fixes SQL →<br/>Retry (up to 3x)"]
        F13["All Retries<br/>Exhausted"] --> R13["Return friendly<br/>error message"]
        F14["RBAC Blocks<br/>Query"] --> R14["'You don't have<br/>permission'"]
    end

    subgraph "Response Failures"
        F15["LLM Streaming<br/>Fails"] --> R15["Generate fallback<br/>table/summary response"]
        F16["Empty Results<br/>Returned"] --> R16["LLM explains why<br/>no data was found"]
        F17["Export Generation<br/>Fails"] --> R17["Return error<br/>with message"]
    end

    subgraph "Conversation Failures"
        F18["Failed to Save<br/>Messages"] --> R18["Log error,<br/>continue silently"]
    end

    style F1 fill:#FFCDD2,stroke:#C62828
    style F5 fill:#FFF9C4,stroke:#F9A825
    style F6 fill:#FFF9C4,stroke:#F9A825
    style F12 fill:#FFE0B2,stroke:#E65100
    style F13 fill:#FFCDD2,stroke:#C62828
    style R12B fill:#C8E6C9,stroke:#2E7D32
    style R3 fill:#E1F5FE,stroke:#0277BD
    style R7 fill:#E1F5FE,stroke:#0277BD
    style R15 fill:#E1F5FE,stroke:#0277BD
```

---

## 9. Streaming Response Flow

How data query results are streamed back to the user in real-time.

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant API as Web API
    participant AI as AI Orchestrator
    participant SA as SQL Agent
    participant DB as Read-Only DB
    participant LLM as Language Model

    U->>API: POST /send (Natural Language Question)
    API->>API: Security Check + Sanitize

    API->>AI: Process Message
    AI->>AI: Detect Intent (5-Stage Pipeline)
    AI->>SA: Generate & Execute SQL

    SA->>DB: Execute Query (Read-Only)
    DB-->>SA: Raw Result Rows

    SA-->>AI: Data + SQL + Metadata
    AI-->>API: Result (needs streaming)

    API->>LLM: Stream human-readable response<br/>(Question + Data + Context)

    loop Real-Time Chunks
        LLM-->>API: Token chunk
        API-->>U: {"type":"chunk","content":"..."}
    end

    API->>API: Save conversation messages
    API-->>U: {"type":"done"}

    Note over U,LLM: All responses sent as NDJSON<br/>(Newline-Delimited JSON)
```

---

## 10. Conversation & Follow-Up Flow

How the system handles multi-turn conversations and follow-up questions.

```mermaid
flowchart TD
    subgraph "Turn 1: Initial Query"
        U1["User: 'Show me submitted<br/>timesheets for November'"] --> P1["Process → SQL Agent<br/>→ Returns 47 rows"]
        P1 --> R1["AI Response: 'Found 47<br/>timesheets... Would you<br/>like to export?'"]
        R1 --> SAVE1["Save to History:<br/>• User message<br/>• AI response<br/>• SQL query<br/>• Offered action: export"]
    end

    subgraph "Turn 2: Follow-Up"
        U2["User: 'Yes'"] --> STATE["Check Conversation State"]
        STATE --> DETECT{"Previous<br/>Offered Action?"}
        DETECT -->|"export offered"| EXPORT["Route to Export Handler<br/>→ Generate Excel"]
        DETECT -->|"details offered"| DETAIL["Route to SQL Agent<br/>→ Drill Down Query"]
        DETECT -->|"no action"| NORMAL["Treat as New<br/>Data Query"]
    end

    subgraph "Turn 3: Another Follow-Up"
        U3["User: 'Show me only<br/>the ones over $5000'"] --> FOLLOWUP["Detect as Follow-Up<br/>(References Prior Query)"]
        FOLLOWUP --> REUSE["Retrieve Prior SQL<br/>from History"]
        REUSE --> MODIFY["LLM Modifies SQL<br/>Adding: WHERE amount > 5000"]
        MODIFY --> EXECUTE["Execute Modified Query"]
    end

    SAVE1 --> U2
    EXPORT --> U3
    DETAIL --> U3

    subgraph "Conversation History"
        HIST[("Stored Context:<br/>• Last SQL<br/>• Entity type<br/>• Offered action<br/>• Thought process")]
    end

    SAVE1 --> HIST
    HIST --> STATE
    HIST --> REUSE

    style HIST fill:#E1F5FE,stroke:#0277BD
    style EXPORT fill:#E8F5E9,stroke:#2E7D32
```

---

## 11. System Boundary Map

Clear boundaries between user-facing, internal, and external systems.

```mermaid
graph TB
    subgraph "TRUST BOUNDARY: User-Facing"
        direction TB
        BROWSER["Web Browser"]
        STREAM["NDJSON Stream"]
    end

    subgraph "TRUST BOUNDARY: Application Core"
        direction TB
        CONTROLLER["API Controller<br/>(Input Validation)"]
        SECURITY["Security Layer<br/>(Pattern Blocking +<br/>Prompt Sanitization)"]
        ORCHESTRATOR["AI Orchestrator"]
        INTENT_PIPE["Intent Detection<br/>Pipeline"]
        ROUTER_L["Request Router"]
        
        subgraph "Handlers"
            H_CHAT["Chat"]
            H_SQL["Data Query"]
            H_EXPORT["Export"]
        end
        
        subgraph "SQL Agent (Core Engine)"
            S_RBAC["RBAC Guard"]
            S_ID["ID Resolver"]
            S_GEN["SQL Generator"]
            S_VAL["SQL Validator"]
            S_EXEC["SQL Executor<br/>(Self-Correcting)"]
            S_PRES["Result Presenter"]
        end
        
        subgraph "RAG Engine"
            R_SCHEMA["Schema Selector"]
            R_KB["Knowledge Base"]
            R_EMBED["Embedding<br/>Service"]
        end
        
        CONV["Conversation<br/>Manager"]
        MEMORY["Query Memory<br/>(Few-Shot Learning)"]
    end

    subgraph "TRUST BOUNDARY: External Services"
        direction TB
        EXT_LLM["LLM API<br/>(Language Model)"]
        EXT_EMBED["Embedding API"]
        EXT_VEC[("Vector Database")]
        EXT_DBRO[("Read-Only<br/>MySQL")]
        EXT_DBRW[("Read-Write<br/>MySQL")]
        EXT_CACHE[("Cache Store")]
    end

    BROWSER <-->|"HTTPS"| CONTROLLER
    CONTROLLER --> SECURITY
    SECURITY --> ORCHESTRATOR
    ORCHESTRATOR --> INTENT_PIPE
    INTENT_PIPE --> ROUTER_L
    ROUTER_L --> H_CHAT & H_SQL & H_EXPORT
    H_SQL --> S_RBAC --> S_ID --> S_GEN --> S_VAL --> S_EXEC --> S_PRES
    S_GEN --> R_SCHEMA
    H_CHAT --> R_KB
    R_SCHEMA --> R_EMBED
    R_KB --> R_EMBED
    R_EMBED --> EXT_EMBED
    R_SCHEMA --> EXT_VEC
    R_KB --> EXT_VEC
    S_GEN --> EXT_LLM
    INTENT_PIPE --> EXT_LLM
    H_CHAT --> EXT_LLM
    S_EXEC -->|"SELECT only"| EXT_DBRO
    CONV --> EXT_DBRW
    CONTROLLER --> CONV
    R_EMBED --> EXT_CACHE
    MEMORY --> EXT_DBRW
    CONTROLLER -->|"NDJSON"| STREAM --> BROWSER

    style BROWSER fill:#E3F2FD,stroke:#1565C0
    style EXT_LLM fill:#FFF3E0,stroke:#E65100
    style EXT_VEC fill:#F3E5F5,stroke:#6A1B9A
    style EXT_DBRO fill:#E8F5E9,stroke:#2E7D32
    style EXT_DBRW fill:#E8F5E9,stroke:#2E7D32
    style SECURITY fill:#FFEBEE,stroke:#C62828
    style S_RBAC fill:#FFEBEE,stroke:#C62828
```

---

## Summary of Key System Properties

| Property | Description |
|---|---|
| **Input Security** | Regex-based pattern blocking for SQL injection, XSS, credential access, PII, and destructive operations |
| **Prompt Injection Defense** | Sanitization of "ignore previous instructions" and similar patterns |
| **Access Control** | Role-based SQL modification — vendor managers see only their data |
| **Database Isolation** | All AI queries run on a separate read-only MySQL connection |
| **Row Limits** | Hard limit of 1,000 rows for display, 50,000 for exports |
| **Self-Correction** | SQL execution retries up to 3 times with LLM-based error fixing |
| **Schema Expansion** | If a query fails due to missing table, the system dynamically adds it and retries |
| **RAG Architecture** | Dual vector collections — one for table schemas, one for business knowledge |
| **Embedding Cache** | Embeddings cached for 7 days to reduce API calls |
| **Streaming** | NDJSON format for real-time token-by-token response delivery |
| **Conversation Memory** | Conversation history enables follow-ups, "yes/no" resolution, and SQL modification |
| **Few-Shot Learning** | Successful queries are stored and used as examples for future similar questions |
