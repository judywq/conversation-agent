# Conversation System Architecture

This document describes how the classroom multi-agent conversation product works end-to-end: modules, models/tools, and how they connect in the live turn loop.

Primary code lives under [`backend/conversation/`](../backend/conversation/). The live session is driven by a Django Channels WebSocket consumer ([`consumers.py`](../backend/conversation/consumers.py)) at `ws/conversation/`. The Vue app ([`vue_frontend/src/views/ConversationView.vue`](../vue_frontend/src/views/ConversationView.vue)) renders turns, TalkingHead avatars, mic/STT, and speaker opinions.

---

## 1. High-level picture

The system runs a **facilitated multi-party discussion**: one human user + several persona agents. Each turn:

1. A **turn manager** chooses *who* speaks next.
2. If the speaker is an agent, a **facilitator** chooses *what kind* of speech act and content to produce.
3. An **agent generator** writes the utterance, optionally grounded by **RAG / retrieval**.
4. **TTS + lipsync** synthesize speech; the frontend plays audio on avatars.
5. If the speaker is the user, **STT** (optional) and a **speech-act classifier** label their turn.
6. Background jobs refresh **argument summaries**, **user memory**, and **LangMem speaker profiles**.

```mermaid
flowchart TB
  subgraph client [Vue Frontend]
    UI[ConversationView]
    Mic[Mic / Speak]
    TH[TalkingHead avatars]
  end

  subgraph ws [WebSocket Consumer]
    Loop[_advance_loop]
  end

  subgraph core [Core conversation services]
    TM[Turn Manager]
    Fac[Facilitator]
    Ag[Agent Generator]
    Cls[Speech-Act Classifier]
    Ret[Retrieval / RAG]
    TP[Turn Processor]
  end

  subgraph speech [Speech stack]
    STT[Whisper STT]
    TTS[TTS + lipsync]
  end

  subgraph side [Async side effects]
    Arg[Argument Summary]
    Mem[User Memory / LangMem]
  end

  UI --> Loop
  Mic --> STT
  STT --> Loop
  Loop --> TM
  TM -->|user| UI
  TM -->|agent| Fac
  Fac --> Ag
  Ag --> Ret
  Ag --> TTS
  TTS --> TP
  TP --> UI
  TP --> TH
  TP --> Arg
  TP --> Mem
  Loop -->|user turn text| Cls
  Cls --> TP
```

---

## 2. Module map

| Module | Path | Role |
|--------|------|------|
| **WebSocket consumer** | [`consumers.py`](../backend/conversation/consumers.py) | Session start/resume, raise-hand, user turns, `_advance_loop` |
| **Turn manager** | [`turn_manager.py`](../backend/conversation/services/turn_manager.py) | `decide_next_speaker` — who speaks next |
| **Conversation phase** | [`conversation_phase.py`](../backend/conversation/services/conversation_phase.py) | Soft max-turns, wind-down, post-max close, hard extension cap |
| **Facilitator** | [`facilitator.py`](../backend/conversation/services/facilitator.py) | Plans speech act, target, content need, retrieval need |
| **Agent generator** | [`agent.py`](../backend/conversation/services/agent.py) | Utterance LLM + retrieval source resolution |
| **Retrieval / RAG** | [`retrieval.py`](../backend/conversation/services/retrieval.py) | Hybrid keyword + vector recall over exemplars, news, memory, web |
| **Speech-act classifier** | [`turn_processor.py`](../backend/conversation/services/turn_processor.py) `classify_user_speech_act` | Labels user turns with Searle taxonomy |
| **Turn processor** | [`turn_processor.py`](../backend/conversation/services/turn_processor.py) | Persist turns, metadata, counters |
| **TTS / lipsync** | [`tts.py`](../backend/conversation/services/tts.py), [`lipsync.py`](../backend/conversation/services/lipsync.py) | Audio + word timings |
| **STT** | [`stt.py`](../backend/conversation/services/stt.py) | Whisper transcription for Speak button |
| **Embeddings** | [`embeddings.py`](../backend/conversation/services/embeddings.py) | OpenAI `text-embedding-3-small` (1536-d) |
| **Argument summary** | [`argument_summary.py`](../backend/conversation/services/argument_summary.py) | Live speaker-opinions map |
| **Speaker profiles / LangMem** | [`speaker_profiles.py`](../backend/conversation/services/speaker_profiles.py), [`speaker_memories.py`](../backend/conversation/services/speaker_memories.py) | Long-term user/agent/relationship memory |
| **Discussion scenario** | [`discussion_scenario.py`](../backend/conversation/services/discussion_scenario.py) | Topic setup + optional web grounding → `SessionNewsChunk` |
| **LLM factory** | [`llm.py`](../backend/conversation/services/llm.py) | `get_default_chat_llm()` from DB `LLMModel` |
| **Prompts** | [`data/prompts/`](../backend/conversation/data/prompts/) | `facilitator.txt`, `agent_*.txt`, `speech_act_classifier.txt`, `argument_summary.txt` |

