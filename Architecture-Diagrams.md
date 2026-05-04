# Architecture Diagrams

Visual reference for how SarmaLink-AI fits together. All diagrams are Mermaid — GitHub renders them inline.

---

## System architecture

```mermaid
graph TB
    User[User browser]
    User -->|POST /api/ai-chat| Route[Route Handler<br/>app/api/ai-chat/route.ts]

    Route --> Auth[Supabase Auth<br/>verify session]
    Auth -->|user.id| Quota[Quota Check<br/>ai_chat_usage]
    Quota --> AutoRoute[Plugin Auto-Router<br/>lib/services/plugin-autorouter.ts]
    AutoRoute -->|matched + enabled| Plugins[(Cross-Repo Plugin<br/>Registry<br/>lib/plugins/index.ts)]
    Plugins -.->|invoke| Sibling[Sibling repo HTTP<br/>voice / orch / eval / rag / ocr]
    Sibling -.->|reply| Route
    AutoRoute -->|no match / off| Router[Mode Auto-Router<br/>lib/ai-models.ts]
    Router -->|mode selected| Tools[Tool Orchestrator<br/>lib/tools/run.ts]

    Tools --> Registry[(Tool Registry<br/>lib/tools/registry.ts)]
    Registry -->|weather| W[Open-Meteo]
    Registry -->|fx| F[Frankfurter/ECB]
    Registry -->|search| T[Tavily]

    Tools --> Memory[Memory Fetch<br/>lib/repositories/memories.ts]
    Memory --> DB1[(Supabase<br/>ai_user_memories)]

    Tools --> Sanitize[Sanitize Wrapper<br/>lib/prompts/sanitize.ts]
    Sanitize --> Failover[Failover Runner<br/>lib/providers/failover.ts]

    Failover -->|step 1| Groq[Groq LPU<br/>GPT-OSS 120B]
    Failover -->|step 2 if busy| Samba[SambaNova<br/>DeepSeek V3.2 685B]
    Failover -->|step 3 if busy| Cerebras[Cerebras WSE-3<br/>Qwen 3 235B]
    Failover -->|step 4 if busy| Gemini[Google Gemini<br/>2.5 Flash]
    Failover -->|step N last resort| OR[OpenRouter :free pool]

    Failover -->|stream tokens| Route
    Route -->|SSE| User

    Route --> Events[Event Log<br/>lib/repositories/events.ts]
    Events --> DB2[(Supabase<br/>ai_events)]

    Route --> Session[Session Save<br/>lib/ai-sessions.ts]
    Session --> DB3[(Supabase<br/>ai_chat_sessions)]
    Session -.->|images| R2[(Cloudflare R2<br/>7-day signed URLs)]
    Session -.->|background| MemExtract[Memory Extractor<br/>Groq Llama 3.1 8B]
    MemExtract --> DB1

    style Failover fill:#a78bfa,color:#fff
    style Tools fill:#34d399,color:#fff
    style Sanitize fill:#f87171,color:#fff
    style User fill:#fbbf24,color:#000
```

---

## Failover failover flow

The heart of the system — how a single user message travels through up to 14 engines.

```mermaid
flowchart TD
    Start([User: 'UK minimum wage now?'])
    Start --> AutoRoute{Auto-router}
    AutoRoute -->|matches 'now'| Live[Live mode selected]

    Live --> Step1{Step 1: Gemini 2.5 Flash + Google Search}
    Step1 -->|200 OK| Success([Stream response to user])
    Step1 -->|429 rate limited| Step1b{Try key 2}
    Step1b -->|429| Step1c{Try key 3}
    Step1c -->|429| Step2

    Step2{Step 2: Gemini 2.5 Flash Lite} -->|200 OK| Success
    Step2 -->|all keys 429| Step3

    Step3{Step 3: Gemini 3 Flash Preview} -->|200 OK| Success
    Step3 -->|all keys 429| Step4

    Step4{Step 4: Groq GPT-OSS 120B + Tavily} -->|200 OK| Success
    Step4 -->|all keys 429| Fail([Return error<br/>'All engines busy, try Fast mode'])

    Success --> Log[Log event<br/>with backend label + latency]
    Log --> Memory[Extract memory facts<br/>in background]

    style Success fill:#4ade80,color:#000
    style Fail fill:#f87171,color:#fff
    style Live fill:#fb7185,color:#fff
```

