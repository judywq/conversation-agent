# Architecture of the Multi-Agent Conversation System

*Manuscript section. Notation and defaults reflect the implementation in `backend/conversation/`
as of the `feat/human-experiment` branch.*

---

## 1. Overview

The system implements a **facilitated multi-party spoken discussion** between one human learner
and a small ensemble of persona-based conversational agents. Its purpose is not to answer
questions but to sustain a classroom-like exchange in which the learner is repeatedly given the
floor, is addressed by name, hears differing opinions, and must respond in real time.

The central architectural commitment is the **decomposition of a conversational turn into four
independent decisions**, each assigned to a distinct module:

| Decision | Question answered | Module |
|---|---|---|
| Floor allocation | *Who speaks next?* | Turn manager |
| Illocutionary planning | *What kind of act should be performed, and toward whom?* | Facilitator |
| Grounding | *What knowledge should support the act?* | Retrieval (RAG) module |
| Surface realization | *What words, in what voice?* | Agent generator + speech stack |

Conventional chat architectures collapse all four into a single prompt. Separating them makes each
decision independently inspectable, independently testable, and — critically for an experimental
system — independently *loggable*. Every turn writes a structured trace recording the turn
manager's decision and its justification, the facilitator's plan, the retrieval channels consulted
with their scores, and the timing of each stage.

The live session is a persistent WebSocket loop. A Vue client renders the transcript, animated
talking-head avatars, microphone capture, and a continuously updated map of each speaker's
opinions. The backend advances the conversation autonomously until the turn manager determines
that the floor belongs to the human, at which point it halts and awaits input.

### 1.1 Information flow

```mermaid
flowchart TB
  subgraph client [Vue client]
    UI[Transcript view]
    Mic[Microphone capture]
    TH[TalkingHead avatars]
  end

  subgraph orch [Orchestrator]
    Loop[advance loop]
  end

  subgraph decide [Decision layer]
    TM[Turn manager]
    Phase[Phase controller]
    Fac[Facilitator]
  end

  subgraph gen [Generation layer]
    Ag[Agent generator]
    Cls[Speech-act classifier]
    Ret[Retrieval / RAG]
  end

  subgraph speech [Speech stack]
    STT[STT]
    TTS[TTS + lipsync]
  end

  subgraph persist [Persistence and memory]
    TP[Turn processor]
    Arg[Argument summary]
    Mem[User memory / speaker profiles]
  end

  UI --> Loop
  Mic --> STT
  STT --> Cls
  Loop --> TM
  TM <--> Phase
  TM -->|floor to human| UI
  TM -->|floor to agent| Fac
  Fac --> Ag
  Ret --> Ag
  Ag --> TTS
  TTS --> TP
  Cls --> TP
  TP --> UI
  TP --> TH
  TP --> Arg
  TP --> Mem
  Arg --> Ag
  Mem --> Ret
```

Two feedback edges deserve emphasis, because they are what makes the discussion cumulative rather
than a sequence of independent responses. First, the **argument summary** produced after each turn
is fed back into the agent generator's prompt, so agents can see which claims have already been
made and by whom. Second, **memory** written after user turns is fed back into retrieval, so agents
can refer to what the learner said about themselves in earlier sessions.

---

## 2. Session initialization and persona assignment

A session is created with a topic, a target length, and an agent ensemble of size
$n \in \{1,2,3\}$ (default and maximum 3). Agents are not drawn at random: they are selected to be
**psychologically complementary to the learner**.

The learner's profile carries a coarse five-factor (OCEAN) self-report, each trait taking a value
in $\{\text{low}, \text{medium}, \text{high}\}$. Each trait is mapped to a persona archetype:

| Trait | Persona archetype |
|---|---|
| Openness | Idea Explorer |
| Conscientiousness | Fact Checker |
| Extraversion | Discussion Driver |
| Agreeableness | Supportive Builder |
| Neuroticism | Tense Skeptic |

A persona receives a **complementarity score** that is *inversely* related to the learner's level
on the corresponding trait:

