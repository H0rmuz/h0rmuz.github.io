---
layout: post
title: 'What I Learned From VibeCoding Agentic Apps'
tags:
 - AI
hero: https://plus.unsplash.com/premium_photo-1673543763969-1d54002352d0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80
overlay: blue
---

Lessons from shipping three production-grade agentic systems with LangChain, Ollama, and zero cloud AI dependencies. {: .lead} <!–-break-–>

## 1. Not Everything Needs an LLM

This was the hardest lesson to internalize. When you're building agentic systems, there's a temptation to throw an LLM at every decision point. Resist it.

In the OSINT dashboard, I started with the LLM calculating risk scores. It was slow, inconsistent, and expensive in context tokens. I ripped it out and replaced it with a weighted mathematical formula: terrorism (20%) + conflict (20%) + protest (15%) + political (15%) + economic (10%) + cyber (10%) + sentiment factor (5%) + event frequency (5%). Deterministic. Fast. Reproducible.

**Rule:** Use LLMs for _judgment_ — sentiment analysis, prediction reasoning, synthesis. Use algorithms for _measurement_ — scoring, counting, correlation, filtering. The purple team framework follows the same split: the TTP variation generator uses LLM creativity, but the YARA rule validator uses regex and syntax checks.

---

## 2. The Prompt Is the API Contract

In traditional software, you define interfaces with types and schemas. In agentic systems, your prompt _is_ the interface. Change one word in the system prompt and the entire downstream pipeline breaks.

I learned this the hard way when the prediction agent started outputting markdown instead of JSON because I added one innocuous sentence to the prompt. The parser choked. The whole analysis pipeline halted.

**What works:**

- Frozen system prompts versioned in git
    
- Strict output format enforcement with `StrOutputParser` + regex extraction
    
- Fallback parsers that handle both ideal and degraded LLM responses
    
- Temperature tuning per task: 0.1 for structured output (YARA rules), 0.3 for creative generation (TTP variations), 0.4 for evasion reasoning
    

---

## 3. Agent Specialization Beats General Intelligence

I tried a "super agent" approach first, one LLM chain that handled everything from data collection to report generation. It was a mess. Context windows overflowed. The model forgot instructions. Output quality degraded with task complexity.

The breakthrough came from splitting into specialized agents:

|Agent|Responsibility|Context Window|
|:--|:--|:--|
|TTP Agent|Variation generation|~4K tokens|
|YARA Agent|Detection rule writing|~4K tokens|
|Detection Agent|Telemetry mapping|~6K tokens|
|Evasion Agent|Evasion simulation|~4K tokens|
|Prediction Agent|Event forecasting|~8K tokens|
|Analysis Agent|Report synthesis|~8K tokens|

Each agent has a narrow, well-defined scope. They don't share state directly, they communicate through structured data models (Pydantic). This makes debugging trivial: when the YARA agent fails, I know exactly where to look.


## 4. Local LLMs Change the Security Model Completely

Running everything on Ollama isn't just about cost or privacy, it changes how you architect secure systems.

With cloud APIs, you're sending potentially sensitive TTPs, IoCs, or geopolitical intelligence to a third party. With local inference:

- **No data exfiltration risk**, everything stays on your machine
    
- **No API key management**, no tokens to rotate, no rate limits to hit
    
- **Deterministic infrastructure**, if the model file is on disk, it works offline
    
- **Air-gappable**, the purple team framework can run on an isolated network
    

The trade-off is model capability. `llama3.1:8b` is good enough for structured generation and reasoning, but it hallucinates more than GPT-4. You compensate with stricter prompts, smaller tasks, and validation layers.

---

## 5. The Orchestrator Pattern Is Non-Negotiable

Both systems use a central orchestrator that manages the agent workflow:

```plain
PurpleTeam: Load TTP → Generate Variations → Generate YARA → Map Detection → Escalation Loop → SOC Report
OSINT: Collect → Score → Sentiment → Predict → Correlate → Report
```