---

## Request lifecycle (sequence)

```mermaid
sequenceDiagram
    participant U as User
    participant R as Route Handler
    participant S as Supabase
    participant T as Tool Registry
    participant C as Failover Runner
    participant P as AI Provider
    participant R2 as Cloudflare R2

    U->>R: POST /api/ai-chat {message, model}
    R->>S: Verify session
    S-->>R: user.id

    R->>S: Check quota (ai_chat_usage)
    S-->>R: 42/1000 used today

    R->>T: runTools(message)
    T->>T: detect() on each tool
    Note over T: Weather tool matches 'London'<br/>Currency tool matches 'GBP to EUR'
    T->>T: execute() both tools
    T-->>R: wrapped tool results

    R->>S: getUserMemories(user.id)
    S-->>R: 5 facts
    R->>R: wrapMemories(facts)

    R->>C: tryFailover(messages, failover)
    C->>P: POST with key 1
    P-->>C: 429 rate limit
    C->>P: POST with key 2
    P-->>C: 200 SSE stream

    loop Each token chunk
        P-->>C: data: {token: '...'}
        C-->>R: forward token
        R-->>U: SSE token event
    end

    C-->>R: done {backend, latency, tokens}
    R->>S: Log event (ai_events)
    R->>S: Save session (ai_chat_sessions)
    R->>R2: Upload any base64 images

    Note over R,R2: Background (non-blocking)
    R->>P: Extract memory facts
    P-->>R: ["User is in London"]
    R->>S: Save to ai_user_memories
```

---

## File layout

```mermaid
graph LR
    App[app/]
    App --> AppPage[page.tsx<br/>landing]
    App --> API[api/]
    API --> ChatAPI[ai-chat/route.ts<br/>orchestrator]
    API --> ImagesAPI[images/generate<br/>images/edit]
    API --> UploadAPI[attachments/upload]
    API --> HealthAPI[admin/health<br/>observability]
    API --> QuotaAPI[ai-quota]

    Lib[lib/]
    Lib --> AiModels[ai-models.ts<br/>MODELS registry]
    Lib --> Env[env/<br/>validate.ts]
    Lib --> Providers[providers/]
    Providers --> Registry[registry.ts<br/>endpoint + keys]
    Providers --> Failover[failover.ts<br/>tryFailover]
    Lib --> Prompts[prompts/<br/>sanitize.ts]
    Lib --> Tools[tools/]
    Tools --> ToolsRegistry[registry.ts<br/>plugin registry]
    Tools --> ToolsRun[run.ts<br/>orchestrator]
    Tools --> Search[search.ts]
    Lib --> Repos[repositories/]
    Repos --> SessionsRepo[sessions.ts]
    Repos --> MemoriesRepo[memories.ts]
    Repos --> EventsRepo[events.ts]
    Lib --> Intent[intent.ts<br/>regex detection]
    Lib --> Types[types/<br/>database.ts]

    Tests[__tests__/]
    Tests --> TestAuto[auto-router.test.ts]
    Tests --> TestSanitize[sanitize.test.ts]
    Tests --> TestRegistry[registry.test.ts]

    style Failover fill:#a78bfa,color:#fff
    style ToolsRegistry fill:#34d399,color:#fff
    style Prompts fill:#f87171,color:#fff
```

---

## Trust zones for prompt injection

