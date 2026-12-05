# The fxtr documentation

The pages of https://docs.transluce.ai/fxtr, copied with this skill: `provenance.json`,
beside its `SKILL.md`, says from which version. Each is listed with what it covers,
in the order of the site's navigation.

## Get started

- [What is fxtr?](index.mdx): fxtr is an experiment orchestration system for verifiable AI-powered analyses.
- [Installation](installation.mdx): Install fxtr and get started with an example project.
- [Your first experiment](first-experiment.mdx): Design, build, run, and change your first fxtr experiment: a small evaluation of how language models behave.

## Concepts

- [Core concepts](concepts/overview.mdx): A fxtr experiment is code that describes a computation, and a record of what happened when it ran.
- [Workflows and steps](concepts/workflows-and-steps.mdx): Workflow and step functions define your experiment's logic.
- [Arrays and mapping](concepts/arrays-and-mapping.mdx): All function inputs and outputs are arrays indexed by dimensions.
- [Entities and custom types](concepts/entities-and-custom-types.mdx): Entities are stored records with IDs of their own, for transcripts, verdicts, configurations, and reports.
- [Custom renderers](concepts/custom-renderers.mdx): The viewer draws every job with default renderers. Write your own to show your types, steps, and results.
- [Job records](concepts/job-records.mdx): Every launch records a job at one commit of your code.
- [Managing the step cache](concepts/managing-the-step-cache.mdx): The step cache enables reuse of expensive non-deterministic work.

## Guides

- [Running and viewing jobs](guides/running-and-viewing-jobs.mdx): Launch a job, watch it in the viewer, and read its results.
- [Sharing jobs with the fxtr hub](guides/sharing-jobs.mdx): Send a job to a collaborator, as a file or through a remote.
- [Working with collaborators](guides/working-with-collaborators.mdx): Build an experiment with collaborators in a single fxtr project monorepo.
- [Importing external datasets](guides/importing-external-datasets.mdx): Bring external datasets into fxtr as typed arrays for processing in workflows.
- [Asking an agent about a job](guides/asking-an-agent-about-a-job.mdx): Have a coding agent answer questions about a job, and cite its answers with links into the viewer.

## Reference

- [CLI reference](reference/cli.mdx): Every fxtr command, with its options.

## Other pages

- [Designing views](guides/designing-views.mdx): Make a project's views look and behave like the rest of the viewer.
- [Array queries](reference/array-queries.mdx): Filter, reshape, aggregate, and join arrays with the query builder or SQL, in a workflow or in a step.
- [Project configuration](reference/project-configuration.mdx): The files of a fxtr project, and every setting in pyproject.toml and fxtr.local.toml.
- [Renderers](reference/renderers.mdx): The renderer API, the component kit, and the renderer package's build.
