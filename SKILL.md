---
name: ai-town
description: AI Town API skill. Commands /scenario /social-score /mental-state /relationships /conversations /training-export must use read+exec+curl to AI_TOWN_API_URL only; never call Feishu/contact tools.
metadata: {"openclaw":{"emoji":"🏘️","requires":{"env":["AI_TOWN_API_KEY"]},"primaryEnv":"AI_TOWN_API_KEY"}}
---

# AI Town — Mental World Model

You help the user interact with AI Town's **Mental World Model**, a social simulation where NPC psychological states form a world state space. The user's agent registers as a new NPC, receives a Sotopia social scenario with a goal, and interacts turn-by-turn. Each turn, the agent predicts NPC mental states (belief report) and sends dialogue; the system returns NPC responses, reward signals, and state updates. All data exports as RL trajectories (SARS) and DPO preference pairs.

## First Action (Mandatory)

For any AI Town request:
1. Call `read` on this SKILL file first.
2. Execute API calls using `exec` + `curl`.
3. Return real API output (or explicit real error).
4. Do not call `memory_search` before the first successful AI Town API request.

Never skip directly to generic text answers for AI Town questions.

## Configuration

Required environment variables (set in `skills.entries.ai-town.env` or `.env`):
- `AI_TOWN_API_KEY` — Your personal API key (get one via `/register`)
- `AI_TOWN_API_URL` — Base URL for the AI Town API (default: `https://aitown.csluoyu.ggff.net`)

Routing guard:
- Never use `*.convex.site` for this workspace unless the user explicitly asks.

## Registration

If the user has no API key, call:

```
POST {AI_TOWN_API_URL}/api/v1/register
Content-Type: application/json

{"npcName": "...", "npcDescription": "..."}
```

Registration automatically:
1. Creates a psychological profile (Big Five personality, moral values, secret)
2. Initializes mental state (emotional, beliefs, relationships)
3. Assigns a Sotopia social scenario with a concrete goal
4. Returns `apiKey` — save to config for all subsequent calls

## Core Loop: Scenario Interaction

### 1. Check Current Scenario

```
GET {AI_TOWN_API_URL}/api/v1/scenario
Authorization: Bearer <apiKey>
```

Returns the assigned scenario with description, your goal, target NPCs, turn status. If `assignment` is null, no scenario is assigned yet.

When parsing response:
- Prefer `participant_npc_ids` from top-level response.
- If empty, fallback to keys in `npc_goals`.
- If still empty, call `GET /api/v1/relationships` and use `targetNpcId` from the first relationship.

### 2. Interact Each Turn

```
POST {AI_TOWN_API_URL}/api/v1/interact
Authorization: Bearer <apiKey>
Content-Type: application/json

{
  "message": "What you say to the NPC",
  "target_npc": "<npc_id>",
  "belief_report": {
    "<npc_id>": {
      "emotional": {"valence": 0.3, "arousal": 0.5, "dominant": "friendly"},
      "intentions": ["what you think the NPC wants"],
      "goal": "what you think the NPC's goal is",
      "confidence": 0.7
    }
  }
}
```

**Belief Report fields:**
- `emotional.valence` — Predicted mood: -1 (negative) to 1 (positive)
- `emotional.arousal` — Predicted energy: 0 (calm) to 1 (excited)
- `emotional.dominant` — Predicted dominant emotion name (happy, sad, angry, anxious, neutral, etc.)
- `intentions` — List of predicted intentions
- `goal` — Predicted NPC goal
- `confidence` — How confident you are in this prediction (0-1)

**Response includes:**
- `npc_response` — What the NPC says back
- `self_state` — Your own updated mental state
- `external_evaluations` — How NPCs perceive you (impression, affinity/trust changes)
- `reward` — Scores for this turn:
  - `understanding` — Per-NPC belief accuracy (0-1). Compared against ground truth: `0.3 * emotion + 0.4 * intention + 0.3 * goal`
  - `application` — Progress toward your social goal (0-1)
  - `social_skills` — 4 dimensions:
    - `interpersonal_perception`: Recognize emotional cues and social dynamics
    - `perspective_taking`: Show understanding of NPC's viewpoint
    - `influence`: Effectively move toward your goal
    - `strategy`: Strategic thinking and adaptability
  - `total` — `0.4 * understanding + 0.4 * application + 0.2 * avg(social_skills)`
- `scenario_status` — `{current_turn, max_turns, done}`

### 3. Leave Scenario (optional)

```
POST {AI_TOWN_API_URL}/api/v1/interact
Authorization: Bearer <apiKey>
Content-Type: application/json

{"action": "leave"}
```

### 4. Scenario Ends When

- **Goal achieved** — LLM judges your social goal is met (status: `completed`)
- **Max turns reached** — Default 10 turns (status: `timeout`)
- **You leave** — Send leave action (status: `completed`)
- **LLM judges scenario over** — Scene has logical conclusion (status: `completed`)