```mermaid
graph TB
    subgraph Trusted
        SP[System Prompt<br/>SYSTEM_PROMPT]
        DC[Date Context<br/>today's date]
        MC[Model Cutoff<br/>knowledge date]
    end

    subgraph Semi-trusted
        CH[Chat History<br/>prior assistant turns]
        TT[Thinking Traces<br/>model internal]
    end

    subgraph Untrusted
        UM[User Message<br/>current turn]
        FC[File Content<br/>PDF / Excel / Word]
        WS[Web Search Results<br/>Tavily / Gemini]
        MF[User Memory Facts<br/>extracted from past]
        TR[Tool Results<br/>weather / fx / tracking]
    end

    subgraph Sanitization
        WU[wrapUntrusted<br/>+ strip patterns]
        WM[wrapMemories<br/>+ strip patterns]
        WTR[wrapToolResult]
    end

    FC -->|MUST pass through| WU
    WS -->|MUST pass through| WU
    MF -->|MUST pass through| WM
    TR -->|MUST pass through| WTR

    WU --> Prompt
    WM --> Prompt
    WTR --> Prompt
    SP --> Prompt
    DC --> Prompt
    MC --> Prompt
    CH --> Prompt

    Prompt[Final Prompt<br/>sent to model] --> Model[AI Provider]

    style Trusted fill:#4ade80,color:#000
    style Semi-trusted fill:#fbbf24,color:#000
    style Untrusted fill:#f87171,color:#fff
    style Sanitization fill:#a78bfa,color:#fff
```

---

## Data flow for session persistence

```mermaid
flowchart LR
    Save{User's chat<br/>session save}
    Save --> StripImg[Extract base64 images]
    StripImg --> UploadR2[Upload to R2<br/>user_id/gen/timestamp.png]
    UploadR2 --> Sign[Generate 7-day signed URL]
    Sign --> Replace[Replace data URL in message<br/>with signed URL]
    Replace --> Slim[Slim message array]

    Slim --> DB[(ai_chat_sessions<br/>Supabase)]

    Slim --> Check{≥4 messages?}
    Check -->|yes| Extract[Extract memory facts<br/>Groq Llama 3.1 8B]
    Check -->|no| End([End])

    Extract --> Dedupe[Fuzzy dedupe<br/>vs existing facts]
    Dedupe --> Merge[Merge to max 30 facts]
    Merge --> Mem[(ai_user_memories<br/>Supabase)]
    Mem --> End

    style UploadR2 fill:#f59e0b,color:#000
    style Extract fill:#a78bfa,color:#fff
```

---

## Tool plugin model

```mermaid
graph TB
    Message[User message]
    Message --> Orchestrator[runTools orchestrator<br/>lib/tools/run.ts]

    Orchestrator --> Registry{Tool Registry<br/>TOOLS array}
    Registry --> T1[exchangeRatesTool]
    Registry --> T2[weatherTool]
    Registry --> T3[containerTrackingTool]
    Registry -.->|add more| TN[... your new tool ...]

    T1 -->|detect| DT1{Match currency query?}
    T2 -->|detect| DT2{Match weather query?}
    T3 -->|detect| DT3{Match container ID?}

    DT1 -->|yes| E1[execute: frankfurter.app]
    DT2 -->|yes| E2[execute: Open-Meteo]
    DT3 -->|yes| E3[execute: Tavily search]

    E1 --> WR1[wrapToolResult]
    E2 --> WR2[wrapToolResult]
    E3 --> WR3[wrapToolResult]

    WR1 --> Results[Tool Results Array]
    WR2 --> Results
    WR3 --> Results

    Results -->|inject into user message| Failover[Failover Runner]

    style Registry fill:#34d399,color:#fff
    style Results fill:#a78bfa,color:#fff
```

---

## CI pipeline

```mermaid
graph LR
    Push[Push to branch]
    Push --> Trigger{GitHub Actions}

    Trigger --> Install[npm ci]
    Install --> TypeCheck[tsc --noEmit]
    TypeCheck -->|pass| Lint[next lint]
    Lint -->|pass| Test[vitest run]
    Test -->|40 tests pass| Build[next build]
    Build -->|success| Green([✓ CI green<br/>PR mergeable])

    TypeCheck -->|fail| Red1([✗ Type errors<br/>PR blocked])
    Lint -->|fail| Red2([✗ Lint errors<br/>PR blocked])
    Test -->|fail| Red3([✗ Test failures<br/>PR blocked])
    Build -->|fail| Red4([✗ Build broken<br/>PR blocked])

    Trigger --> CodeQL[CodeQL<br/>security scan]
    CodeQL --> GreenSec([Security ok])

    style Green fill:#4ade80,color:#000
    style GreenSec fill:#4ade80,color:#000
    style Red1 fill:#f87171,color:#fff
    style Red2 fill:#f87171,color:#fff
    style Red3 fill:#f87171,color:#fff
    style Red4 fill:#f87171,color:#fff
```

