# AI-native interfaces: local implementation patterns

Prefer the project's existing streaming protocol, message model and UI components. AI Elements or Beautiful UI are optional compatible candidates, not required dependencies. Do not expose hidden reasoning or invent activity. Show actual public status, tool events and results.

## Conversation

Compose workspace navigation, scrollable transcript, message groups, optional artifact panel and persistent composer. Preserve user scroll intent: auto-follow while near bottom; when user scrolls upward, keep position and show jump-to-latest. Stable message/part IDs prevent flicker and duplicated content. Render partial Markdown safely; escape untrusted HTML, validate URLs, sandbox untrusted previews. Code blocks need horizontal overflow and copy affordance. Attachments show name, size/status and remove controls; validate on server.

## Streaming state machine

idle → submitting → streaming → completed
with canceled, failed and reconnecting branches. Distinguish sending from generating. Stop cancels actual request where supported. Retry avoids silently duplicating a message or action. Ignore stale events using request IDs, sequence or protocol semantics. Preserve partial output and explain failures. Handle reconnect, cancellation, malformed events, out-of-order and duplicate messages. Avoid rerendering the full transcript per token. Announce meaningful status rather than each fragment.

## Agent work

Show step label, pending/running/completed/failed/canceled state, real tool output and error recovery. Group repetitive events; expand details on demand. Do not label hypothetical or planned operations as completed. Link citations only when real supplied citations exist; distinguish tool output from model text. Provide persistent results, artifacts and accessible progress. Avoid animated mystery indicators that obscure the work.

## Approval

Present proposed action, concrete target, material consequences, parameters and approve/deny choices. Bind approval to the exact request/version; prevent duplicate dispatch. Display actual result after completion. Authorization belongs to backend; UI confirmation alone is not authorization. Make cancellation and failures clear; don't claim successful approval until confirmed.

## Composer and model settings

Keyboard shortcuts should be discoverable and not conflict with IME; handle composing state, multiline input, attachments, disabled/pending and retry. Keep focus sensible after send. Model selector reflects actual supported models and capabilities; no invented prices or limits. Offer clear error and unavailable states. Do not require a complex agent framework for a simple chat.

## Layout acceptance

Mobile composer remains accessible with virtual keyboard; transcript does not jump unexpectedly. Long code and attachments stay contained. Tool rows and approval actions are reachable by keyboard. Empty conversation provides purposeful examples grounded in product capabilities. Reduced motion and screen-reader behavior remain usable during streaming.
