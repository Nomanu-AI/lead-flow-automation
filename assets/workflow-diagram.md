# 🔄 Workflow Diagrams - Real Estate Lead Flow Automation

## 📊 System Architecture Overview

```mermaid
graph TB
    subgraph "User Interaction Layer"
        U[👤 Facebook User]
        FB[📱 Facebook Messenger]
    end

    subgraph "Processing Layer"
        WH[🔗 Webhook Receiver]
        VH[✅ Verification Handler]
        AI1[🤖 AI Data Extractor]
        AI2[🤖 AI Response Generator]
        MEM[🧠 Conversation Memory]
    end

    subgraph "Data Layer"
        AT[📊 Airtable Database]
        HL[📈 HighLevel CRM]
        CAL[📅 Calendly Integration]
    end

    subgraph "Infrastructure"
        N8N[⚙️ n8n Workflow Engine]
        OAI[🚀 OpenAI GPT-4]
        LC[🔗 LangChain Framework]
    end

    U --> FB
    FB --> WH
    WH --> VH
    VH --> AI1
    AI1 --> AT
    AT --> HL
    HL --> AI2
    AI2 --> FB
    FB --> U

    AI1 -.-> OAI
    AI2 -.-> OAI
    AI1 -.-> MEM
    AI2 -.-> MEM
    MEM -.-> LC

    AT -.-> CAL

    style U fill:#e1f5fe
    style FB fill:#1877f2,color:#fff
    style AI1 fill:#ff6b6b,color:#fff
    style AI2 fill:#ff6b6b,color:#fff
    style AT fill:#ffcc02
    style HL fill:#00c851,color:#fff
    style OAI fill:#412991,color:#fff
```

## 🔄 Detailed Process Flow

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant FB as 📱 Facebook
    participant WH as 🔗 Webhook
    participant VER as ✅ Verifier
    participant AI1 as 🤖 Data AI
    participant VAL as ✔️ Validator
    participant AT as 📊 Airtable
    participant HL as 📈 HighLevel
    participant AI2 as 🤖 Response AI
    participant MEM as 🧠 Memory

    User->>FB: Sends message with lead info
    FB->>WH: POST webhook event
    WH->>VER: Validate request signature

    alt Valid Request
        VER->>AI1: Extract structured data
        AI1->>VAL: Return parsed JSON
        VAL->>VAL: Validate data completeness

        alt Complete Lead Data
            VAL->>AT: Store lead record
            AT->>HL: Sync to CRM
            HL->>AI2: Trigger response generation
        else Incomplete Data
            VAL->>AI2: Request missing information
        end

        AI2->>MEM: Retrieve conversation context
        MEM->>AI2: Return chat history
        AI2->>FB: Send personalized response
        FB->>User: Deliver message

    else Invalid Request
        VER->>FB: Return 404 error
    end
```

## 🧠 AI Decision Tree

```mermaid
flowchart TD
    START([📩 Message Received]) --> PARSE{🔍 Parse Content}

    PARSE --> EXTRACT[🤖 AI Data Extraction]
    EXTRACT --> VALIDATE{✅ Data Complete?}

    VALIDATE -->|Yes| QUALIFY{🎯 Lead Qualified?}
    VALIDATE -->|No| COLLECT[📋 Request Missing Info]

    QUALIFY -->|High Quality| PRIORITY[⭐ Priority Response]
    QUALIFY -->|Medium Quality| STANDARD[📝 Standard Response]
    QUALIFY -->|Low Quality| NURTURE[🌱 Nurture Sequence]

    PRIORITY --> SCHEDULE[📅 Offer Scheduling]
    STANDARD --> INFO[ℹ️ Provide Information]
    NURTURE --> EDUCATE[📚 Educational Content]
    COLLECT --> PROMPT[❓ Specific Questions]

    SCHEDULE --> STORE[💾 Store in Database]
    INFO --> STORE
    EDUCATE --> STORE
    PROMPT --> STORE

    STORE --> CRM[📈 Sync to CRM]
    CRM --> RESPOND[📤 Send Response]
    RESPOND --> END([✨ Process Complete])

    style START fill:#e8f5e8
    style END fill:#fff2e8
    style QUALIFY fill:#e8f4fd
    style PRIORITY fill:#ffebee
    style STANDARD fill:#f3e5f5
    style NURTURE fill:#e0f2f1
```

## 📊 Data Flow Architecture

```mermaid
graph LR
    subgraph "Input Processing"
        RAW[📝 Raw Message Text]
        EXTRACT[🔍 Text Analysis]
        JSON[📋 Structured JSON]
    end

    subgraph "Data Validation"
        SCHEMA[📐 Schema Check]
        RULES[🔍 Business Rules]
        SCORE[🎯 Lead Scoring]
    end

    subgraph "Storage Systems"
        PRIMARY[(📊 Airtable)]
        SECONDARY[(📈 HighLevel)]
        CACHE[(⚡ Memory Cache)]
    end

    subgraph "Response Generation"
        CONTEXT[🧠 Context Building]
        PROMPT[📝 Prompt Engineering]
        GENERATE[🤖 AI Generation]
        FORMAT[✨ Message Formatting]
    end

    RAW --> EXTRACT
    EXTRACT --> JSON
    JSON --> SCHEMA
    SCHEMA --> RULES
    RULES --> SCORE

    SCORE --> PRIMARY
    PRIMARY --> SECONDARY
    PRIMARY --> CACHE

    CACHE --> CONTEXT
    JSON --> CONTEXT
    CONTEXT --> PROMPT
    PROMPT --> GENERATE
    GENERATE --> FORMAT

    style RAW fill:#ffebee
    style JSON fill:#e8f5e8
    style PRIMARY fill:#ffcc02
    style SECONDARY fill:#00c851,color:#fff
    style GENERATE fill:#ff6b6b,color:#fff