Without explicit orchestration, agents drift. They call LLMs redundantly. They overwrite each other's data. They fail silently.

The orchestrator serves as:

- **State machine**, tracks which phase we're in
    
- **Error boundary**, catches agent failures and degrades gracefully
    
- **Transaction coordinator**, ensures data consistency across agent boundaries
    
- **Observability hook**, logs every decision for audit trails
    

In security tooling, that last point is critical. You need to prove _why_ a YARA rule was generated or _why_ a country was flagged as high-risk.

## 6. Structured Output Parsing Is Where Projects Live or Die

Every agent in both systems outputs structured data. Not markdown. Not conversational text. Structured.

For the purple team framework:

- TTP variations → JSON with exact schema (steps, commands, IoCs)
    
- YARA rules → parsed into meta/strings/condition objects
    
- Detection opportunities → typed telemetry sources and IoCs
    

For the OSINT dashboard:

- Sentiment → `{sentiment: float, tone: str, confidence: float}`
    
- Predictions → `{likelihood: float, reasoning: str, indicators: list}`
    
- Reports → full Pydantic model with travel advisory, root causes, precautions
    

**Technique:** I use `StrOutputParser` + regex JSON extraction, not `JsonOutputParser`. LLMs are unreliable with native JSON mode. Regex extraction from free text is more robust in practice. Always have a fallback that handles malformed output.


## 7. Feedback Loops Are the Real Value

The most powerful feature in the purple team framework isn't the TTP generation, it's the escalation loop:

1. Generate evasive TTP variation
    
2. Test if it evades the YARA rule
    
3. If yes → generate counter-detection rule
    
4. Repeat for N rounds
    
The OSINT dashboard does the same with predictions: generate a forecast, collect new data, score accuracy, feed results back into the next prediction cycle. Agentic systems get better when they can observe the consequences of their actions.


## 8. Tooling Still Sucks for Agentic Debugging

There's no good debugger for multi-agent systems. When the OSINT prediction agent returns a 95% likelihood for a terrorism event in a country that's actually stable, you have to manually trace through:

- Which articles were in the context window?
    
- What was the exact prompt sent to Ollama?
    
- How did the risk scorer weight the factors?
    
- Was there a correlation false positive?
    

I ended up building lightweight observability into both systems: every agent logs its inputs, outputs, and token counts to SQLite. The dashboard exposes these as "system status" indicators. It's primitive, but it's enough to answer "why did the AI say that?"


## 9. Security Implications of Agentic Architecture

Building these tools made me think about attack surfaces in agentic systems:

**Prompt injection**, If an attacker controls input data (news articles, tweets, TTP descriptions), they can influence agent behavior. I mitigate this by:

- Sandboxing agent contexts per task
    
- Validating all LLM outputs against schemas before acting on them
    
- Never letting LLM output execute directly as code (YARA rules are parsed, not `eval`'d)
    
**Agent chaining amplifies failures.** One hallucinating agent poisons the next. The escalation loop has validation gates: if the evasion agent's reasoning doesn't match the YARA rule structure, the round is discarded.

**Local models reduce but don't eliminate risk.** An attacker with access to your Ollama instance can exfiltrate data through prompt engineering. Network segmentation still matters.

## 10. The Future Is Small, Specialized, Local Agents

GPT-4 is overkill for most agentic tasks. What matters is:

- **Context relevance**, does the agent have the right data?
    
- **Task scope**, is the job narrow enough to fit in 4K-8K tokens?
    
- **Output validation**, can you verify and correct the result?
    
- **Feedback integration**, does the system learn from outcomes?
    

The purple team framework generates 5 TTP variations, 5 YARA rules, detection mappings, and a SOC report per TTP — all from a local 8B parameter model. It works because the tasks are decomposed, the prompts are precise, and the orchestrator enforces structure.

You don't need a frontier model. You need a frontier architecture.
