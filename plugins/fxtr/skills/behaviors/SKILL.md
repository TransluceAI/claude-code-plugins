---
name: behaviors
description: Call language models from fxtr experiments with the behaviors Python library, covering one-shot requests and judge steps, multi-turn chat rollouts, scripted, model-simulated, or custom users and tool policies, retries and failures, streaming, checkpoints, and storing conversations, and running code in containers on Docker, Modal, or AWS. Use whenever a fxtr experiment calls a model, holds a conversation, or needs a container or sandbox to run code in, or when extending behaviors' model adapters or policies. Use it when upgrading behaviors or troubleshooting breaking changes.
---

# behaviors

behaviors is a Python library for calling language models from fxtr experiments: provider
adapters, conversation sessions, context policies that play users and tools, retries and failure
recording, and conversation records stored as fxtr entities. It also starts containers to run
code in, on the user's Docker daemon, on Modal, or on AWS. Use these pieces when they fit the
experiment, rather than building another chat loop, transcript format, or container wrapper.

The pages below are its documentation. Read the ones a task needs before writing code.

## Where to read

| Task                                                                                                                                                                                     | Read                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Add behaviors to a project; hold a conversation, judge outputs, and summarize verdicts in fxtr steps; test without credentials                                                           | [Calling language models](references/guides/language-models.mdx)                        |
| Upgrade dependencies or troubleshoot a breaking change                                                                                                                                   | [Upgrading fxtr and behaviors](../fxtr/upgrading.md)                                    |
| Pick a provider, an adapter, and an exact model ID                                                                                                                                       | [Choosing models](references/guides/choosing-models.mdx)                                |
| Script users or simulate them with models (a base model, steered by a pilot), offer tools, or write a custom conversation flow                                                           | [Policies and tools](references/guides/policies-and-tools.mdx)                          |
| What each provider's dialect carries, adaptation losses and refusing them, structured output (`response_format`, strict tools, tool output schemas), refusals and other stops, codecs    | [Dialects and adaptation](references/guides/dialects-and-adaptation.mdx)                |
| Rollout statuses and `max_turns`, failures, retries, streaming                                                                                                                           | [Rollout outcomes and retries](references/guides/rollout-outcomes.mdx)                  |
| Messages and content, stored records, transcripts, conversations in the viewer, checkpoints                                                                                              | [Conversation records and checkpoints](references/guides/conversation-records.mdx)      |
| Judges, agentic judges, and everything related to judging                                                                                                                                | [Judging](references/guides/judging.mdx)                                                |
| Convert records for Docent                                                                                                                                                               | [Converting to Docent](references/guides/conversation-records.mdx#converting-to-docent) |
| Start containers (one, or several that talk to each other) on the user's Docker daemon, on Modal, or on AWS (EC2), run code in them and move files, allow internet access, set lifetimes | [Running code in containers](references/guides/sandboxes.mdx)                           |
| Choose a layer; imports, adapters (including Gemini and OpenRouter) and their options, model providers, sampling, reasoning and speed settings, requests and responses                   | [API overview](references/reference/api.mdx)                                            |
| Steps, workflows, arrays, launching jobs, and the step cache                                                                                                                             | the adjacent [fxtr skill](../fxtr/SKILL.md)                                             |

## Best practices

* **Judge with `gpt-6-luna` by default.** For an LLM judge, use `gpt-6-luna` through the
  `OpenAIResponsesAPI` adapter, unless the user asks for another model.
* **Keep the model the user names.** Verify its exact ID from the provider's listing, as Choosing
  models shows, rather than substituting another. Without credentials to check, take candidate
  IDs from the provider's published catalog, and tell the user that account access has not been
  verified.
* **Make each argument of a model call its own step input.** Then every result points at the
  exact settings that produced it, and the cache sees every setting. Hard-code nothing that
  affects a request in a step.
  * The model is a `model_name` string, such as `openai/gpt-6-luna`. The project's own
    `make_api(model_name)` builds the `ModelAPI` from it, and the step closes the API in
    `finally`. The string is the record of which model was called: a `Judgment` holds none.
  * Sampling is a `SamplingParamsEntity` the project defines, a frozen `DataclassEntity` with one
    field, `params: SamplingParams`. An fxtr array can't hold a `SamplingParams` as a value, but
    it can hold a reference to an entity. behaviors provides no such type.
  * A prompt, a rubric, the judge's instructions, and an output schema (as JSON text) are
    `TextEntity` inputs.
* **Shape model experiments as the guide does**: one step per conversation; fxtr replicas for
  repeated samples; and separate steps for transcripts, judging, and aggregating judgments.
* **Judge the type you have.** A judge is capable of reading any entity. Oftentimes, projects come
  with their own data structure for objects. You should define a type that resembles the data structure of the objects in the project, and write `entity_to_prompt_text` functions for each object that you want to pass to the judge. The `entity_to_prompt_text` allows the judge to read the object rendered as text.
  * A common failure mode is to default to converting the record to an `AgentRun` or a
    `Transcript` just for the judge. You can continue to use `AgentRun` or `Transcript` for data that is already in that type, but in most cases you want to follow the data structure of the objects in the project.
  * Oftentimes, projects can have their own data structure for objects that are incredibly similar to `AgentRun` or `Transcript`. In those cases, you want to define a type that would maintain the data structure defined by the project (do not convert to `AgentRun` or `Transcript`!), but in that type you define, you are encouraged to reuse behaviors' content blocks (`ContentText`, `ContentReasoning`, `ContentToolUse`) if they happen to be equal to, or a superset of, the structure of the content block in the project. This is a general rule! You should re-use structures found in the behaviors' library if they are equal to, or a superset of, the structure you need.
    [Judging](references/guides/judging.mdx#custom-types-are-encouraged) first.
* **Cite lines of your own type with a line citation format of your own**, modeled on
  `AGENT_RUN_LINE_CITATION_FORMAT` and named after the type, such as
  `AGENT_SESSION_LINE_CITATION_FORMAT`. Keep its `B<n>L<n>` labels, so the viewer opens your
  type's view at the cited lines.
  [Judging](references/guides/judging.mdx#a-line-citation-format-for-your-type)
  shows how to write one.
* **All entities can benefit from citations, not just Transcripts or AgentRuns.** behaviors ships with functions to write tags
  for `AgentRun` and `Transcript`, but you can (and are encouraged to) write your own `entity_to_prompt_text` functions
  that add tags to your entities so that you can benefit from citations.
  This is especially important if you are using `agentic_judge`. `agentic_judge` reads a long entity in parts, with the tools `outline`, `read` and `search`.
  The tools find the parts by the block tags in the entity's prompt text.
  Some advice on functions that write tags:
  * Put each tag on a line of its own. Open a block with `<|B3|>`, or with details after the
    label, such as `<|B3; role: user|>`. Close the block with `</|B3|>`.
  * Number the blocks from 0, in order.
  * Start each line of a block with a line label, such as `<|L4|>`, numbered from 0 in each
    block. Then the judge can cite the line as `B3L4`.
  * Text with no block tags, such as a `TextEntity`'s, still works. The judge reads it by line
    number, but `outline` has no blocks to list, so a long text is harder to cover.
  * If you're not sure you can also refer to the `entity_to_prompt_text` functions we have shipped by default in behaviors.
* **Judge with behaviors' `judge`**, from `behaviors.judging.judge`, which returns a `Judgment`.
  Write its output schema with a `behaviors.judging.schemas` function (`binary_schema`,
  `continuous_schema`, `categorical_schema`, `structured_schema`). Each starts with a
  `discussion`, so the judge explains before it decides. For the instructions, start from
  `DEFAULT_SYSTEM_INSTRUCTIONS_ENTITY`, from `behaviors.judging.defaults`. `judge` needs
  `jsonschema`, which a project adds itself: `uv add "behaviors[models]" jsonschema`.
* **Judge a long entity with `agentic_judge`.** Use `judge` when the whole prompt fits in the
  model's context window. Use `agentic_judge`, from `behaviors.judging.agentic_judge`, when an
  entity is longer than the window. Read
  [Judging](references/guides/judging.mdx#judging-a-long-entity) first.
  * With agentic_judge, you can choose what is seen directly by the judge, and what is seen through tools by controlling
    what is included and ommitted in the agentic_judge template. If you omit an entity from the template, the agentic_judge
    will understand that you want that entity to be read with tools. Generally speaking, you should still keep the agentic_judge instructions,
    rubric, and other short entities inside the template.
  * Pass `context_window` for the model. If you're not sure what the context_window is, do a web search or ask the user.
  * Use the default tools unless the task requires special tools.
* **Point at evidence with a citation, not a number.** When a judge's answer has to name a place
  in an entity (the message where a behavior first appears, the line a score rests on), make that
  field a citation field, written by a `CustomFormat`'s `schema` method, and ask for exactly one
  citation, or an empty string when there is none. The viewer draws such a field as a link that opens the entity at that place. An integer
  index is drawn as a bare number.
* **Link a judge's call output first.** When you link the user to one call of a judge step, add
  `section_order=output_first` to its `invocation` view, so the judgment shows above the
  transcript and rubric it was given:
  `p=invocation(/judge,item=0127,judge=sonnet,section_order=output_first)`.
* **Use as many citation fields as the answer needs.** One schema can have several, and they need
  not be checked the same way: each way is a `CustomFormat` with a name of its own, which writes
  its field with `schema(description=...)` and is passed to `judge` in `custom_formats` (lines in
  a discussion, a whole message in a field that points at one). See
  [Citations](references/guides/judging.mdx#citations).
* **Say where a new citation format's addresses open.** When you define a `CustomFormat` whose
  addresses name places in an entity, give it `viewer_params`, so links that `fxtr jobs link`
  makes open the viewer at that place rather than at the whole entity. Define a project's format
  at the top level of a module that `[tool.fxtr] modules` lists. A library's format goes in the
  `fxtr.citation_formats` entry points instead. See the `custom_formats` entry in
  [the API reference](references/reference/api.mdx).