---

## 3. End-to-end turn workflows

### 3.1 Agent turn

```mermaid
sequenceDiagram
  participant Loop as advance_loop
  participant TM as TurnManager
  participant Fac as Facilitator
  participant Ret as Retrieval
  participant Ag as AgentLLM
  participant TTS as TTS
  participant DB as TurnRecord

  Loop->>TM: decide_next_speaker
  TM-->>Loop: agent_id
  Loop->>Fac: build_facilitator_plan
  Fac-->>Loop: type subtype target content retrieval
  Loop->>Ag: generate_agent_utterance_with_retrieval
  Ag->>Ret: retrieve top_k=5
  Ret-->>Ag: rendered_context
  Ag-->>Loop: utterance + utterance_tts
  Loop->>TTS: synthesize_speech_with_lipsync
  Loop->>DB: process_agent_turn
  Loop->>Loop: decide again
```

1. `decide_next_speaker` returns an agent id (or terminate).
2. Consumer sets status `thinking` (and `searching_online` if web retrieval is planned).
3. `build_facilitator_plan` → JSON plan (speech act, ≤14-word content requirement, retrieval need).
4. `resolve_agent_retrieval_sources` includes **exemplars** only for low-frequency acts (COMMISSIVES, DECLARATIONS) and **news** on every ASSERTIVES/inform turn; may add **memory**. **Web** runs only as a fallback when news returns nothing.
5. `retrieve` hybrid-ranks candidates; context is injected into the persona prompt.
6. Chat LLM generates spoken text; post-processing clamps questions / naming for directives.
7. TTS + lipsync; `process_agent_turn` stores utterance, audio URL, lipsync JSON.
8. Signals refresh argument summary / LangMem; loop continues.

### 3.2 User turn

1. User presses **Speak** → browser records → REST STT (`whisper-1`) → text, *or* typed text.
2. WS `user_turn` → `process_user_turn` → `classify_user_speech_act` → `append_turn`.
3. Clears raise-hand / forced-user flags; restarts `_advance_loop`.
4. Soft-max: after `turn_count >= max_turns`, raise-hand / user routing is blocked (`user_turns_allowed`).

---

## 4. Turn manager — policy and math

### 4.1 Decision priority (first match wins)

After `should_terminate`:

1. Forced user turn (if allowed)
2. First round (`turn_count == 0`) → highest-weight agent open
3. Unanswered user question → balanced agent (`user_question_answer`)
4. Post-max closing agent (`post_max_closing_turn`)
5. Raise-hand override → user (if allowed)
6. Directive / named-question target overrides (user targets remapped to agent past max)
7. User group question → balanced agent
8. Volunteer → user (if allowed)
9. Deficit balancing → user or agent

Soft-max phases ([`conversation_phase.py`](../backend/conversation/services/conversation_phase.py)):

- **Normal:** `turn_count < max_turns - 1`
- **Winding down:** next turn is the last planned turn
- **Post-max:** `turn_count ≥ max_turns` — no new user turns; answer open questions then close
- **Hard cap:** `turn_count ≥ max_turns + E` with \(E =\) `CONVERSATION_MAX_EXTENSION_TURNS` (default 4)
- **Terminate:** session flag, hard cap, or closing agent delivered with no open user question

Production currently targets **`CONVERSATION_MAX_TURNS=25`**.

### 4.2 Balancing equations

Let there be \(n\) agents plus the user (so \(n+1\) participants). Each agent \(i\) has a raw persona weight \(w_i^{\mathrm{raw}}\) from:

| Persona | \(w^{\mathrm{raw}}\) |
|---------|----------------------|
| Discussion Driver, Idea Explorer | 0.3 |
| Fact Checker, Supportive Builder, Tense Skeptic (and default) | 0.2 |

**User floor** (guaranteed share of the conversation):

\[
u = \mathrm{clamp}\!\left(\frac{\lceil 10 / (n+1) \rceil}{10},\; 0.1,\; 0.9\right)
\]

**Normalized weights** (sum to 1):

\[
w_{\mathrm{user}} = u,\qquad
w_i = (1-u)\cdot\frac{w_i^{\mathrm{raw}}}{\sum_{j=1}^{n} w_j^{\mathrm{raw}}}
\]

Let \(c_p\) be the number of completed turns by participant \(p\), and \(T = \sum_p c_p\). The **deficit** for each participant is:

\[
d_p =
\begin{cases}
w_p & \text{if } T = 0 \\[4pt]
w_p - \dfrac{c_p}{T} & \text{if } T > 0
\end{cases}
\]

**Next speaker** under balanced mode:

\[
p^\star = \arg\max_p \; d_p
\]

(with a small tie-break preference for the user in the participant picker). Intuitively: speakers who are *under* their target share get priority; speakers who have over-spoken fall behind.

First-round opener uses \(\arg\max_i w_i\) among agents only (user never opens).

---

## 5. Facilitator and speech-act taxonomy

The facilitator is an LLM planner (not a speaker). Prompt: [`facilitator.txt`](../backend/conversation/data/prompts/facilitator.txt).

It outputs a plan:

- **type / subtype** — Searle speech acts: ASSERTIVES, DIRECTIVES, COMMISSIVES, EXPRESSIVES, DECLARATIONS (with allowed subtypes)
- **target** — `user`, an `agent_id`, or `everyone`
- **content_requirement** — short phrase steering what to say
- **retrieval_requirement** — e.g. `none`, `memory`, `web_search`, `exemplar`
- **personal_experience** — nudge for anecdote-style turns

Nudges in code: experience plan nudge; user-question answer plan (still applied during wind-down / post-max when a question is open).

Corpus mix counters on the session bias the facilitator toward realistic SA frequencies (e.g. ASSERTIVES ~0.74, DIRECTIVES ~0.15).

---

## 6. Agent generation

[`generate_agent_utterance_with_retrieval`](../backend/conversation/services/agent.py):

1. Resolve retrieval sources from plan + persona + session state.
2. `retrieve(..., top_k=5)`.
3. Render persona template (`agent_*.txt` + shared) with history, plan slots, `{retrieved_context}`, `{argument_summary_bullets}`, optional `{agent_personal_profile}`.
4. Call default chat LLM (temperature **0.7**).
5. Post-process utterance (question limits, naming for directives, strip audio tags for TTS copy).

Personas are selected at session start (Discussion Driver, Fact Checker, Idea Explorer, etc.) with display names / Fish voice presets.

---

## 7. RAG / retrieval stack

[`retrieval.py`](../backend/conversation/services/retrieval.py) supports sources: `exemplar`, `news`, `memory`, `knowledge`, `session`, `web`.

### 7.1 Hybrid recall (exemplars, news, legacy UserMemory)

For a query \(q\):

1. **Keyword channel:** top \(K_k\) by token-overlap score  
2. **Vector channel:** top \(K_v\) by cosine distance on pgvector embeddings  
3. **RRF merge** for each document \(d\):

\[
\mathrm{score}(d) =
\frac{\alpha_k}{k_{\mathrm{rrf}} + r_k(d)}
+
\frac{\alpha_v}{k_{\mathrm{rrf}} + r_v(d)}
\]

where \(r_k(d), r_v(d)\) are 1-based ranks (or \(\infty\) if missing), defaults:

| Setting | Default |
|---------|---------|
| `HYBRID_KEYWORD_CANDIDATES` \(K_k\) | 20 |
| `HYBRID_VECTOR_CANDIDATES` \(K_v\) | 20 |
| `HYBRID_RRF_K` \(k_{\mathrm{rrf}}\) | 60 |
| `HYBRID_KEYWORD_WEIGHT` \(\alpha_k\) | 1.0 |
| `HYBRID_VECTOR_WEIGHT` \(\alpha_v\) | 1.0 |
| `VECTOR_RECALL_ENABLED` | true |

