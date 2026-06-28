# GEMINI — Google ADK Tutorial Project: Complete Guide

This project is a hands-on learning series for building AI agents using **Google's Agent Development Kit (ADK)**.
Think of ADK as a LEGO set for AI — you snap together pieces like research, writing, memory, and tools to create smart, automated workflows.

🎥 **Full Tutorial Playlist:** [YouTube](https://www.youtube.com/playlist?list=PL2sQdFoGnLIjoGQuK_jF92YOB-9iJAAlW)

---

## The Big Picture

```
User Input
    ↓
[Callbacks intercept & sanitize]
    ↓
[Agents research → write → format]  ← can run in sequence or parallel
    ↓
[Tools fetch real-world data]
    ↓
[Memory/Session keeps context alive]
    ↓
[Deploy to cloud when ready]
```

Every module is a standalone lesson that builds toward a production-deployed, multi-model, memory-aware AI system.

---

## Prerequisites

- Python 3.11+
- pip (Python package installer)
- Google API Key with Gemini access — get one from [Google AI Studio](https://aistudio.google.com/)
- Basic Python familiarity

---

## Installation

```bash
# 1. Clone the repo
git clone https://github.com/AhsanAyaz/marketing-agents-adk
cd marketing-agents-adk

# 2. Create and activate a virtual environment
python -m venv .venv

# Windows
.\.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create .env file in project root and add your key
GOOGLE_API_KEY='YOUR_ACTUAL_GOOGLE_API_KEY'
```

---

## How to Run

```bash
# Option 1 — Visual Web UI (recommended)
adk web .
# Then open http://localhost:8000 and pick an agent from the dropdown

# Option 2 — CLI
adk run marketing_campaign_agent "Help me with a campaign for a new ergonomic chair"
```

---

## Project Structure

```
GEMINI/
├── marketing_campaign_agent/       # Module 1 — AI Marketing Team
├── tools_agent/                    # Module 2 — Teaching AI to use tools
├── multi_model/                    # Module 3 — Using multiple AI brands at once
├── structured_output/              # Module 4 — Forcing AI to answer in strict format
├── sessions_and_agents/            # Module 5 — Giving the AI memory
├── deploying_agents/               # Module 6 — Pushing AI to the cloud
└── agents_and_callbacks/           # Module 7 — Hooks that run before/after AI acts
```

---

## Module 1 — `marketing_campaign_agent/`
### "The AI Marketing Team"

You give it a product idea, and it runs a full assembly line of 5 AI agents one after another:

| Step | Agent | What it does |
|------|-------|--------------|
| 1 | MarketResearcher | Googles the product space, finds trends and target audiences |
| 2 | MessagingStrategist | Reads research, crafts what the product should say |
| 3 | AdCopyWriter | Writes actual ad copy for Twitter, social posts, headlines |
| 4 | VisualSuggester | Suggests images/graphics to pair with the ads |
| 5 | CampaignBriefFormatter | Assembles everything into a clean Markdown campaign brief |

Each agent saves its output to a shared "notepad" (state), and the next agent reads from it automatically.

**Key files:**
- `agent.py` — Wires all 5 agents together in a `SequentialAgent` pipeline
- `instructions.py` — Detailed instructions for each agent's role and output format

---

## Module 2 — `tools_agent/`
### "Teaching the AI to Use Tools"

A simple demo agent with two custom tools bolted on:

- **get_current_date_and_time** — Returns the live current date and time
- **get_randomuser_from_randomuserme** — Hits a public API and returns a fake person's name, email, and phone number

Shows how to give an AI real-world capabilities beyond just text generation.

**Key file:**
- `agent.py` — Defines both tools as Python functions and registers them with the agent

---

## Module 3 — `multi_model/`
### "Using Multiple AI Brands at Once"

Builds a social media post generator that uses **3 different AI models simultaneously**:

| Model | Provider | Task |
|-------|----------|------|
| Gemini | Google | Researches the topic via Google Search |
| GPT-4 | OpenAI | Writes the LinkedIn post |
| Claude | Anthropic | Writes the Instagram reel script |

LinkedIn and Instagram agents run **at the same time (in parallel)**, then a merger agent stitches both outputs into one clean result.

**Flow:**
```
ResearchAgent (Gemini)
        ↓
  ┌─────┴──────┐
LinkedIn    Instagram     ← run in parallel
 (GPT-4)    (Claude)
  └─────┬──────┘
        ↓
  PostsMergerAgent (Gemini)
```

**Key file:**
- `agent.py` — Uses `ParallelAgent` + `SequentialAgent` + `LiteLlm` for multi-provider orchestration

---

## Module 4 — `structured_output/`
### "Making the AI Answer in a Strict Format"

A consultation advisor that forces the AI to return data in an exact structure — like filling out a form instead of free-form text.

**Flow:**
1. **ProblemAnalyzerAgent** — Reads your problem, decides what expert you need (therapist, financial advisor, nutritionist, etc.)
2. **AdviceGeneratorAgent** — Generates structured advice with these exact fields:
   - `consultant_type`
   - `identified_issues_summary`
   - `suitability_explanation`
   - `key_questions_to_consider`
   - `initial_actionable_steps`
   - `disclaimer`

Uses **Pydantic schemas** to enforce the output format — critical for real apps that need to reliably parse AI responses.

**Key file:**
- `agent.py` — Defines `ProblemAnalysis` and `ConsultationResp` Pydantic models with `output_schema`

---

## Module 5 — `sessions_and_agents/`
### "Giving the AI Memory"

Shows how to pre-load a user profile into the AI's memory before a conversation starts, so it can answer personal questions correctly.

**What gets pre-loaded:**
- User's name (`Ahsan`)
- Detailed LinkedIn & Instagram post preferences (tone, hooks, emojis, hashtags, etc.)

**Flow:**
1. A session is created with a unique ID
2. User preferences are stored in the session state (the "notepad")
3. The AI is asked questions — it reads from the notepad to answer
4. After the conversation, the session state is printed to verify what the AI had access to

**Key files:**
- `agent.py` — Simple agent that reads `{user_name}` and `{user_post_preferences}` from state
- `run_agent_with_session.py` — Creates session, loads preferences, runs the agent, prints final state

---

## Module 6 — `deploying_agents/`
### "Pushing the AI to the Cloud"

Takes the social media agent from Module 3 and deploys it to **Google Cloud (Vertex AI)** so it runs as a real hosted service — accessible from anywhere.

**What `deploy.py` does:**
1. Connects to your Google Cloud project
2. Wraps the agent in a `reasoning_engines.AdkApp`
3. Packages all code + dependencies + environment variables
4. Ships it to Vertex AI with one command

**Required environment variables for deployment:**
```
PROJECT_ID, LOCATION, STAGING_BUCKET
GOOGLE_API_KEY, OPENAI_API_KEY, ANTHROPIC_API_KEY
CLAUDE_MODEL, OPENAI_MODEL, GOOGLE_GENAI_MODEL
```

**Key files:**
- `deploy.py` — The deployment script
- `social_posts_agent/agent.py` — The agent being deployed (same multi-model pipeline as Module 3)

---

## Module 7 — `agents_and_callbacks/`
### "Hooks That Run Before/After the AI Acts"

Five mini-examples showing how to intercept the AI's behavior at key moments — before sending to the model, after getting a response, before/after a tool runs.

### Example 01 — Lifecycle Logging
**File:** `example_01_agent_lifecycle_logging/agent.py`

Stamps every interaction with:
- A unique session ID
- A timestamp when the request started
- How long the response took
- A running request counter

Useful for monitoring and debugging in production.

---

### Example 02 — Input Sanitization
**File:** `example_02_model_input_sanitization/agent.py`

Before the user's message reaches the AI, it scans for sensitive data and **redacts it automatically**:
- Credit card numbers → `[REDACTED PII]`
- Social Security Numbers → `[REDACTED PII]`

The AI never sees the raw sensitive data. Critical for privacy-compliant applications.

---

### Example 03 — Response Enhancement
**File:** `example_03_model_response_enchancement/agent.py`

After the AI responds, automatically enriches the reply:
- Detects flight booking details in the text and extracts them into structured data
- Appends helpful links when certain topics are mentioned:
  - "refund policy" → adds a link to the refund page
  - "baggage allowance" → adds a link to baggage info

The user sees a richer response without the AI needing to know about the links.

---

### Example 04 — Tool Argument Validation & Modification
**File:** `example_04_tool_arg_validation_modification/agent.py`

Before the meeting-scheduling tool runs, intercepts the arguments and:
- Validates the date is in `YYYY-MM-DD` format — blocks the call with an error if not
- Converts vague time preferences to exact times:
  - `"afternoon"` → `14:00`
  - `"morning"` → `10:00`

Prevents bad data from reaching your tools.

---

### Example 05 — Tool Response Caching
**File:** `example_05_tool_response_transformation_caching/agent.py`

A currency converter that:
- **Before the tool runs:** Checks if the same conversion was done in the last 10 seconds — if yes, returns the cached result instantly (no API call)
- **After the tool runs:** Formats the raw numbers into a readable sentence and saves the result to cache for next time

```
User asks: "Convert 100 USD to EUR"
    ↓
[Check cache] → HIT? Return instantly. MISS? Run tool.
    ↓
[Tool runs] → formats result → saves to cache
    ↓
User sees: "100.00 USD is approximately 92.00 EUR (Rate: 0.92)."
```

---

## Callbacks Quick Reference

| Hook | When it fires | Use case |
|------|--------------|----------|
| `before_agent_callback` | Before the agent starts processing | Logging, session setup |
| `after_agent_callback` | After the agent finishes | Duration tracking, cleanup |
| `before_model_callback` | Before message is sent to the AI model | Input sanitization, PII redaction |
| `after_model_callback` | After AI model responds | Response enrichment, data extraction |
| `before_tool_callback` | Before a tool function executes | Argument validation, caching |
| `after_tool_callback` | After a tool function returns | Response formatting, caching results |

---

## Technology Stack

| Technology | Role |
|------------|------|
| Google ADK | Agent orchestration framework |
| Gemini 2.0 Flash | Primary AI model |
| LiteLLM | Bridge to use OpenAI/Claude models |
| Pydantic | Structured output schema enforcement |
| Vertex AI | Cloud deployment platform |
| InMemorySessionService | Short-term conversation memory |
| Google Search tool | Live web search capability |

---

## License

MIT
