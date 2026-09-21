# AI and Privacy

GlucoPilot's AI features — the **[[Companion]]**, cross-domain Overview,
pattern/insight narratives, **lab-report reading**, and the **Visit Report** —
run through a provider you choose on **Settings → AI**:

## Cloud (no GPU needed)

The simplest path — paste an API key and you're done.

- **Anthropic (Claude)** — key from console.anthropic.com.
- **OpenAI** — key from platform.openai.com. Use a vision model (e.g. `gpt-4o`
  or `gpt-4o-mini`) so lab-report reading works.

With a cloud provider, your computed summaries and any uploaded lab images are
sent to that provider under their terms. This is the right choice for most
people who don't have a local GPU.

## Local (fully private)

Run an OpenAI-compatible server (vLLM, Ollama, LM Studio, llama.cpp) on your own
machine. **No health data leaves your server.** Two roles:

| Role | Used for | Requirement |
|---|---|---|
| Default model | everything — lab extraction, the Companion, narratives, the Visit Report | must be **vision-capable** |
| Deep model (optional) | the Companion's Fast/Deep toggle (which only appears once configured) | text; larger, slower |

The deep model is loaded **on demand and unloaded when idle** (e.g. via
Ollama's keep-alive), so a big model doesn't hold GPU memory the rest of the
time. Full setup — including reaching a host model from the container and
graceful loading — is in
[`docs/LOCAL_MODELS.md`](https://github.com/Paco5687/GlucoPilot/blob/main/docs/LOCAL_MODELS.md).

## Advanced: a shared GPU router (TensorBreeze)

If you run a [TensorBreeze](https://github.com/Paco5687/GlucoPilot/blob/main/docs/BREEZE_CONNECTOR.md)
router on your network, the `breeze` provider routes a small allowlist of short
text calls to it over a Unix socket — with deterministic context budgeting, no
retry-and-fallback after dispatch, and never a silent cloud fallback. Vision
work always stays on the local model. This is for self-hosters who centralize
GPU scheduling; most people want the plain local or cloud options above.

## What data goes where

- **Lab-report images** are stored on your server. They're sent to the AI
  provider **only for extraction** — with a local vision model, they never leave.
- **Narratives** (patterns, insights, report) send *computed summaries* (numbers),
  not raw records.
- **Nothing is sent anywhere unless you've selected a provider and triggered a
  feature.** With no key configured, the app still works — those AI features just
  stay idle.

## Tip

A single good local vision model covers everything — day-to-day chat, lab
extraction, and the Visit Report. Add a second, larger model only if you want
the Companion's Deep mode for occasional focused reasoning.
