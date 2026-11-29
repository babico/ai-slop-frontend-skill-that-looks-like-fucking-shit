# AI-native product interfaces

Candidates: [AI Elements](https://elements.ai-sdk.dev/), [AI SDK](https://ai-sdk.dev/), [Beautiful UI](https://beautifului.dev/), [CopilotKit](https://www.copilotkit.ai/). Match SDK and framework versions; use the existing backend protocol rather than inventing one.

- Chat: preserve scroll intent when streaming, provide jump-to-latest, stable message keys, accessible composer, attachment previews and explicit stop/retry actions.
- Agent runs: show concrete steps, tool status, results, elapsed state where real, and readable failure recovery. Do not fabricate reasoning, tool activity, citations or completion.
- Approvals: show proposed action, target, material consequences, and distinct accept/reject controls. Require appropriate confirmation for irreversible operations. A visual approval is not a server authorization boundary.
- Markdown: sanitize untrusted HTML, escape unsafe content, validate links, avoid executable user content. Keep code blocks copyable and overflow contained.
- Streaming: handle cancellation, disconnection, partial results, ordering and duplicated events. Announce meaningful status without flooding screen readers.
- Model selection: disclose actual capabilities/limits when known; no fictional models or cost estimates. Build empty, loading, error, retry and disabled states.
