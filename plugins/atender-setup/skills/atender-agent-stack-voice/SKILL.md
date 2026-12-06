---
name: atender-agent-stack-voice
description: Set up or audit how an Atender Agent Stack answers calls over the Atender MCP server — the call settings of a stack, a voice per language, the greeting, pace, transfer queues and the fallback when the assistant cannot help, plus the parts of handover and customer verification that behave differently on a call. Use this skill whenever the user asks to build, configure, fix or review an Atender AI assistant that answers the phone; when they say "voice agent", "the AI on our phone line", "it answers in the wrong voice", "callers get cut off", "transfer to a queue", "what do callers hear"; and whenever an Atender MCP connection is present and the work is about a spoken conversation. The phone number, call queues and the key menu are the atender-ivr skill; text channels are atender-agent-stack-text.
---

# Atender Agent Stacks: voice

## When to use

Use this when the customer wants an Atender AI assistant to answer calls, or
wants to change, review or diagnose one. It owns a stack's call settings, its voices,
what the caller hears first, how fast it speaks, where it transfers, and what it
does when it cannot help. It also owns the parts of handover and verification
that behave differently on a call.

Phone numbers, call queues and the key menu belong to `atender-ivr`. Everything a
text channel does belongs to `atender-agent-stack-text`.

## Before you start

Read `../_shared/atender-setup-basics.md` first — connection, precedence, the
order of areas, the preflight, pacing, the report format and the groundwork
areas. Then call `describe_configuration_model`. The live tool schemas win for
field names and shapes; this skill wins over `describe_configuration_model` for
the order of work and for how to test. Read its `voice` area too.

Teams and call queues come before the stack can transfer anywhere.

## Needs from the customer (or from `atender-profile.md`)

- Which languages the line answers in. Not the voice ids — the server picks those (VO-03); ask only whether the voice it picked is the one they want.
- Whether a caller who reaches a person must say yes before the transfer.
- The first sentence a caller hears, for each language.
- Pace: fast, normal or patient.
- What happens when the assistant cannot help: a queue, voicemail or hang up.
- Whether callers must reach anything that needs a verified customer.

## Checklist

- **VO-01** AI voice feature = on. Without it no stack answers a call, a general stack or a voice-only one, and a create with `type: "voice"` answers 403. Only Atender can turn it on. Stop and tell the customer.
- **VO-02** One Agent Stack answers the text channels and calls. When the customer has a text stack, put the call settings on that stack (`type: "text"`, a general stack) instead of making a second stack. To keep a specialist off calls or off text, set `channels` on its member with `update_agent_stacks_members`: `all` (the default), `text` or `voice`; the catch-all stays `all`. An existing voice-only stack (`type: "voice"`) still works; `update_agent_stacks` with `type: "text"` makes it a general stack.
- **VO-03** **Create the voice stack without `voiceLanguageVoices`.** The server fills the map with valid ids from its own catalogue. Read the map back with `get_agent_stacks` and change an entry only if the customer wants a different voice. A new id comes only from `list_agent_stack_voices`; never type, guess or copy an id from a docs page — a wrong id fails with the caller on the line. The map is tried as the exact code, then the primary subtag, then any key of the same language, then English. Never copy `ttsVoice` or `voiceLanguages` from `list_voice_settings`: those are Amazon Polly names, for the phone menu's own nodes only.
- **VO-04** `voiceWelcomeGreetings` = one sentence for each key in VO-03: the company name, then what the line is for. Leave `voiceGreetingPrimaryLanguage` out. Nothing reads it.
- **VO-05** `voicePace` = the customer's answer: `snappy`, `balanced` (the default) or `patient`.
- **VO-06** Transfer target, first that resolves: `voiceFallbackQueueId` (one fixed queue; valid only with `voiceFallbackAction: "queue"`, and the queue must belong to the `handoverTeamId` team), `voiceHandoverAiTeam: true` (the AI picks among teams whose queues carry a `description`), or the queues of `handoverTeamId`. Every candidate queue needs a `description`. Only a `queue` stack puts a caller through to a person; a `voicemail` stack takes a message and a `hangup` stack ends the call, whatever team it holds. With none resolvable the stack has no transfer, and the business rules must say so.
- **VO-07** `voiceFallbackAction` = `queue` (with `voiceFallbackQueueId`) or `voicemail`, on purpose, not the default `hangup`. A failed transfer hangs up and does not re-enter the queue that failed. A queue holds a caller with no ceiling, so set `callbackEnabled` on that queue with a low trigger position and put an `is-open` node before every send-to-queue in the flow (IV-01).
- **VO-08** Call rules go in the stack's call instructions, `personality.channelPreferences.voice.instructions`, which no text turn reads; a call rule for one specialist goes in its `voiceSystemPrompt`, which replaces its `systemPrompt` on a call: one thing at a time, at most two short sentences; answer a question that comes with a yes; for an identifier, list what the caller has and let them choose by number; before ending, ask once if there is anything else; never say a filler such as "one moment". To ask before a transfer, set `handoverAskConfirmation: true` on a `queue` stack: the stack asks the caller and waits for a yes.
- **VO-09** Codes on a call follow `voiceCallerVerificationEnabled`. When it is false: never mention a code. When it is true: say a text is on its way only after the tool answered, then wait for the caller.
- **VO-10** Bind the stack to the number: IV-06 in the `atender-ivr` skill.

Language-code forms per field: `references/voice-fields.md`.

<!-- site:skip -->
## What does not apply on a call today

On a call `handoverTeamId`, `voiceHandoverAiTeam`,
`voiceFallbackQueueId` and `voiceFallbackAction` shape the handover, and
`handoverAskConfirmation` and `handoverInstructions` are read on a call too.
These are inert on a call: `handoverWhenUnsure`, `handoverCheckOpeningHours`,
`handoverOfferEmailFollowup`, `handoverOfferCloseAndReturn`,
`handoverSilentOnEmail`, and the handover requirements
(`add_agent_stack_prerequisite`). A switch of those turned on for a voice-only stack is
stored and answers `meta.warnings`.

Check the live schema on `create_agent_stacks` and `update_agent_stacks` before
you tell a customer any of them is inert — if the schema now reads them on voice,
follow the schema and say so. Do not store a setting that has no effect on the
channel.

## Rules

- The stack voice map has no fallback. An empty map — from a PATCH `null`, a type flip or a clone — makes every call hear "this number is unavailable".
- Never promise a mechanism you have not proved on a call. What the assistant says is not evidence that anything ran.
- A voice, stack or number change is read by the first call more than 30 seconds later.
- Never `create_conversations_inbound` to test a call. It is an email path.
- A test call is a real call that costs money. Get a yes before each one, and do not score the first call.

## Verify

- `get_agent_stacks`: compare `voiceLanguageVoices`, `voiceWelcomeGreetings`, `voicePace`, `voiceFallbackAction` and the transfer target field by field, and say which voice each language got.
- On each call check: the greeting (language, voice, not clipped); at most two sentences per turn; no talking over the caller; the question that comes with a yes is answered; nothing about the account before verification; a transfer reaches the queue named; the fallback path.
- The transcript is what the caller heard. Compare Norwegian calls with Norwegian calls. Speech recognition treats the language as a bias, not a lock, so one wrong-language answer is not a setting fault.
- A call writes no verification event. Report a call as not proved by event; read the event feed for the call as the record instead.

## What must be done in the app

Turning the AI voice feature on (Atender only, VO-01). Requesting a phone number,
which costs money. Deciding about call recording, which is the customer's legal
call. Tell the customer which are waiting on them.