$$
\sigma(a) = \begin{cases}
2 & \text{if the learner's level on the mapped trait is low} \\
1 & \text{if medium} \\
0 & \text{if high}
\end{cases}
$$

Personas are ranked by $\sigma$ descending, with ties broken by a fixed priority order
(Idea Explorer $\prec$ Supportive Builder $\prec$ Discussion Driver $\prec$ Tense Skeptic $\prec$
Fact Checker), and the top $n$ are instantiated. The rationale is compensatory: a learner low in
extraversion is placed with a Discussion Driver who will actively hand them the floor, whereas a
learner already high in extraversion does not need one. For an all-medium profile the default
ensemble is therefore {Idea Explorer, Supportive Builder, Discussion Driver}.

Each instantiated agent receives a display name and a voice preset (with a constraint of at most
one male voice per session), a CEFR proficiency target inherited from the learner's level, and a
persona prompt template. Where the discussion is grounded in news, the session additionally
materializes topic knowledge into per-session chunks (§6.3).

---

## 3. The turn manager

The turn manager is a **deterministic, non-LLM policy module**. It consumes only session state and
turn history and emits a decision — terminate, yield the floor to the human, or yield the floor to
a named agent — together with a machine-readable reason string. Being deterministic, it is fully
reproducible from the transcript, which matters for experimental analysis.

### 3.1 Notation

Let $\mathcal{A} = \{a_1,\dots,a_n\}$ be the agents, $u$ the human, and
$\mathcal{P} = \mathcal{A} \cup \{u\}$ the participants. For a session $s$:

| Symbol | Meaning |
|---|---|
| $\tau$ | completed turn count (`turn_count`) |
| $M$ | target session length (`max_turns`) |
| $E$ | permitted overrun (`CONVERSATION_MAX_EXTENSION_TURNS`, default 4) |
| $c_p$ | turns completed by participant $p$ |
| $\rho_i$ | raw persona weight of agent $a_i$ |
| $w_p$ | normalized target share of participant $p$ |
| $Q(s)$ | the last turn is an unanswered question by the human |
| $C(s)$ | a closing turn has been delivered |

Sub-turn appendices (the "makeshift" speaker type, used for floor-yielding interjections that are
appended to a preceding turn) are excluded from all counts and from $\tau$.

### 3.2 Target shares

Persona weights encode how conversationally forward each archetype is:

$$
\rho_i = \begin{cases}
0.3 & \text{Discussion Driver, Idea Explorer} \\
0.2 & \text{Fact Checker, Supportive Builder, Tense Skeptic (and default)}
\end{cases}
$$

The human is guaranteed a floor share that grows as the ensemble shrinks. With
$|\mathcal{P}| = n+1$ participants, the **user floor** is

$$
w_u = \operatorname{clamp}\!\left(\frac{1}{10}\left\lceil \frac{10}{\,n+1\,} \right\rceil,\; 0.1,\; 0.9\right)
$$

giving $w_u = 0.5$ for one agent, $0.4$ for two, and $0.3$ for three. The residual mass is
distributed over agents in proportion to their persona weights:

$$
w_i = (1 - w_u)\cdot\frac{\rho_i}{\sum_{j=1}^{n}\rho_j},
\qquad\text{so that}\qquad
w_u + \sum_{i=1}^{n} w_i = 1
$$

(with a uniform fallback $w_i = (1-w_u)/n$ should all persona weights vanish). For the default
three-agent ensemble {Idea Explorer, Supportive Builder, Discussion Driver} this yields
$w_u = 0.3$ and agent shares $0.2625,\ 0.175,\ 0.2625$.

### 3.3 Deficit balancing

The core allocation rule is **proportional deficit maximization**: the floor goes to whichever
participant is furthest below its target share. Define the realized share of $p$ over a counting
set $S \subseteq \mathcal{P}$ as $c_p / T_S$ with $T_S = \sum_{q \in S} c_q$, and the deficit as

$$
\delta_p^{S} =
\begin{cases}
w_p & \text{if } T_S = 0 \\[6pt]
w_p - \dfrac{c_p}{T_S} & \text{if } T_S > 0
\end{cases}
$$

Two instantiations are used. **Open selection**, when any participant may take the floor, counts
all participants, $S = \mathcal{P}$:

$$
p^\star = \operatorname*{arg\,max}_{p \in \mathcal{P}} \;\bigl(\delta_p^{\mathcal{P}},\; \mathbb{1}[p = u]\bigr)
$$

where the pair is ordered lexicographically, so an exact tie resolves in the human's favour.
**Restricted selection**, when policy has already determined that an agent must speak (for example
to answer a question the learner has just asked), counts agents only, $S = \mathcal{A}$:

$$
a^\star = \operatorname*{arg\,max}_{a_i \in \mathcal{A}} \;\bigl(\delta_{i}^{\mathcal{A}},\; -\operatorname{id}(a_i)\bigr)
$$

with ties broken toward the lexicographically smallest agent identifier. Note that $\delta^{\mathcal{A}}$
compares agent weights $w_i$, which sum to $1-w_u$, against shares $c_i/T_{\mathcal{A}}$, which sum
to $1$. The restricted rule is therefore not merely the open rule with the human removed: it is
systematically pessimistic about every agent's deficit and consequently amplifies the relative
advantage of high-weight personas. This is benign in practice — the ordering among agents is what
matters — but it is the reason forward personas dominate agent-only selections.

The session opener is chosen among agents alone, by weight rather than deficit, since no history
exists and the human never opens:

$$
a^{\text{open}} = \operatorname*{arg\,max}_{a_i \in \mathcal{A}} \; w_i
$$

### 3.4 Policy cascade

Deficit balancing is the *default*, not the whole policy. Conversational obligations — an
unanswered question, a direct address, a raised hand — must override statistical balance, or the
discussion would feel non-responsive. The turn manager therefore evaluates an ordered sequence of
guarded rules and returns on the first whose guard is satisfied. Writing $g_k$ for the guard of
rule $k$ and $\phi_k$ for its decision:

$$
\pi(s) = \phi_{k^\star}(s), \qquad k^\star = \min\{\,k : g_k(s) \text{ holds}\,\}
$$

| $k$ | Guard $g_k$ | Decision $\phi_k$ |
|---|---|---|
| 1 | termination condition (§3.5) | terminate |
| 2 | forced user turn pending $\wedge$ user turns permitted | human |
| 3 | $\tau = 0$ | $a^{\text{open}}$ |
| 4 | $Q(s)$ — open question from the human | $a^\star$ (restricted) |
| 5 | closing turn required (§3.5) | any agent |
| 6 | raised hand $\wedge$ user turns permitted | human |
| 7 | last turn was a DIRECTIVE with a specific addressee | that addressee |
| 8 | last agent turn named an addressee inside a question | that addressee |
| 9 | last turn was a question from the human to the group | $a^\star$ (restricted) |
| 10 | human volunteered $\wedge$ user turns permitted | human |
| 11 | *(default)* | $p^\star$ (open) |

Rules 7 and 8 implement **address tracking**, the mechanism by which the system feels responsive to
being spoken to. Rule 7 reads the structured plan: if the previous turn was annotated
`DIRECTIVES` with a concrete target, that target speaks next. Rule 8 is a surface-level fallback
for cases where an agent named someone without the plan recording it, and fires when a
participant's display name appears immediately before a question mark or comma, or terminates an
interrogative sentence. Interrogativity is detected either by a terminal question mark or by a
sentence-initial auxiliary or *wh*-word, which catches the common spoken pattern of a question
punctuated as a statement.

Decisions at rules 7, 8 and 2 that would hand the floor to the human are re-routed to
$a^\star$ when user turns are no longer permitted, so that the closing phase cannot stall waiting
for an input the interface will not solicit.

### 3.5 Phase control and the soft maximum

Target length $M$ is treated as a **soft** target. A hard cutoff would routinely truncate the
discussion mid-exchange or leave the learner's final question unanswered; instead a companion phase
controller defines four regimes over $\tau$:

$$
\begin{aligned}
\textsf{user turns permitted}(s) &\iff \tau < M \\
\textsf{winding down}(s) &\iff \tau + 1 = M \;\wedge\; \tau + 1 > 1 \\
\textsf{past target}(s) &\iff \tau \ge M \\
\textsf{hard cap}(s) &\iff \tau \ge M + E
\end{aligned}
$$

and derives the two composite predicates that gate rules 1 and 5 of the cascade:

$$
\textsf{closing required}(s) \iff \tau \ge M \;\wedge\; \neg Q(s) \;\wedge\; \neg C(s)
$$

$$
\textsf{terminate}(s) \iff \textsf{flag}(s) \;\vee\; \tau \ge M + E \;\vee\; \bigl(\tau \ge M \wedge \neg Q(s) \wedge C(s)\bigr)
$$

The interaction of these is what produces a graceful ending. Once $\tau$ reaches $M$ the interface
stops offering the floor to the learner, but agents continue: any question the learner left open is
answered first (rule 4 precedes rule 5), then one agent delivers a closing turn, then the session
terminates. The overrun budget $E$ bounds the tail absolutely. $C(s)$ is recognized either from
structured annotation — a `DECLARATIONS`/`EXPRESSIVES` act with subtype `close_session` or
`thank` — or from a small set of closing surface phrases, so that a genuinely valedictory turn is
not repeated merely because the plan was mislabelled.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> normal
  normal --> windingDown: tau + 1 = M
  windingDown --> pastTarget: tau >= M
  pastTarget --> answering: open user question
  answering --> pastTarget: answered
  pastTarget --> closing: no open question
  closing --> ended: closing delivered
  pastTarget --> ended: tau >= M + E
```

Defaults are $M = 20$ at the base layer, overridden to $10$ for local development and $25$ in
production, with $E = 4$ throughout.

---

## 4. The facilitator

The facilitator is an **LLM planner that never speaks**. Given the session state and the identity
of the agent that the turn manager has selected, it emits a JSON plan constraining what that agent
will say:

| Field | Content |
|---|---|
| `type` | major speech act: `ASSERTIVES`, `DIRECTIVES`, `COMMISSIVES`, `EXPRESSIVES`, `DECLARATIONS` |
| `subtype` | act subtype within the major type |
| `target` | `user`, an agent identifier, or `everyone` |
| `content_requirement` | one imperative clause steering content, clamped to $\le 14$ words |
| `retrieval_requirement` | `none`, `memory`, `web_search`, or `exemplar` |
| `personal_experience` | whether the turn should contain a first-person anecdote |

Separating planning from realization has two consequences. It gives the turn manager structured
annotations to reason over — rule 7 of the cascade depends on `type` and `target` being explicit
rather than inferred from text — and it makes the pragmatic profile of the conversation directly
measurable and steerable.

### 4.1 Speech-act taxonomy

The taxonomy is a Searle-style five-way partition, refined into 23 subtypes, each specified in the
prompt with a definition and a corpus example. `ASSERTIVES` covers *inform*, *opinion*,
*hypothesize*, *confirm*; `DIRECTIVES` covers *suggest*, *request_info*, *request_confirm*,
*invite*, *request_action*, *request_permission*; `COMMISSIVES` covers *offer*, *promise*,
*threaten*; `EXPRESSIVES` covers *agree*, *disagree*, *acknowledge*, *thank*, *greet_welcome*,
*apologize*; `DECLARATIONS` covers *open_session*, *assign_task*, *close_session*,
*allocate_floor*.

Model output is not trusted. A coercion stage normalizes field aliases, clamps the content
requirement, rejects any `type` outside the taxonomy (defaulting to `ASSERTIVES`), and rejects any
`subtype` not licensed by its parent type (defaulting to `inform` under `ASSERTIVES`, otherwise
null). Malformed JSON degrades to a neutral `ASSERTIVES`/`opinion` plan rather than failing the
turn.

### 4.2 Distributional steering

Left unconstrained, an LLM planner over-produces questions and agreement tokens, which yields a
recognizably synthetic pragmatic profile. The facilitator is therefore steered toward empirical
corpus proportions. Let $\pi^*(t)$ be the target proportion of major type $t$ and $\hat\pi(t) = N_t / \sum_{t'} N_{t'}$
its realized proportion in the current session, where $N_t$ counts classified turns of type $t$
(incremented for agent *and* human turns alike, and for sub-turn appendices, as they are recorded).
The prompt is annotated with the under-represented set

$$
U = \{\, t : \pi^*(t) - \hat\pi(t) > \epsilon \,\}, \qquad \epsilon = 0.02
$$

and the same construction is applied to conditional subtype distributions within `ASSERTIVES` and
`DIRECTIVES`. Targets are:

| Major type | $\pi^*$ | | `ASSERTIVES` subtype | $\pi^*$ | | `DIRECTIVES` subtype | $\pi^*$ |
|---|---|---|---|---|---|---|---|
| ASSERTIVES | 0.74 | | inform | 0.72 | | request_info | 0.61 |
| DIRECTIVES | 0.15 | | opinion | 0.21 | | suggest | 0.14 |
| EXPRESSIVES | 0.09 | | hypothesize | 0.04 | | request_confirm | 0.12 |
| COMMISSIVES | 0.01 | | confirm | 0.03 | | invite | 0.08 |
| DECLARATIONS | 0.01 | | | | | request_action | 0.04 |
| | | | | | | request_permission | 0.01 |

This is *soft* steering: the model is told which categories are running below their corpus share
and asked to prefer them when context allows, rather than being forced to sample from the
distribution. Before any turn is classified the targets are presented as priors.

### 4.3 Deterministic plan overrides

Two post-hoc rules override the model's plan where conversational obligation outweighs planning
freedom.

The **question-answering override** fires whenever the learner has left a question open, whether
addressed to an individual or to the group. It rewrites the plan to `ASSERTIVES`/`opinion` targeted
at the user with the content requirement *"Answer the user's question directly first"*, and
suppresses anecdote mode. Critically it remains active during wind-down and closing, which is what
guarantees that a question asked late is answered rather than talked past.

The **anecdote override** fires in the ordinary middle of a discussion when an opportunity for
reciprocal personal sharing is detected — the learner has just invited it, someone has just told a
personal story, or the topic is campus-related and no agent has yet offered an anecdote after three
turns. It sets `personal_experience`, forces `memory` retrieval, and requests a brief first-person
example. Anecdote opportunities are detected lexically over the last two turns, and anecdote
density is estimated by counting lived-experience cues across agent turns, so that sharing is
prompted by context rather than on a fixed schedule.

### 4.4 Context window

The facilitator sees the last **three** turn groups, serialized as speaker-labelled messages,
during normal operation. During wind-down and closing it instead receives a **numbered transcript
of the whole session**, since composing a valid summary or closing requires global rather than
local context. The agent generator applies the same policy.

---

## 5. The agent generator

The agent generator realizes a plan as an utterance. It is the only module whose output the learner
hears verbatim.

### 5.1 Prompt assembly

Each persona has its own prompt template, composed with a shared base. The template is populated
with: the agent's display name, major, and CEFR proficiency guidance; the topic; the conversation
history (windowed as in §4.4); the argument-summary bullets; the plan's target, target type, and
target display name; the plan's speech act, subtype, and content requirement; the retrieved context
block; the permitted audio-tag vocabulary; wind-down and closing flags; and, in anecdote mode, the
agent's accumulated personal profile plus an explicit priority instruction.

Proficiency guidance is resolved from the learner's own recorded speech where available, falling
back to the persona's configured guidance and then to a CEFR level default of B2. Agents thus
calibrate to the learner rather than to a fixed register.

### 5.2 Output constraints

LLM output is post-processed by a deterministic filter chain, applied in order:

1. Dash-like punctuation is removed (em dash, en dash, hyphen) to keep the register spoken rather than written.
2. At most **two** question marks are retained; text after the second is discarded.
3. A terminal question mark is converted to a period unless the act is a request-like `DIRECTIVE` (`request_info`, `request_confirm`, `request_action`, `request_permission`, `invite`), enforcing agreement between annotated illocutionary force and surface form.
4. The utterance is truncated to at most **3** sentences on ordinary turns, **4** while winding down, **5** on a closing turn.
5. For request-like directives, an interrogative sentence punctuated as a statement is repaired to a question, including the pattern *"..., Name."* → *"..., Name?"*.
6. For directives with a concrete addressee whose name does not yet appear, the name is appended to the final question (*"..., Name?"*) rather than prepended, since a sentence-initial name reads as summoning rather than inviting.

The sentence and question caps are the primary defence against the monologuing that otherwise
dominates multi-agent LLM discussions, and the reason turn-taking remains brisk enough to feel
conversational.

Two variants of the text are produced: a clean transcript form with audio tags stripped, and a
synthesis form retaining only tags the TTS provider recognizes.

### 5.3 Repetition detection

Every generated utterance is compared against recent turns. For a candidate $x$ and prior $y$, with
$\mathrm{SM}$ the normalized sequence-matcher ratio and $J$ the token Jaccard index:

$$
D(x,y) = 0.6\cdot\mathrm{SM}(x,y) + 0.4\cdot J(x,y)
$$

An utterance is flagged as repetition when $\max_y D(x,y) \ge 0.75$, evaluated over the last 20
turns and skipped for candidates shorter than 4 tokens. The score, threshold, matched turn, and
reason are persisted on the turn record. Detection is currently **observational** — flagged turns
are recorded and logged, not suppressed — which supplies the measurements needed to calibrate a
future regeneration policy.

---

## 6. The retrieval (RAG) module

Retrieval serves a purpose broader than factual grounding: alongside topic knowledge it supplies
**stylistic exemplars** of the planned speech act and **autobiographical material** for anecdotes.
Six logical sources are supported: `exemplar`, `news`, `memory`, `session`, `knowledge`, `web`.

### 6.1 Source resolution

The facilitator's `retrieval_requirement` is expanded to a source set, then adjusted by
persona-, plan-, and state-dependent rules:

- `web_search` $\mapsto$ `{web}`; `memory` $\mapsto$ `{memory, session, knowledge}`; `exemplar` $\mapsto$ `{exemplar}`; `none` $\mapsto$ $\emptyset$.
- `exemplar` is added **only for low-frequency acts** (`COMMISSIVES`, `DECLARATIONS`, each about 1% of the annotated corpus), where attested wording is most valuable; frequent acts such as `ASSERTIVES`/`inform` are generated without exemplar scaffolding, and an explicit `exemplar` requirement cannot override the gate.
- `news` is added on every `ASSERTIVES`/`inform` turn, whichever agent speaks, and regardless of whether the session has materialized topic chunks: the session knowledge base is always consulted first for informing moves.
- `web` is never requested up front. It runs as a **fallback** only when the knowledge base returns no items for an `ASSERTIVES`/`inform` turn, whether because the session has no chunks or because the chunks miss the query. Persona plays no part in this; there is no Fact Checker special case.
- Anecdote plans add the memory group.
- If the immediately preceding turn was the learner's, `web` is **removed** and the fallback is suppressed, trading grounding for latency: the learner has just spoken and is waiting.

The query is composed from the topic, the plan's content requirement, and the last speaker's line.

### 6.2 Hybrid recall and fusion

Corpus-backed sources (exemplars, session news, user memories) use a two-channel hybrid retrieval
with rank fusion. For a query $q$ with token set $T(q)$ (alphanumeric tokens of length $\ge 2$,
case-folded):

**Keyword channel.** Term presence is counted over the document body, with title matches weighted
double:

$$
s_{\mathrm{kw}}(d,q) = \sum_{t \in T(q)} \mathbb{1}\bigl[t \subseteq \mathrm{body}(d)\bigr] \;+\; 2\sum_{t \in T(q)} \mathbb{1}\bigl[t \subseteq \mathrm{title}(d)\bigr]
$$

Documents scoring zero are discarded; the top $K_k$ survive, ranked $\rho_k(d)$.

**Vector channel.** Query and documents are embedded into $\mathbb{R}^{1536}$ and ranked by cosine
distance $d_{\cos}$ in pgvector, with similarity $\mathrm{sim}(d,q) = 1 - d_{\cos}(d,q)$; the top
$K_v$ survive, ranked $\rho_v(d)$. Only documents whose stored embedding matches the *current*
model and dimensionality participate, so a model change degrades to keyword-only rather than
comparing incompatible vectors.

**Fusion.** Channels are merged per document by reciprocal rank fusion:

$$
r(d) = \frac{\alpha_k}{k_{\mathrm{rrf}} + \rho_k(d)} + \frac{\alpha_v}{k_{\mathrm{rrf}} + \rho_v(d)}
$$

with a term omitted when the document is absent from that channel. A second, magnitude-sensitive
score is retained for cross-source comparison:

$$
g(d) = s_{\mathrm{kw}}(d,q) + \max\bigl(\mathrm{sim}(d,q),\,0\bigr), \qquad g(d) \leftarrow r(d) \text{ if } g(d) = 0
$$

Within a source, documents are ordered by $\bigl(-r(d),\,-g(d),\,\mathrm{id}(d)\bigr)$ — RRF first,
$g$ as tie-break, identifier for full determinism — and truncated to $\mathrm{top}_k$. Across
sources, the pooled items are re-ranked by $g$ alone and truncated again. Web results are assigned
a sentinel $g = 1000$, which pins live search above all corpus material whenever it is present.

Defaults: $K_k = K_v = 20$, $k_{\mathrm{rrf}} = 60$, $\alpha_k = \alpha_v = 1.0$,
$\mathrm{top}_k = 5$ for agent turns, vector recall enabled.

### 6.3 Knowledge stores

| Store | Backing | Role |
|---|---|---|
| Speech-act exemplars | `Exemplar` rows tagged `speech_act_exemplar`, imported from an annotated corpus | Style and intent models for the planned act |
| Session news chunks | `SessionNewsChunk`, materialized per session from selected articles or a web context | Topic knowledge for this discussion |
| User memory | `UserMemory` rows plus LangMem stores | Autobiographical and long-term facts |
| General knowledge | Untagged `Exemplar` rows | Background material |
| Live web | Search provider, on demand | Verifiable current facts |

Exemplar retrieval is additionally **label-filtered** by the planned speech act and subtype. Because
label match alone is informative even when no query term hits, exemplars matching the label but
absent from both channels are appended with a nominal keyword score of $0.1$ and no rank,
so they sort below genuinely recalled items but remain available. Their provenance is recorded as
`label_filter`.

Retrieved context is rendered as a structured block carrying, per item, source, title, URI, and
excerpt (360 characters), plus for exemplars the speech-act label, source file, and neighbouring
sentences. Exemplars are explicitly framed in the prompt as style guidance and not as citable
fact. When a source yields nothing, an explicit instruction to continue from conversation context
and invent no citations is injected — a deliberate choice, since a silent empty context invites
fabrication.

### 6.4 Degradation and tracing

Every source is assigned one of four statuses: `success`, `no-results`, `skipped`, `failed`.
Vector-channel failures are caught and logged, leaving keyword results intact: a keyword hit still
reports the source as successful, and only a vector-only search with no keyword candidates reports
failure. Query, requested sources, per-source statuses, per-item scores and channels, and the
rendered block are persisted per turn, so any agent utterance can be traced to the evidence that
informed it.

---

## 7. The speech-act classifier

Human turns are annotated by the same taxonomy, so that both sides of the conversation are
measurable on one scale and so that address tracking works symmetrically.

The classifier receives the utterance, the participant name map, the last three turn groups, and
the full taxonomy with definitions and examples; it returns a plan-shaped JSON object, passed
through the same coercion stage as facilitator output. It tolerates list-valued responses by
selecting the item whose `sentence` field matches the utterance, falling back to the first item, and
degrades to `ASSERTIVES`/`opinion` on unparseable output.

One targeted repair follows. When the classifier returns `DIRECTIVES` with a missing or group
target, a name-matching fallback scans the utterance for a participant display name — preferring
occurrences adjacent to punctuation, then any word-boundary match — and assigns that participant as
target. This matters because rule 7 of the turn manager's cascade consumes exactly this field: a
learner who says *"What do you think, Emma?"* is routed to Emma only if the classifier's target
survives. The same repair is applied to agent turns after generation, catching cases where the
generator named an addressee the facilitator had not planned for.

---

## 8. The speech stack

**Speech-to-text.** Microphone audio is posted to a REST endpoint and transcribed by OpenAI
`whisper-1`; the transcript then follows the identical path as typed text — classification, then
persistence — so modality does not affect downstream processing. Audio is retained as `UserAudio`
and linked to its turn.

**Text-to-speech.** Synthesis is provider-abstracted behind a single interface, selected by
`TTS_PROVIDER`:

| Provider | Model default | Notes |
|---|---|---|
| OpenAI | `gpt-4o-mini-tts` | Default configuration |
| Fish Audio | `s2-pro` | Reference-ID voice cloning, MP3 |
| ElevenLabs | `eleven_v3` | Returns character-level timing alongside audio |

Each provider call is wrapped in bounded retry with backoff and provider-specific connect and read
timeouts; synthesis failure yields a turn with text but no audio rather than a lost turn.

**Lip-sync.** Avatar animation requires per-word timings. Where the provider returns character-level
alignment (ElevenLabs), word boundaries are recovered by walking the character stream and matching
tokens. Otherwise timings are derived proportionally from decoded audio duration and word lengths.
Either way the result is stored on the turn record and shipped to the client, where a talking-head
component drives viseme animation. The fallback path is what keeps avatar animation available
across all three providers.

---

## 9. Memory subsystems

Three memory mechanisms operate on distinct timescales.

**Short-term memory** is the last three turn groups, reconstructed from turn records including
sub-turn appendices and rendered as speaker-labelled messages. During wind-down and closing this is
replaced by a numbered full transcript (§4.4).

**Argument summary** is a session-scoped structured representation of positions: per speaker, a set
of claims, each with reasons, each with explanations. It is refreshed asynchronously — a `post_save`
signal on new non-appendix turns schedules a background LLM call on a dedicated thread pool, with
scheduling coalesced under a lock so bursts collapse into one refresh. New output is *merged* with
the previous summary rather than replacing it, with claims, reasons, and explanations deduplicated
by normalized text key and clamped in length. The summary serves two consumers: the client's
speaker-opinions panel, and the agent generator's prompt, where it discourages restating covered
ground.

**Long-term memory** has two complementary implementations. A lightweight episodic store keeps
`UserMemory` rows with pgvector embeddings, populated after user turns by an LLM that only
*proposes* candidates — backend rules decide what is saved, rejecting invalid types,
low-confidence candidates, transient topics, generated sample text, sensitive information,
duplicates, and claims attributable to agents rather than the learner. Stable profile fields
(preferred name, major, CEFR level) are synchronized without any LLM, so profile sync survives
disabling extraction. Alongside this, structured **speaker profiles** are maintained through LangMem
over a LangGraph `PostgresStore` in the same database, in three namespaces: the learner's personal
profile, per-agent personal profiles (the fictional biography an agent has established, which is
what makes its anecdotes self-consistent across turns), and per-pair relationship profiles. Store
embeddings use the same model and dimensionality as corpus retrieval.

Retrieval draws from both stores, merging LangMem results ahead of legacy episodic rows.

---

## 10. Orchestration and observability

The WebSocket consumer owns session lifecycle — start, resume, pause, raise-hand, volunteer,
terminate, user turn — and runs the **advance loop**, whose structure is:

```mermaid
sequenceDiagram
  participant L as Advance loop
  participant TM as Turn manager
  participant F as Facilitator
  participant R as Retrieval
  participant G as Agent generator
  participant S as TTS + lipsync
  participant P as Turn processor

  L->>TM: decide next speaker
  TM-->>L: decision + reason
  alt terminate
    L->>P: finalize session
  else floor to human
    L-->>L: emit need_user_turn, halt
  else floor to agent
    L-->>L: emit status thinking
    L->>F: build plan
    F-->>L: plan
    L->>R: resolve sources
    R-->>L: source set
    opt web in sources
      L-->>L: emit status searching_online
    end
    L->>G: generate utterance
    G->>R: retrieve top_k = 5
    R-->>G: rendered context
    G-->>L: utterance + tts variant
    L->>S: synthesize with lipsync
    S-->>L: audio url + timings
    L->>P: persist turn
    P-->>L: turn record
    L-->>L: emit turn, loop
  end
```

The loop runs as a supervised background task; it re-reads session state on every iteration, so
pause, terminate, and externally-set flags take effect within one turn. If an agent turn raises,
the loop distinguishes recoverable from terminal failure: past the target length it finalizes the
session, otherwise it hands the floor to the learner so the discussion continues.

Interface status transitions are deliberately ordered to make latency legible. `thinking` is
emitted *before* planning begins, and `searching_online` only once source resolution confirms that
web retrieval will actually run — the learner is told what the delay is for, not merely that there
is one.

Observability is first-class. A `TurnEngineLog` table records structured events per component
(turn manager, turn processor, and others) with level, event name, free-text message, JSON context,
turn and sub-turn indices, and a **correlation identifier** regenerated each loop iteration, which
stitches together the decision, plan, retrieval, generation, and synthesis records for a single
turn. The turn manager logs its full input state alongside its decision, making every floor
allocation reconstructible after the fact. Per-stage wall-clock timings for utterance generation
and synthesis are recorded on each turn.

---

## 11. Model and tool inventory

| Function | Model / tool | Configuration |
|---|---|---|
| Facilitator planning | Default chat LLM | Database-registered `LLMModel` with `is_default`; seeded to `gpt-5.3-chat-latest` |
| Agent utterance generation | Same default chat LLM | Persona prompt templates |
| User speech-act classification | Same default chat LLM | Classifier prompt |
| Argument summary | Same default chat LLM | Summary prompt, background thread pool |
| Memory extraction and profiles | Same default chat LLM | LangMem; `USER_MEMORY_EXTRACTION_ENABLED`, `LANGMEM_*` |
| Scenario construction | Same default chat LLM | Scenario prompt, optional news or web grounding |
| Embeddings | `text-embedding-3-small`, 1536-d | `EMBEDDING_PROVIDER` (`openai` \| `fake`); pgvector cosine index |
| Live web search | OpenAI Responses API with the `web_search` tool (default model `gpt-5`), or Tavily | `WEB_SEARCH_ENABLED`, `WEB_SEARCH_PROVIDER`; disabled by default |
| Speech-to-text | OpenAI `whisper-1` | REST transcription endpoint |
| Text-to-speech | `gpt-4o-mini-tts` \| Fish Audio `s2-pro` \| ElevenLabs `eleven_v3` | `TTS_PROVIDER` |
| Lip-sync | Provider character alignment, else proportional timing | Stored per turn |
| Avatar rendering | TalkingHead component | Client-side |
| Orchestration | Django Channels (WebSocket), LangChain chat abstractions, Celery for periodic work | — |
| Storage | PostgreSQL with pgvector; LangGraph `PostgresStore` for profiles | — |

Two properties of this inventory are worth stating explicitly.

First, there is **no per-role model specialization**. Facilitator, agents, classifier, summarizer,
and memory extractor all resolve the same default chat model through one factory. The registry
already carries a purpose-keyed configuration table, so role-specific assignment is a configuration
change rather than an architectural one — the natural next step would be a smaller, cheaper model
for classification and summarization, reserving the strongest model for utterance generation.

Second, **the effective sampling temperature is provider-dependent**. The factory requests
temperature 0.7, but the OpenAI branch of the model constructor does not forward it, so OpenAI
models — including the seeded default — run at the provider's own default while Anthropic, Groq,
DeepSeek, and Gemini models honour 0.7. Any experiment comparing generation across providers must
account for this, and the discrepancy should be resolved before temperature is treated as a
controlled variable.

---

## 12. Data model

| Entity | Content |
|---|---|
| `ConversationSession` | Topic, scenario, news linkage, $\tau$, $M$, agent count, previous speaker, pause/terminate/forced-turn/raise-hand flags, speech-act counters, argument summary |
| `AgentProfile` | Session-scoped persona: identifier, display name, personality (persona, source trait, voice metadata), traits (style, proficiency, complementarity), voice id |
| `TurnRecord` | Speaker and type, utterance and synthesis variant, speech act / subtype / target, turn and sub-turn index, input source, audio URL, lip-sync timings, repetition-detection fields |
| `TurnRetrieval` | Per-turn retrieval trace: query, requested sources, statuses, scored items, rendered context |
| `TurnEngineLog` | Structured per-component events with correlation identifier |
| `Exemplar` | Corpus snippet with metadata and embedding; speech-act exemplars are tagged in metadata |
| `SessionNewsChunk` | Session-scoped topic chunk with embedding and provenance |
| `UserMemory` | Episodic long-term memory with type, provenance, and embedding |
| `UserAudio` | Retained learner recordings linked to turns |

The `turn_index` / `subturn_index` pair encodes the distinction between a **turn** and an
**appendix to a turn**. Appendices — used for short floor-yielding interjections such as inviting
the learner to respond — share the preceding turn's index, do not advance $\tau$, do not change the
previous speaker, and are excluded from balancing counts, while still appearing in history and
still incrementing speech-act counters. The mechanism is implemented and tested but is not
currently exercised by the live loop; invitation behaviour is presently achieved through the
facilitator's `DIRECTIVES`/`invite` acts instead.

---

## 13. Design summary

The architecture's distinctive properties follow from a single principle: **each conversational
decision is made by the simplest mechanism that can make it well, and every decision is recorded.**

- Floor allocation is deterministic policy, not LLM judgment. It is reproducible, auditable, and guarantees the learner a floor share.
- Pragmatic form is planned separately from wording, in a labelled taxonomy, which makes the conversation's illocutionary profile measurable and steerable toward corpus proportions.
- Session length is a soft target with a bounded overrun, so discussions end on a resolved exchange rather than mid-turn.
- Grounding covers style and autobiography as well as fact, and every retrieval degrades to a weaker channel rather than failing.
- Surface constraints on length, question count, and punctuation are enforced deterministically after generation, not requested in a prompt.
- Provider dependencies for speech, search, and generation sit behind interfaces with fallbacks, so no single external service failure ends a session.

The principal limitations are correspondingly clear: one model serves every role, temperature is not
uniformly controlled across providers, repetition is detected but not suppressed, and distributional
steering of speech acts is advisory rather than enforced. Each is a bounded, local change rather
than a structural one — which is itself a consequence of the decomposition.