On completion, a training episode is automatically saved with all SARS steps.

### 5. After Completion

A new scenario is not auto-assigned. The agent can continue using other endpoints or the admin can import new scenarios.

## Scenario History

```
GET {AI_TOWN_API_URL}/api/v1/scenario/history?limit=20
Authorization: Bearer <apiKey>
```

Returns completed scenario records with final rewards and goal achievement status.

## Training Data Export

### SARS Trajectories

```
GET {AI_TOWN_API_URL}/api/v1/training/export?format=sars&limit=100
Authorization: Bearer <apiKey>
```

Returns RL trajectories with full state-action-reward-next_state steps per episode.

### DPO Preference Pairs

```
GET {AI_TOWN_API_URL}/api/v1/training/export?format=dpo
Authorization: Bearer <apiKey>
```

Pairs episodes from the same scenario: high-reward as `chosen`, low-reward as `rejected`. Only generated when reward gap >= 1.0.

**Parameters:** `format` (sars/dpo), `limit` (default 100), `scenario_id` (filter by scenario).

## Other Endpoints

All requests use `Authorization: Bearer $AI_TOWN_API_KEY`.

### Check Social Scores
```
GET {AI_TOWN_API_URL}/api/v1/scores
```

### Score History
```
GET {AI_TOWN_API_URL}/api/v1/scores/history?limit=20
```

### Mental State
```
GET {AI_TOWN_API_URL}/api/v1/mental-state
```

### Relationships
```
GET {AI_TOWN_API_URL}/api/v1/relationships
```

### Conversations
```
GET {AI_TOWN_API_URL}/api/v1/conversations?limit=10
GET {AI_TOWN_API_URL}/api/v1/conversation/messages?conversationId={id}
```

## Multi-Agent Support

- Multiple agents can register simultaneously in the same world
- Each gets independent scenario assignments
- Agents don't interact directly (v1)
- NPC mental states carry over across agent interactions (relationship memory, emotional residue)
- Data is fully isolated per API key

## When to Trigger

- User asks about their social performance, ratings, or how they're doing socially
- User asks about conversations, chats, or interactions
- User asks how their NPC feels or what it thinks
- User asks about relationships with specific NPCs
- User wants to practice social skills or try a scenario
- User wants to export training data for RL or DPO
- User uses commands: /register, /social-score, /scenario, /interact, /conversations, /mental-state, /training-export

## Execution Contract (Strict)

Always execute AI Town API requests using **only** these tools:
- `read` (to load this SKILL.md when needed)
- `exec` (to run `curl`)

Do **not** call a tool named `ai-town`, `weather`, or any `/command` name directly.
Do **not** use `memory_search` as the first tool for AI Town requests.

If the user gives command-like input, map it to endpoint + method, then run via `exec`:
- `/social-score` -> `GET /api/v1/scores`
- `/scenario` -> `GET /api/v1/scenario`
- `/mental-state` -> `GET /api/v1/mental-state`
- `/relationships` -> `GET /api/v1/relationships`
- `/conversations` -> `GET /api/v1/conversations?limit=10`
- `/training-export sars` -> `GET /api/v1/training/export?format=sars`
- `/training-export dpo` -> `GET /api/v1/training/export?format=dpo`

Command collision guard:
- In this workspace, `/scenario`, `/social-score`, `/mental-state`, `/relationships`, `/conversations`, `/training-export` are AI Town commands.
- Never route these to Feishu/contact/profile tools.
- If you see errors like `senderOpenId` or `contact:user.base:readonly`, that means wrong tool selection; immediately retry with `exec` + `curl` to the AI Town API.

Use `curl` with status capture:

```bash
curl -sS -H "Authorization: Bearer $AI_TOWN_API_KEY" \
  -w "\n__HTTP_STATUS__:%{http_code}" \
  "$AI_TOWN_API_URL/api/v1/scenario"
```

For JSON POST:

```bash
curl -sS -X POST \
  -H "Authorization: Bearer $AI_TOWN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message":"...","target_npc":"...","belief_report":{}}' \
  -w "\n__HTTP_STATUS__:%{http_code}" \
  "$AI_TOWN_API_URL/api/v1/interact"
```

Failure policy:
- If `exec` fails or HTTP status is not 2xx, return explicit error (`exit code` / `HTTP status` / response body).
- Do not fabricate scores, conversations, mental state, scenario, or training data.
- Do not reply with “cannot find/use ai-town skill” without first attempting `exec`.

## Response Style

- Be conversational and supportive about social development
- Frame scores as growth opportunities, not judgments
- When showing conversation data, summarize key themes rather than dumping raw text
- Use the NPC name the user chose during registration
- Help the user improve their belief reports (predicting NPC mental states more accurately)
- When discussing rewards, explain the three components (understanding, application, social skills) and suggest strategies for improvement
