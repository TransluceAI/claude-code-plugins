# The behaviors documentation

The pages of https://docs.transluce.ai/behaviors, copied with this skill: `provenance.json`,
beside its `SKILL.md`, says from which version. Each is listed with what it covers,
in the order of the site's navigation.

## Get started

- [What is the behaviors library?](index.mdx): Primitives for evaluating AI model behavior.

## Other pages

- [Choosing models](guides/choosing-models.mdx): Find the exact model IDs a provider offers your account, pick the adapter for its endpoint, and check a model before a sweep.
- [Conversation records and checkpoints](guides/conversation-records.mdx): What a rollout records, how conversations are stored as fxtr entities and flattened into transcripts, and how to checkpoint a session.
- [Dialects and adaptation](guides/dialects-and-adaptation.mdx): How a request reaches each provider: the dialects the adapters speak, what an adapter changes to send a request and how to refuse it, structured output, responses that are not answers, and the codecs behind the adapters.
- [Judging your own types](guides/judging-your-own-types.mdx): Judge a record of your own type as it is, without converting it to an AgentRun or a Transcript, and write a line citation format that lets the judge cite its lines.
- [Calling language models](guides/language-models.mdx): Use the behaviors library to hold conversations and judge outputs in fxtr steps.
- [Policies and tools](guides/policies-and-tools.mdx): Decide what the model sees each turn: scripted users, users simulated by a base model and steered by a pilot, tool policies, their combinations, and custom conversation flows.
- [Rollout outcomes and retries](guides/rollout-outcomes.mdx): How a rollout ends, how model call failures are retried, recorded, or raised, and how to watch a rollout as it runs.
- [Running code in containers](guides/sandboxes.mdx): Start containers on your own Docker daemon, on Modal, or on AWS, run code in them, and control what they can reach and how long they live.
- [API overview](reference/api.mdx): The layers of behaviors, where each is imported from, the provider adapters and model providers, and the request, response, and sampling types.