```

## 🔧 Node Configuration Flow

```mermaid
flowchart TD
    CONFIG[⚙️ Configuration Start] --> ENV{🔐 Environment Variables Set?}

    ENV -->|No| SETUP[📝 Setup Required Variables]
    ENV -->|Yes| FB{📱 Facebook Integration}

    SETUP --> FB

    FB -->|Configure| WEBHOOK[🔗 Webhook Setup]
    WEBHOOK --> TOKEN[🔑 Access Token]
    TOKEN --> VERIFY[✅ Verification]

    VERIFY --> AI{🤖 AI Configuration}
    AI -->|OpenAI| APIKEY[🔑 API Key Setup]
    AI -->|LangChain| MEMORY[🧠 Memory Config]

    APIKEY --> DB{📊 Database Setup}
    MEMORY --> DB

    DB -->|Airtable| BASE[📋 Base Configuration]
    DB -->|HighLevel| CRM[📈 CRM Integration]

    BASE --> TEST[🧪 Integration Testing]
    CRM --> TEST

    TEST -->|Pass| DEPLOY[🚀 Deploy Workflow]
    TEST -->|Fail| DEBUG[🐛 Debug Issues]

    DEBUG --> ENV
    DEPLOY --> MONITOR[📊 Monitor Performance]

    style CONFIG fill:#e8f5e8
    style DEPLOY fill:#e3f2fd
    style MONITOR fill:#fff3e0
    style DEBUG fill:#ffebee
```

## 📈 Performance Monitoring Flow

```mermaid
graph TB
    subgraph "Metrics Collection"
        RT[⏱️ Response Time]
        TP[📊 Throughput]
        ER[❌ Error Rate]
        AI[🤖 AI Token Usage]
    end

    subgraph "Analysis Engine"
        AGG[📈 Data Aggregation]
        CALC[🧮 Calculations]
        TREND[📉 Trend Analysis]
    end

    subgraph "Alerting System"
        THRESH[⚠️ Threshold Checks]
        ALERT[🚨 Alert Generation]
        NOTIFY[📧 Notifications]
    end

    subgraph "Optimization"
        OPT[⚡ Performance Tuning]
        SCALE[📏 Auto Scaling]
        CONFIG[⚙️ Config Updates]
    end

    RT --> AGG
    TP --> AGG
    ER --> AGG
    AI --> AGG

    AGG --> CALC
    CALC --> TREND
    TREND --> THRESH

    THRESH --> ALERT
    ALERT --> NOTIFY
    ALERT --> OPT

    OPT --> SCALE
    OPT --> CONFIG

    style RT fill:#e8f5e8
    style ER fill:#ffebee
    style ALERT fill:#fff3e0
    style OPT fill:#e3f2fd
```

## 🔄 Error Handling & Recovery

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> APIError : API Failure
    Normal --> DataError : Data Validation Error
    Normal --> NetworkError : Network Issue

    APIError --> Retry : Attempt < 3
    APIError --> Fallback : Max Retries

    DataError --> Validate : Check Schema
    Validate --> Sanitize : Invalid Data
    Sanitize --> Retry

    NetworkError --> Queue : Store for Later
    Queue --> Retry : Connection Restored

    Retry --> Normal : Success
    Retry --> Fallback : Continued Failure

    Fallback --> Alert : Notify Admin
    Alert --> Manual : Human Intervention
    Manual --> Normal : Issue Resolved

    Normal --> [*]
```

## 🎯 Lead Qualification Logic

```mermaid
flowchart TD
    LEAD[👤 New Lead] --> EXTRACT{📊 Extract Data}

    EXTRACT --> COMPLETE{✅ Complete Info?}
    COMPLETE -->|Yes| SCORE[🎯 Calculate Score]
    COMPLETE -->|No| PARTIAL[📝 Partial Lead]

    SCORE --> EVALUATE{⭐ Score Level?}

    EVALUATE -->|90-100| HOT[🔥 Hot Lead]
    EVALUATE -->|70-89| WARM[🌡️ Warm Lead]
    EVALUATE -->|50-69| COLD[❄️ Cold Lead]
    EVALUATE -->|<50| QUALIFY[❓ Need Qualification]

    HOT --> PRIORITY[⚡ Priority Queue]
    WARM --> STANDARD[📋 Standard Queue]
    COLD --> NURTURE[🌱 Nurture Campaign]
    QUALIFY --> QUESTIONS[❓ Ask Questions]
    PARTIAL --> COLLECT[📝 Collect Missing Data]

    PRIORITY --> RESPONSE[📤 Immediate Response]
    STANDARD --> RESPONSE
    NURTURE --> RESPONSE
    QUESTIONS --> RESPONSE
    COLLECT --> RESPONSE

    style HOT fill:#ff5722,color:#fff
    style WARM fill:#ff9800,color:#fff
    style COLD fill:#2196f3,color:#fff
    style PRIORITY fill:#e91e63,color:#fff
```

---

_These diagrams provide a comprehensive visual understanding of the Real Estate Lead Flow Automation system architecture and processes._
