---
status: draft
published: false
claim_review: passed
privacy_review: passed
category: Agent systems
topics:
  - architecture
  - orchestration
  - tools-and-context
  - memory
  - reliability
  - security-and-privacy
  - cost
---
<!-- playbook-capture:fingerprint=27852af2f299e7f4f284984f014e14805b889bc8506f924a3499e9bbf0a9dec6 -->
# Context engineering for real-time voice agents

## Sources

- [Effective context engineering for AI agents (Anthropic)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Context Engineering for Agents (LangChain)](https://blog.langchain.com/context-engineering-for-agents/)
- [Developer notes on the Realtime API (OpenAI)](https://developers.openai.com/blog/realtime-api)
- [Delegation and tools in GPT-Live (OpenAI)](https://developers.openai.com/api/docs/guides/live-delegation)
- [Realtime Prompting Guide (OpenAI Cookbook)](https://developers.openai.com/cookbook/examples/realtime_prompting_guide)
- [Context Summarization with Realtime API (OpenAI Cookbook)](https://developers.openai.com/cookbook/examples/context_summarization_with_realtime_api)
- [Voice latency and cost optimization (OpenAI)](https://developers.openai.com/api/docs/guides/voice-latency-cost?voice-api=realtime)
- [Voice AI and Voice Agents: An Illustrated Primer (Daily)](https://voiceaiandvoiceagents.com/)
- [Pipecat Context Summarization](https://docs.pipecat.ai/fundamentals/context-summarization)
- [LiveKit Agents: Chat Context](https://docs.livekit.io/agents/build/chat-context/)
- [Using a Transformer to Improve End-of-Turn Detection (LiveKit)](https://blog.livekit.io/using-a-transformer-to-improve-end-of-turn-detection/)
- [Asynchronous function calling with Gemini Live API (Google)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api/asynchronous-function-calling)
- [Client-to-server events (ElevenLabs)](https://elevenlabs.io/docs/eleven-agents/customization/events/client-to-server-events)
- [Voice Agent Message Flow (Deepgram)](https://developers.deepgram.com/docs/voice-agent-message-flow)
- [The lethal trifecta (Simon Willison)](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [CaMeL: Defeating Prompt Injections by Design (Google DeepMind)](https://arxiv.org/abs/2503.18813)
- [Spotlighting: Defending Against Indirect Prompt Injection Attacks (Microsoft)](https://arxiv.org/abs/2403.14720)
- [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837)
- [Designing AI agents to resist prompt injection (OpenAI)](https://openai.com/index/designing-agents-to-resist-prompt-injection/)

## At a glance

Real-time voice supervision breaks down when teams treat speech transcripts as system memory. Consequently, a voice frontend sitting over long-running backend agents needs strict rules on facts, speaking turns, and tool boundaries.

| Design question | Recommended rule | Primary reference |
| --- | --- | --- |
| Where does ground truth live? | Store facts in the backend session store, and push compact state updates into voice. | [Delegation and tools in GPT-Live](https://developers.openai.com/api/docs/guides/live-delegation) |
| How should connect-time context load? | Keep instructions static for KV cache reuse, and send one silent neutral brief. | [Manus context engineering](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) |
| How should voice fetch deep detail? | Expose narrow read-only drill-down tools instead of preloading full logs or transcripts. | [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) |
| Who owns speaking turns and interruptions? | Track floor state on the server, and separate silent context sync from speech triggers. | [Gemini Live async tools](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api/asynchronous-function-calling) |
| How do you compact 15 to 30 minute calls? | Truncate in chunks with retention ratio rules rather than deleting one item per turn. | [OpenAI voice latency and cost](https://developers.openai.com/api/docs/guides/voice-latency-cost?voice-api=realtime) |
| How do you prevent indirect prompt injection? | Isolate untrusted data with tags, disable tools on announcements, and gate writes. | [DeepMind CaMeL](https://arxiv.org/abs/2503.18813) |

## Decision guide

### 1. System of record and connect-time hydration

In a two-tier voice architecture, the backend session store must remain the single source of truth rather than the live audio transcript. Accordingly, OpenAI's [Delegation and tools in GPT-Live](https://developers.openai.com/api/docs/guides/live-delegation) guide recommends hydrating initial voice context from application state. It also advises grouping rapid changes and keeping heavy execution outputs on the server.

When the call connects, keep system instructions and tool schemas static. Mutating prompt prefixes or tools mid-session breaks exact-prefix KV prompt caching and raises response latency. That finding appears across [Manus context engineering](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus), [ElevenLabs client-to-server events](https://elevenlabs.io/docs/eleven-agents/customization/events/client-to-server-events), and [OpenAI voice latency and cost](https://developers.openai.com/api/docs/guides/voice-latency-cost?voice-api=realtime). Therefore, inject live session state as a silent conversation item right after the channel attaches.

Furthermore, do not inject prior backend outputs as assistant-role messages containing markdown tables or code blocks. In [Context Summarization with Realtime API](https://developers.openai.com/cookbook/examples/context_summarization_with_realtime_api), OpenAI notes a specific failure mode. Placing written summaries in the assistant role can cause Realtime speech models to switch into text mode and imitate verbose chat formatting. Instead, format the connect-time brief as neutral field data with bounded budgets.

Own experience: truncating a long backend reply purely from the start often cuts off the closing question. Thus, keeping both an opening summary and the tail lines inside the brief preserves pending options for voice review. Basically, the voice model needs the current state and open decision without inheriting text-chat verbosity.

### 2. Tiered deep context on demand

Loading every recent turn, branch detail, and tool log into the initial prompt causes context bloat and slows down audio turns. According to [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), engineers should supply the smallest high-signal token set for each step. Similarly, [Context Engineering for Agents](https://blog.langchain.com/context-engineering-for-agents/) splits this lifecycle into write, select, compress, and isolate steps.

For a voice supervisor, apply a tiered read model:

- Keep the connect-time brief compact with session status, pending decision count, and bounded recent activity.
- Expose narrow read-only tools for recent turns, workspace metadata, and pending approvals when the operator asks follow-up questions.
- Strip internal chain-of-thought reasoning and verbose tool payloads before any text travels to a cloud speech model.

Own experience: separating deep reads into on-demand tools keeps the initial prompt fast while still supporting specific questions. Additionally, verify exact attribute names on backend store objects, because a silent singular or plural mismatch can leave the voice model blind to pending approvals.

### 3. Asynchronous progress, floor control, and turn-taking

Latency and talk-over collisions decide whether a voice interface feels usable. Daily's [Voice AI and Voice Agents: An Illustrated Primer](https://voiceaiandvoiceagents.com/) places natural human turn gaps at 200 to 300 milliseconds. Consequently, production voice pipelines typically target 500 to 800 milliseconds of median voice-to-voice latency.

However, real-time speech APIs differ sharply on how server announcements share the audio floor. In [Developer notes on the Realtime API](https://developers.openai.com/blog/realtime-api), OpenAI documents that only one active response can run at a time. An unguarded server push during active generation raises a collision error rather than queueing. Conversely, Google's [Asynchronous function calling with Gemini Live API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api/asynchronous-function-calling) defines explicit `SILENT`, `WHEN_IDLE`, and `INTERRUPT` response modes. In the same vein, [Deepgram Voice Agent Message Flow](https://developers.deepgram.com/docs/voice-agent-message-flow) and [LiveKit Agents](https://docs.livekit.io/agents/build/chat-context/) track user speech, response generation, playout, and barge-in separately.

To match that control on any WebRTC or WebSocket voice stack, follow three rules:

- Attach the backend session observer at connect time so already-running tasks and open questions appear immediately.
- Maintain a server floor state machine tracking user speech, active generation, and audio playout, plus a short post-speech grace pause.
- Separate silent context writes (`conversation.item.create` or equivalent) from speech triggers, coalesce noisy updates, and withdraw stale prompts resolved in chat.

Additionally, tune prompting for spoken cadence rather than written prose. OpenAI's [Realtime Prompting Guide](https://developers.openai.com/cookbook/examples/realtime_prompting_guide) advises short bulleted sections, a rule to answer only clear audio, and restraint on redundant tool preambles. If speakers pause mid-thought, trial semantic or transformer turn detection from [LiveKit end-of-turn detection](https://blog.livekit.io/using-a-transformer-to-improve-end-of-turn-detection/) after measuring baseline latency. Put simply, the server should own when backend news deserves speech rather than letting every callback interrupt the speaker.

### 4. Long-session memory and compaction

Audio sessions consume context tokens rapidly. OpenAI's [Voice latency and cost optimization](https://developers.openai.com/api/docs/guides/voice-latency-cost?voice-api=realtime) guide estimates roughly 10 input audio tokens per second (600 per minute) and 20 output audio tokens per second (1,200 per minute). Although the service drops older audio payloads after transcription, a 15-minute call still builds large token pressure quickly.

Consequently, never prune history by deleting the single oldest item on every turn. As [Manus context engineering](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) and OpenAI's latency guide show, front-deletion shifts token positions and breaks prefix caching every turn.

Instead, select one of two cache-friendly compaction methods:

- **Chunked ratio truncation:** Enable batch eviction such as OpenAI's `retention_ratio` setting (for instance, `0.8` post-instructions) so prefixes remain cached between drops.
- **Threshold-based rolling summaries:** Compact older turns only when token or message watermarks trip, as in [Pipecat Context Summarization](https://docs.pipecat.ai/fundamentals/context-summarization), which defaults to 8,000 estimated tokens or 20 unsummarized messages. Preserve open decisions per [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) and matched tool pairs per [LiveKit Agents: Chat Context](https://docs.livekit.io/agents/build/chat-context/).

In essence, batch eviction keeps long calls fast while the backend session store retains the full history.

### 5. Security and prompt-injection boundaries

Connecting a voice agent to backend repository state and dispatch tools introduces serious prompt-injection risk. Simon Willison's [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) highlights why combining private data, untrusted text, and external write tools creates attack exposure. Backend agents read pull requests, logs, and third-party files, so summaries sent to voice can carry hidden instructions.

Prompt instructions alone remain probabilistic and cannot guard write actions by themselves. OpenAI's [Designing AI agents to resist prompt injection](https://openai.com/index/designing-agents-to-resist-prompt-injection/) and [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/abs/2506.08837) emphasize structural containment instead. Therefore, enforce three concrete boundaries:

- **Tag untrusted data:** Wrap backend summaries and read-tool outputs in delimiter tags, strip look-alike closing tags, and redact high-entropy secrets. Microsoft's [Spotlighting](https://arxiv.org/abs/2403.14720) paper reports lowering indirect injection success rates from over 50 percent to under 2 percent in its evaluations.
- **Isolate control flow on announcements:** Following Google DeepMind's [CaMeL: Defeating Prompt Injections by Design](https://arxiv.org/abs/2503.18813), pass `tool_choice: "none"` on every server-initiated announcement so untrusted data never gains tool execution power.
- **Fail closed on automated dispatch:** Downgrade any write tool call in a response chain tainted by an announcement or read-context tool to visual confirmation. Furthermore, fail closed into confirmation whenever provider event identifiers needed to verify provenance are absent.

At its core, a voice agent may explain untrusted backend state, yet it must never gain authority to dispatch instructions from what it reads.

## Checklist

- [ ] Confirm the backend store owns ground truth and connect-time briefs exclude raw reasoning and verbose code blocks.
- [ ] Keep `session.update` instructions and tool lists static after connect unless the user toggles dispatch mode.
- [ ] Truncate long backend summaries using head-and-tail preservation so closing questions survive (`Own experience:`).
- [ ] Start the backend session observer on connect and treat active-response collisions as a re-queue signal.
- [ ] Separate silent context writes from speech requests, enforcing `tool_choice: "none"` on all proactive announcements.
- [ ] Configure chunked truncation (`retention_ratio`) or watermarked summarization that protects active tool pairs.
- [ ] Strip delimiter spoofs, redact secrets, and taint-gate write tools whenever untrusted context was read in the same chain.
- [ ] Run canary prompt-injection tests placing synthetic tokens in backend text to confirm zero leaks and zero unauthorized dispatches.

## Rules of thumb

- Never mutate system instructions on routine progress ticks because cache invalidation slows every remaining turn.
- Treat silent item insertion as state sync and response creation as a scarce floor lock.
- Own the audio floor on your server instead of assuming cloud voice APIs queue overlapping responses.
- Keep connect-time context small and expose narrow read tools rather than flooding the prompt window.
- Never permit write tools inside proactive turns generated from repository, ticket, or log content.
- Keep visual confirmation mandatory whenever a read of untrusted backend data precedes a dispatch tool call.

## Claim review

- [x] Every figure traces to a cited source or is labelled Own experience.
- [x] Every factual claim stays within the cited evidence.
- [x] Evidence limits and qualifiers remain explicit.

## Privacy review

- [x] No employer material.
- [x] No customer material.
- [x] No private-repository material.
- [x] No trace material.
- [x] No transcript material.

<!-- unslop-writing:passed -->
