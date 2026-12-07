# Wilson — LLM and Tool Calling

Wilson is provider-agnostic. The agent speaks the OpenAI-compatible Chat Completions
protocol, so the model can be swapped without rewriting the voice, tool or UI layers.

Today the prototype uses **GLM/DeepSeek** through an OpenAI-compatible endpoint.
**Grok is a planned provider**, not a shipped one.

---

## 1. Request path

```text
User turn
  → context builder (home state, memory, tools, history)
  → POST /v1/chat/completions (OpenAI-compatible)
  → assistant text and/or tool_calls
  → tool policy (allow / ask / deny)
  → tool executor
  → role=tool result
  → next round (max 5 in chat)
  → final answer built from the actual result
```

- **Base URL** and **model** are configuration, not code.
- **API keys** are stored on-device (Keystore-backed) and never committed.
- **Tool schemas** are JSON Schema, generated from one registry.
- **Streaming** is supported for the text path.

---

## 2. Tool surface

| Group | Tools | Notes |
|---|---|---|
| Home | device control, thermostat, scenes | Capability-aware; hidden devices excluded |
| Time | timers, reminders | Exact alarms; duplicate rejection |
| Lists | shopping list | Local, de-duplicated |
| Memory | store/forget facts | Owner approval; injection hygiene |
| Web | search, read page, feeds | Budgeted; source-aware |
| Reports | report parts, submit report | Board-only |
| Apps | open app and search | Direct command only; gated |
| Recipes | library, cook, adapt | Cooking mode |

**23 schemas total; 19 exposed in chat.** The rest are background/report tools.

Each tool has:

- a validated argument schema;
- a risk tier / policy decision;
- an executor with a real result;
- an audit record (status, time, arguments, outcome).

---

## 3. Loop budget

| Profile | Rounds | Behaviour |
|---|---|---|
| Chat | 5 | Soft target 2, wind-down near the limit |
| Voice | 5 | Shorter time budget; speakable answer |
| Cooking | 4 | Short prompts; hands-free |
| Background task | 5 | Report parts; resumable |

The budget is a circuit breaker, not a suggestion to the model. A stalled or looping
turn is stopped and reported honestly.

---

## 4. Provider capability map

Not every provider supports every feature. Wilson should not send a field or tool a
provider cannot handle.

| Capability | GLM/DeepSeek today | Grok (planned) |
|---|---|---|
| Chat completions | Yes | Yes, OpenAI-compatible |
| Streaming | Yes | Yes |
| Native tool calling | Yes | Yes; verify schema/`tool_choice` |
| Server-side search | Provider-specific | To verify |
| Realtime voice | No | Grok Voice API, separate path |
| Reasoning field | Provider-specific | To verify |

The capability map is the guard against “it works with one provider, so it must work
with all”.

---

## 5. Prompt assembly

The prompt is built from explicit sections, not one giant string:

- persona and product rules;
- current home state (only exposed devices);
- available tools and their schemas;
- memory facts approved by the owner;
- relevant history and task context;
- safety rules (confirmations, untrusted text, honesty).

Prompts are versioned artifacts in the private repository. Changes are reviewed and
tested like code.

---

## 6. Error handling

| Failure | Behaviour |
|---|---|
| 401 | Key rejected; no retry |
| 403 | Model/region unavailable; explain |
| 429 | Backoff; limited retries |
| 5xx | One retry, then honest error |
| Timeout | Honest error; no fake answer |
| Tool failure | Return `is_error` to the model; final answer must say it failed |
| Empty/stalled loop | Stop and report; no invented result |

The UI has a real “could not compose a final answer” state, shown in
[honest-failure.png](../assets/screenshots/honest-failure.png).

---

## 7. Grok integration plan

| Step | What | Evidence |
|---|---|---|
| 1 | Add xAI as a provider: `https://api.x.ai/v1`, model preset | Settings screenshot, config |
| 2 | Chat + streaming + tool-calling smoke tests | Test output, demo |
| 3 | Capability map: search/reasoning/voice | Public notes |
| 4 | Optional Grok Voice mode with Vosk fallback | Demo, latency metrics |
| 5 | 100-case RU/EN eval | Public harness + report |

Grok API facts to verify before claiming support:

- OpenAI-compatible `/v1/chat/completions`;
- model IDs such as `grok-4.7`, `grok-4.6`, `grok-4.5`;
- native tool calling and structured outputs;
- region/account eligibility;
- pricing and quota under the chosen plan.

See [GROK_FIT.md](GROK_FIT.md) for sources and unknowns.

---

## 8. Evaluation

The planned eval is deliberately small and reproducible:

- **100 commands**: 50 Russian, 50 English;
- **expected tool + arguments** per case;
- **safety labels** for dangerous actions;
- **metrics**: exact tool match, argument accuracy, refusal correctness,
  latency p50/p95, cost per command, failure modes;
- **providers**: Grok, GLM, DeepSeek;
- **raw results** published with the report.

The point is not a leaderboard. The point is an honest answer to: *can this model
run a home agent without lying or breaking things?*

---

## 9. Current limits

- No CI for the eval yet; the test suite is local.
- Web search and reasoning fields are provider-specific.
- The private core cannot be cloned; the public evidence is the sample/eval.
- Grok is not integrated today.
