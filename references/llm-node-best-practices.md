# LLM Node Best Practices

n8n's LLM nodes (OpenAI, Anthropic, Ollama, etc.) are powerful but easy to misuse inside a workflow. These are the patterns that hold up in production.

## Rule 1: Always constrain the output

LLMs are non-deterministic. Workflows are deterministic systems. The mismatch is the source of most bugs.

**Bad:**

```
Node: OpenAI
Prompt: "Categorize this lead as hot, warm, or cold."
```

The next node tries to branch on the LLM's output and breaks when it returns "Hot." instead of "hot" or "I'd say this lead is warm based on..."

**Good:**

```
Node: OpenAI
Prompt: |
  Categorize this lead. Return ONLY one of these exact strings, no other text:
  hot
  warm
  cold
  
  Lead data: {{ $json.lead }}

Output Parser: Custom
Validation: Reject if output is not in ["hot", "warm", "cold"]
```

Use structured output (JSON schema) wherever the LLM node supports it. Both OpenAI and Anthropic nodes in n8n support a "Response Format" or "Structured Output" parameter — use it.

## Rule 2: Wrap LLM nodes in error handlers

LLM nodes can fail for boring reasons (rate limit, timeout, malformed response) and exciting reasons (model returned nothing useful). Both should not crash your workflow.

Use Pattern 2 (Continue On Fail) + an explicit IF check:

```
[LLM Node — Continue On Fail] → [IF: response is valid?]
                                       │            │
                                       yes          no
                                       │            │
                                       ▼            ▼
                                 [Use result]   [Log + skip]
```

## Rule 3: Cache when the input is stable

If you're calling an LLM on the same input multiple times, cache it. Either:

- Use a "Get / Set value" pattern with a key-value store (Redis, n8n's static data, a Google Sheet) keyed by a hash of the input
- For very hot paths, switch from the OpenAI / Anthropic node to a custom HTTP node that calls the provider's prompt-caching endpoint (Anthropic supports prompt caching natively)

## Rule 4: Pin the model

n8n nodes default to "gpt-4o" or "claude-sonnet-4" which may change. Always set the model explicitly in the node parameters. Re-evaluate quarterly.

When you change the model, run the workflow on a known input and check the output is still in spec.

## Rule 5: Token-aware prompts

LLM nodes silently truncate very long inputs. If you're piping in big documents:

- Use a "Split In Batches" node before the LLM, send chunks of ~3K tokens each
- For batch summarization, send chunks → summarize each → combine summaries → summarize the combined output (map-reduce)

Approximate 1 token = 4 characters for English. A 10,000-word doc is ~13,000 tokens. Most models accept that in one call, but the response quality degrades on very long contexts.

## Rule 6: Tools and agents inside n8n

n8n has an "AI Agent" node that lets the LLM call other n8n workflows as "tools." Useful for:

- "Look up this lead in our CRM" as a tool
- "Send a Slack message" as a tool
- "Get the current weather" as a tool

Caveats:

- Agents can loop. Set a hard step limit (e.g., 5).
- Each tool call is a separate LLM round-trip. Costs add up.
- Don't give an agent destructive tools without an approval gate (e.g., "Delete record from CRM" → require a confirmation node before execution)

## Rule 7: Prompts in the workflow, not in the node

If your prompt is more than 3 lines, don't put it in the node's parameter field. Use one of:

- A Set node that builds the prompt, fed into the LLM node
- A markdown file in your project + a "Read Binary File" node that loads it

Reason: prompt-in-node makes the workflow JSON unreadable. Prompt as a separate concern is easier to version, edit, and review.

## A working pattern for "LLM-powered enrichment"

This is the pattern most marketing automation workflows use:

```
[Trigger] → [Lookup existing data] → [Build prompt from inputs] →
[LLM Node (structured output)] → [Validate output] → [Write to destination]
```

Each node has one responsibility. The LLM is bounded by the structured output. The validate step catches bad responses. The lookup avoids re-enriching things you already have.

## Anti-patterns

| Anti-pattern | Why it's bad | Fix |
|---|---|---|
| LLM emits free-form text → next node parses with regex | Brittle. Will break on prompt drift. | Use structured output. |
| Two LLM nodes in series with no validation | Hallucinations compound. | Validate after each. |
| Long prompts inlined in node config | Unreadable workflow. | Externalize to Set node or file. |
| LLM node deciding whether to call a destructive API | One hallucination = real damage. | Add a manual approval node before destructive actions. |
| No retry on rate-limit errors | Wasted work. | Pattern 3 (retry sub-workflow). |
| Calling the LLM for every item in a 1,000-row batch | Slow, expensive. | Batch where possible. Some operations can be done in one call with the array as input. |