### 7.2 Knowledge stores

| Store | Model / module | Used for |
|-------|----------------|----------|
| **Speech-act exemplars** | `Exemplar` + [`speech_act_exemplars.py`](../backend/conversation/services/speech_act_exemplars.py) | Style/grounding for COMMISSIVES and DECLARATIONS turns, by SA type/subtype |
| **Session news/web chunks** | `SessionNewsChunk` | Topic knowledge for the current discussion |
| **User memory** | LangMem search + legacy `UserMemory` | Personal experience / long-term facts |
| **Live web** | [`web_search.py`](../backend/conversation/services/web_search.py) (OpenAI Responses `web_search` / Tavily) | Fallback when the session knowledge base returns nothing on ASSERTIVES/inform |

**Embedding model:** `EMBEDDING_MODEL=text-embedding-3-small`, **1536** dimensions, provider `openai` (or `fake` in tests).

Exemplars are seeded via `import_speech_act_exemplars` from `backend/conversation/data/SA_annotations.json` (committed to git); embeddings via `refresh_exemplar_embeddings`.

---

## 8. Models and tools (summary)

| Capability | Model / tool | Config |
|------------|--------------|--------|
| Facilitator planning | Default chat LLM | DB `LLMModel` (`is_default`); seed **`gpt-5.3-chat-latest`**, temp 0.7 |
| Agent utterance | Same default chat LLM | Same |
| User SA classification | Same default chat LLM | Prompt `speech_act_classifier.txt` |
| Argument summary | Same default chat LLM | Prompt `argument_summary.txt` |
| LangMem / memory extraction | Same default chat LLM | Feature flags `LANGMEM_*`, `USER_MEMORY_EXTRACTION_ENABLED` |
| Embeddings (RAG) | `text-embedding-3-small` | `EMBEDDING_*` |
| Web search | `WEB_SEARCH_MODEL` (default `gpt-5`) + web_search tool | `WEB_SEARCH_ENABLED` |
| STT | OpenAI **Whisper** `whisper-1` | REST `/api/conversation/stt/` |
| TTS | OpenAI `gpt-4o-mini-tts` / **Fish Audio** `s2-pro` / ElevenLabs | `TTS_PROVIDER` |
| Lipsync | ElevenLabs alignment *or* proportional timings from duration | Stored on `TurnRecord.lipsync` |
| Avatar animation | `@met4citizen/talkinghead` | Frontend |

There is **no separate model per conversation role** today—facilitator, agents, classifier, and summaries share `get_default_chat_llm()`.

---

## 9. Side effects after each turn

| Signal / job | Trigger | Effect |
|--------------|---------|--------|
| Argument summary | New `TurnRecord` | Async refresh of nested claims/reasons/examples on `session.argument_summary` |
| User memory extraction | User turn | Propose/save long-term `UserMemory` (rule-filtered) |
| LangMem profiles | Turn / session events | Update user / agent / relationship stores in PostgresStore |
| Session finalize | Terminate | Ensure closing summary; mark session ended |

Frontend polls argument summary for the **Speaker opinions** panel; agents also receive summary bullets in-prompt to avoid repeating covered points.

---

## 10. Soft-max closing (connection to turn manager)

```mermaid
stateDiagram-v2
  direction LR
  normal --> windingDown: near_max
  windingDown --> postMax: turn_count_ge_max
  postMax --> answeringQuestion: user_question_open
  answeringQuestion --> postMax: agent_answered
  postMax --> closing: no_open_question
  closing --> ended: closing_delivered
  postMax --> ended: hard_cap
```

This policy is implemented jointly by `conversation_phase` + `decide_next_speaker` + facilitator `is_ending` / `is_winding_down` flags—so late user questions still get answered before agents wrap up.

---

## 11. Data model (core)

- **`ConversationSession`** — topic, `max_turns`, `turn_count`, terminate/pause flags, argument summary, SA counters  
- **`AgentProfile`** — persona, display name, voice metadata  
- **`TurnRecord`** — speaker, utterance, speech_act/subtype/target, audio, lipsync, retrieval traces  
- **`Exemplar`**, **`SessionNewsChunk`**, **`UserMemory`** — RAG corpora  
- **`TurnRetrieval`** — which sources/scores were used for an agent turn  