---

## Provider comparison (capacity at a glance)

```mermaid
graph LR
    subgraph Tier1[Frontier quality]
        SN[SambaNova<br/>DeepSeek V3.2 685B<br/>800ms first-token]
    end

    subgraph Tier2[Fast & high-quality]
        GR[Groq<br/>GPT-OSS 120B<br/>45ms first-token]
        CE[Cerebras<br/>Llama 8B<br/>230ms but 2000 tok/s]
    end

    subgraph Tier3[Grounded search]
        GE[Google Gemini<br/>Live mode only<br/>2291ms w/ search]
    end

    subgraph Safety[Last-resort fallback]
        OR[OpenRouter :free<br/>17+ models<br/>variable latency]
    end

    Tier1 -.->|rate limit fallback| Tier2
    Tier2 -.->|rate limit fallback| Tier3
    Tier3 -.->|rate limit fallback| Safety

    style Tier1 fill:#a78bfa,color:#fff
    style Tier2 fill:#34d399,color:#fff
    style Tier3 fill:#fb7185,color:#fff
    style Safety fill:#fbbf24,color:#000
```

---

## Plugin auto-routing (pre-LLM)

```mermaid
flowchart TD
    Msg([User message])
    Msg --> Gate{ENABLE_PLUGIN_<br/>AUTOROUTE?}
    Gate -->|no| LLM([Normal LLM path])
    Gate -->|yes| Rules{Match keyword rule?}

    Rules -->|research / investigate| AO[agent-orchestrator]
    Rules -->|transcribe / voice loop| VA[voice-agent-starter]
    Rules -->|run eval / benchmark| ER[ai-eval-runner]
    Rules -->|orchestrate / multi-agent| AO
    Rules -->|ingest pdf / rag over| RAG[rag-over-pdf]
    Rules -->|scan / parse receipt| OCR[receipt-scanner]
    Rules -->|none| LLM

    AO --> Check{Plugin enabled?<br/>endpoint env set}
    VA --> Check
    ER --> Check
    RAG --> Check
    OCR --> Check

    Check -->|no| LLM
    Check -->|yes| Invoke[POST endpoint<br/>body: message + prompt]
    Invoke -->|2xx| Synth([Synthetic assistant reply<br/>no LLM tokens spent])
    Invoke -->|non-2xx / exception| LLM

    style Synth fill:#4ade80,color:#000
    style LLM fill:#fbbf24,color:#000
    style Rules fill:#a78bfa,color:#fff
```

---

## Manus webhook persistence

```mermaid
sequenceDiagram
    participant Caller
    participant API as /api/v1/manus
    participant Manus as Manus API
    participant WH as /api/v1/manus/webhook
    participant DB as Supabase<br/>manus_tasks
    participant Get as /api/v1/manus/tasks/:id

    Caller->>API: POST {prompt}
    API->>Manus: dispatch task
    Manus-->>API: { id }
    API-->>Caller: 202 { id }

    Note over Manus: agent runs

    Manus->>WH: POST result + x-manus-signature
    WH->>WH: HMAC-SHA256 verify<br/>(timingSafeEqual)
    alt signature valid
        WH->>DB: upsertManusTask(id, status,<br/>output, artifacts)
        WH-->>Manus: 200 { received, id }
    else invalid
        WH-->>Manus: 401 invalid signature
    end

    Caller->>Get: GET id
    Get->>DB: select where id
    DB-->>Get: row
    Get-->>Caller: 200 { id, status,<br/>output, artifacts,<br/>received_at, updated_at }
```

---

## See also

- [[Architecture Overview]] — text-based walkthrough
- [[How Failover Works]] — the runner in depth
- [[Plugin Auto-Routing]] — keyword map and enable flow
- [[Manus Integration]] — schema, signature, fork setup
- [[Adding a New Provider]] — extend the system
